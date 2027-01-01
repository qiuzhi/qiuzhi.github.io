# 给 Hugo 博客升了个级


博客能打开，不代表博客更新成功。上午升级 Hugo 和 FixIt 后，GitHub Pages 已经换了新首页，晚上看 Vercel，还是旧样式；Cloudflare Pages 更直接，连文章都没构建出来。

三家拿的是同一个 GitHub 仓库，结果却不一样。真正的差别在构建环节：每家平台用的 Hugo 版本和构建命令都可能不同。

折腾到最后我才发现，三条部署链不能只看它们是不是连着同一个仓库，构建环境和入口也得对齐。

<!--more-->

## 一 同一个仓库，三套构建

翻了下 2023 年写的[《从Hexo迁移到Hugo》](/posts/migrate-from-hexo-to-hugo/)，当时看中 Hugo 的一点是「独立二进制文件，简洁高效」。那时的发布方法也简单，VS Code 写完文章，提交到 GitHub，剩下的交给 Vercel。

后来又接上了 GitHub Pages 和 Cloudflare Pages。发文章的动作没变，还是提交一份 Markdown；真正不同的是，三套环境都要各自把这份源码构建一遍。

```text
博客源码（master）
├── GitHub Actions   → 生成 public/ → 发布仓库的 gh-pages 分支 → GitHub Pages
├── Vercel           → 自己拉源码 → 独立构建 → Vercel
└── Cloudflare Pages → 自己拉源码 → 独立构建 → Cloudflare Pages
```

GitHub Pages 用的是 Actions 生成后推到发布仓库的网页，另外两家则自己拉源码、生成网页。所以我只在 Actions 里换 Hugo，Vercel 和 Cloudflare Pages 并不会跟着换。

## 二 先把 Hugo 和主题升上去

这次升级先从仓库结构查起。我先把主题目录翻了一遍，才发现里面有两个东西跟普通文件不一样。

```bash
git ls-tree HEAD themes/
git submodule status
```

第一条命令里，`themes/FixIt` 和 `themes/shortcode-docs-bookmark` 对应的文件模式都是 `160000`。这两个是 Git 子模块，博客仓库记的是它们各自的提交号。第二条命令可以看本地实际检出了哪个版本。光改 `params.toml` 里的 `version`，下次拉下来的还是原来那份主题。

我用的 Hugo Extended 从 `0.136.2` 升到了 `0.173.2`。旧首页显示的主题版本是 `v0.3.17-30a67c4b`，这次换成了 `v1.0.0-rc.5`，还是候选版。书签组件是单独的项目，这次也跟着换成了 `v2.0.0`。[1]

### 1 第一次就卡在一个参数上

当时本地还没把整个仓库拉下来，先在 GitHub Actions 里加了一个临时的升级任务。第一次运行，连主题都还没开始编译就报错了。

```text
$ hugo -v --gc --minify
ERROR command error: unknown shorthand flag: 'v' in -v
```

原来一直在用的命令，新版 Hugo 已经不认 `-v` 了。去掉它，改为 `hugo --gc --minify`。

### 2 配置文件也得跟着改

FixIt 升到 v1，不少参数换了名字，原来放在 `page` 下面的配置也往上挪了一层。另外还得单独安装 Dart Sass。[2]

配置是分文件放的，先看 `config/_default/params.toml`：

| 旧配置 | 新配置 |
| --- | --- |
| `defaultTheme` | `default_theme` |
| `dateFormat` | `date_format` |
| `[page.toc]` | `[toc]` |
| `[page.comment]` | `[comment]` |
| `[customPartials]` | `[custom_partials]` |

顺手还改了个跟主题无关的错别字。`frontmatter.toml` 里，文章修改时间 `lastmod` 的最后一个备用值，原来写的是 `:defalut`，应该是 `:default`。

### 3 临时任务只用一次

工作流里还多写了一行 `workflows: write`，GitHub Actions 不认，任务根本没跑起来。删掉这行后，我把工作流文件单独改好，再让临时任务更新两个子模块和站点配置，先构建，成功后才提交。

还有一个坑：临时任务用仓库自带的 `GITHUB_TOKEN` 推送，不能指望这次 `push` 再触发原来的自动部署工作流。[3] 所以我让临时任务在同一次运行里直接把生成的 `public/` 发布出去，确认成功后才删掉临时工作流。

上午 9 点 26 分，升级任务把网页推到了发布仓库。新旧首页一对比，文章还是那几篇，只是全屏的个人简介把它们挤到了第二屏。发文热力图挺好看，留着。下面的圆角卡片想换样式，主题配置里只能改成双列，卡片还是那个卡片，算了。

## 三 Vercel 为什么没跟着更新

晚上在 Vercel 里看到，更新主题和删除临时工作流的两次提交都部署失败了。线上还能打开，返回的却是 Hugo `0.136.2` 和旧版 FixIt。

Vercel 给出的报错就这么一句：

```text
Command "hugo --gc" exited with 1
```

上午卡在 `-v`，这次的命令里根本没有它。Vercel 的详细构建日志没拿到，我就用仓库专用的 SSH Deploy Key 把完整源码、提交历史和两个子模块拉到本地，用同一份代码复现。

用 Hugo `0.173.2`，先不把 Dart Sass 放进 `PATH`，构建失败：

```text
Dart Sass not found; install it or add its location to PATH
```

再把 Dart Sass `1.99.0` 加进去，构建通过。把 Sass 加进去就能过，说明新版主题确实离不开它。至于 Vercel 当时具体停在哪一步，单凭那句 `exited with 1` 看不出来。

这次索性把 Vercel 的构建方法也写进仓库。根目录下增加 `vercel.json`，指定安装命令、构建脚本和输出目录。[4]

```json
{
  "framework": "hugo",
  "installCommand": "npm ci",
  "buildCommand": "bash scripts/build-vercel.sh",
  "outputDirectory": "public"
}
```

当时的 `scripts/build-vercel.sh` 负责下载指定版本的 Hugo Extended 和 Dart Sass，优先使用刚下载的程序。我的博客还会从 Git 记录取文章的修改时间，碰到浅克隆，脚本就先用 `git fetch --unshallow` 补齐历史。

GitHub Actions 也固定了这几项版本。装好依赖后，Actions 和 Vercel 都跑 `npm run build`。在后面的重构之前，Hugo 和 Dart Sass 的版本号还分散在工作流和 `scripts/build-vercel.sh` 两处。

## 四 网页生成完还差一步

本地构建通过后，又冒出一条加密提示。我的博客里有需要输入密码才能看的页面，按新版 FixIt 的做法，Hugo 生成网页以后，还要再对这些内容做一次加密处理。[5]

于是我先把构建命令统一到 `npm run build`，让加密和校验不再被某个平台漏掉。

`package.json` 里跟构建有关的部分如下，`package-lock.json` 一起提交。

```json
{
  "scripts": {
    "build": "hugo --gc --minify",
    "postbuild": "fixit-encrypt && fixit-encrypt --verify",
    "verify:encryption": "fixit-encrypt --verify"
  },
  "dependencies": {
    "@hugo-fixit/encrypt": "0.3.1"
  }
}
```

现在跑 `npm run build`，Hugo 过了才会做加密；校验不过，流程就停在这里，不会继续发布。直接执行 `hugo` 就少了后面这两步。

我还在临时目录里故意跳过后处理，只跑 Hugo，再执行 `npm run verify:encryption`，果然没通过。

按完整流程再跑一遍，检查了当时生成的 194 个 HTML 文件，找到了 1 个需要保护的模板，已加密。首页、[《AI Agent 随记》](/posts/use-ai-agent/)和主样式文件，加密前后逐个对比，内容都没变。

## 五 先把两个站对上

晚上 9 点 12 分提交修复。这次跑的是日常发文用的 `autodeploy.yml`。拿同一个源码提交号去两边对，GitHub Actions 成功，Vercel 也变成了 `READY`。

这时两个首页都能查到 Hugo `0.173.2` 和 FixIt `v1.0.0-rc.5`。抽查《AI Agent 随记》和主样式文件，两边的文件校验值相同。

还有个小插曲。发布仓库和 Vercel 上的受保护页面都已经加密，正式域名访问同一页，EdgeOne 却还命中旧缓存。晚上 10 点多再用原地址访问，拿到的也是加密后的页面。缓存更新了，发布仓库里的历史版本还在，这是两回事。

## 六 Cloudflare Pages 为什么又失败

我当时以为这次升级已经收尾，文章也发出去了。后来一看 Cloudflare Pages，才发现它根本没跟上。

晚上 11 点，我改了下仓库的 `README.md`。只改了这么一个文件，GitHub 上这次提交的旁边却挂了个红叉。点开一看，Cloudflare Pages 构建失败，界面显示用时 `0s`，看起来像根本没开始构建。

`README.md` 不在 `autodeploy.yml` 监听的路径里，这次提交连 GitHub Actions 的部署任务都没触发。Cloudflare Pages 倒是跑了，查了下构建阶段的起止时间，前后用了将近 7 秒。

### 1 从一条报错翻到上午的提交

Vercel 那次只拿到错误摘要，Cloudflare 的构建日志却完整得多，直接把问题指到了 Hugo：

```text
Executing user command: hugo
WARN  Module "FixIt" is not compatible with this Hugo version: Min 0.166.0
```

接着就停在了 `themes/FixIt/layouts/_markup/render-codeblock-toggle.html` 第 6 行：

```text
function "try" not defined
```

这版 FixIt 要求 Hugo 至少是 `0.166.0`，Cloudflare 生产环境装的还是 `0.136.2`。旧版 Hugo 解析模板时不认识 `try`，跟我改的 `README.md` 没什么关系。

往前翻部署记录，上午 9 点 26 分，更新主题的那次提交 `3b1d800` 就已经失败了。算上这次，接连失败了 7 次。晚上 10 点 28 分发这篇文章的那次，报的也是同一个错。

日志前面还出现了一条 `npm WARN EBADENGINE`。发完这篇文章，我又把 `package.json` 里的 `engines.node` 设成了 `26.x`，GitHub Actions 也改成从这里读版本。Cloudflare 还在用 Node.js `18.17.1`。这条警告没拦住安装，构建是在后面的模板报错处停下来的。

### 2 先让 Cloudflare 跑起来

光把 `HUGO_VERSION` 改成 `0.173.2` 也不够。日志里写得很清楚，Cloudflare 执行的命令只有一个 `hugo`。还得装 Dart Sass，网页生成以后还有加密和检查。

再看前面写的 `build-vercel.sh`，名字里虽然带着 `vercel`，脚本里却没用到 Vercel 的接口。Cloudflare 已经按锁文件装好了依赖，正好接着跑这个脚本。

我把 Cloudflare Pages 项目的构建设置和环境变量都改了，生产、预览两个环境一起改。[6][7]

这张表记录的是当时先把 Cloudflare 救活时的配置，后面又把入口换成了 `build-cloudflare.sh`，构建核心则统一收进 `build-hugo.sh`。

| 配置项 | 原来 | 现在 |
| --- | --- | --- |
| 构建命令 | `hugo` | `bash scripts/build-vercel.sh` |
| 输出目录 | `public` | `public` |
| `HUGO_VERSION` | 生产 `0.136.2`，预览 `0.127.0` | 两边都删掉，由脚本指定版本 |
| `NODE_VERSION` | 未设置 | `26.15.1` |

我没再改仓库，也没专门发测试文章，直接拿刚才只改了 `README.md` 的那次提交 `c1ea7a2`，在 Cloudflare Pages 上重新部署了一遍。

重新跑起来后，日志依次打印出 Hugo `0.173.2`、Dart Sass `1.99.0` 和 Node.js `26.15.1`。加密检查扫了 201 个 HTML 文件，找到了 1 个需要保护的模板，验证通过。最后一行是：

```text
Success: Your site was deployed!
```

这次不用再看首页的个人简介占了几屏，拿这篇文章就能试。主站、Vercel 和 Cloudflare Pages 上的文章地址都返回了 `200`，把三份 HTML 拿来一比，文件校验值也一样。

## 七 把三套构建收成一套

### 1 跑通以后还留着一个问题

Cloudflare 跑通以后，代码里还留着一个问题：GitHub Actions 把 Hugo 和 Dart Sass 的安装步骤写在工作流里，Vercel 和 Cloudflare 又各有入口，公共逻辑分散在 `build-vercel.sh` 里。下次再升级工具链，还是得记得改好几处。

### 2 一个公共脚本，三个入口

后来又把三套构建合成了一套。新增 `scripts/build-hugo.sh`，把三家都需要的部分放到一个地方：检查 Linux 和 CPU 架构，确认 Node.js 是 26.x，下载 Hugo Extended `0.173.2` 和 Dart Sass `1.99.0`，必要时补齐浅克隆的 Git 历史，最后执行 `npm run build`。

Vercel 的 `build-vercel.sh` 和 Cloudflare 的 `build-cloudflare.sh` 只负责各自的入口，真正的构建交给 `build-hugo.sh`。GitHub Actions 也删掉了原来单独安装 Hugo 和 Dart Sass 的步骤，改成直接运行这个公共脚本。以后升级 Hugo 或 Sass，只改公共脚本里的版本号，不用三边分别找一遍。

```text
博客源码（master）
├── GitHub Actions   → build-hugo.sh → 发布仓库的 gh-pages 分支 → GitHub Pages
├── Vercel           → build-vercel.sh → build-hugo.sh → public/
└── Cloudflare Pages → build-cloudflare.sh → build-hugo.sh → public/
```

这次重构没有换版本，只是把原来散在三个地方的逻辑收了回来。改完以后，GitHub Actions、Vercel、Cloudflare Pages 和本地构建都跑通了；本地加密校验扫过 203 个 HTML 文件后通过。

### 3 以后怎么构建

以后换台机器，拉好源码，装好 Hugo Extended、Dart Sass 和 Node.js，在博客根目录执行：

```bash
git submodule update --init --recursive
npm ci
npm run build
```

平时发文章也不用把 `public/` 再传一遍。把 Markdown 放在 `content/posts/`，提交到 `master` 就行。下次再升级主题，除了看 GitHub Actions 跑没跑完，还得去 Vercel 和 Cloudflare Pages 看看，最新一次部署成功的到底是哪次提交。

Hugo 很快就升上去了，后面费时间的是三家平台各自的默认规则。仓库相同还不够，版本、构建命令和最终页面也得对上。

回头又看了一眼当年那篇博文。我把 Hugo 的「简洁高效」记得挺清楚，倒忘了排在第一条的迁移理由：

> 可能是一颗喜欢折腾的心。

## 参考

- [1] [FixIt 书签组件 v2.0.0 的兼容要求](https://github.com/hugo-fixit/shortcode-docs-bookmark/tree/v2.0.0)
- [2] [FixIt v1 升级指南](https://fixit.lruihao.cn/guides/upgrade-to-v1)
- [3] [GitHub Actions 工作流的触发规则](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)
- [4] [Vercel 的 vercel.json 配置说明](https://vercel.com/docs/project-configuration/vercel-json)
- [5] [FixIt 构建后的加密与校验](https://github.com/hugo-fixit/FixIt/blob/v1.0.0-rc.5/packages/encrypt/README.md)
- [6] [Cloudflare Pages 构建命令与输出目录](https://developers.cloudflare.com/pages/configuration/build-configuration)
- [7] [Cloudflare Pages 构建环境与工具版本](https://developers.cloudflare.com/pages/configuration/build-image)


---

> 作者: [枫](https://github.com/qiuzhi)  
> URL: https://blog.iqzhi.com/posts/hugo-fixit-upgrade/  

