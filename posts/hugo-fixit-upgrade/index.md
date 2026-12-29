# Hugo 博客升级折腾记


上午升级了博客，打开首页，个人简介占了整整一屏，往下翻才看到文章。到了晚上再看 Vercel 上的博客，还是原来的样式。

两边用的是同一个 GitHub 仓库，打开也都正常。要不是这次首页变化这么大，单看文章还真不容易发现，两个站跑的不是同一个版本。

<!--more-->

## 一 当初看中的就是简单

翻了下 2023 年写的[《从Hexo迁移到Hugo》](/posts/migrate-from-hexo-to-hugo/)，当时看中 Hugo 的一点是「独立二进制文件，简洁高效」。那时的发布方法也简单，VS Code 写完文章，提交到 GitHub，剩下的交给 Vercel。

现在多了一份 GitHub Pages。平时发文章，操作倒没什么变化，还是提交一次 Markdown。至于提交以后怎么生成网页，两边各管各的。

```text
博客源码（master）
├── GitHub Actions → 生成 public/ → 发布仓库的 gh-pages 分支 → GitHub Pages
└── Vercel         → 自己取源码，生成 public/ 并部署
```

以前改篇文章，两边都能拿到新的 Markdown。今天改的是 GitHub Actions 里安装的 Hugo 版本，Vercel 又不读这份工作流，自然不会跟着换。

## 二 先把 Hugo 和主题升上去

这次顺便把博客交给 Hermes 帮忙打理。通过 GitHub MCP 已经可以读写仓库里的文件，到了升级主题这一步，才发现还有两个目录跟普通文件不一样。

```bash
git ls-tree HEAD themes/
git submodule status
```

第一条命令里，`themes/FixIt` 和 `themes/shortcode-docs-bookmark` 对应的文件模式都是 `160000`。这两个是 Git 子模块，博客仓库记的是它们各自的提交号。第二条命令可以看本地实际检出了哪个版本。光改 `params.toml` 里的 `version`，下次拉下来的还是原来那份主题。

我用的 Hugo Extended 从 `0.136.2` 升到了 `0.173.2`。旧首页显示的主题版本是 `v0.3.17-30a67c4b`，这次换成了 `v1.0.0-rc.5`，还是候选版。书签组件是单独的项目，配合 FixIt v1，一并换成了 `v2.0.0`。[1]

### 1 第一次就卡在一个参数上

当时本地还没把整个仓库拉下来，先在 GitHub Actions 里加了一个临时的升级任务。第一次运行，连主题都还没开始编译就报错了。

```text
$ hugo -v --gc --minify
ERROR command error: unknown shorthand flag: 'v' in -v
```

原来一直在用的命令，新版 Hugo 已经不认 `-v` 了。去掉它，改为 `hugo --gc --minify`。

### 2 配置文件也得跟着改

FixIt 跨到 v1，不少参数换了名字，原来放在 `page` 下面的配置也往上挪了一层。另外还得单独安装 Dart Sass。[2]

我的配置是分文件放的，拿 `config/_default/params.toml` 里的几项举例：

| 旧配置 | 新配置 |
| --- | --- |
| `defaultTheme` | `default_theme` |
| `dateFormat` | `date_format` |
| `[page.toc]` | `[toc]` |
| `[page.comment]` | `[comment]` |
| `[customPartials]` | `[custom_partials]` |

顺手还改了个跟主题无关的错别字。`frontmatter.toml` 里，文章修改时间 `lastmod` 的最后一个备用值，原来写的是 `:defalut`，应该是 `:default`。

### 3 临时任务只用一次

工作流里还多写了一行 `workflows: write`，GitHub Actions 不认，任务都没跑起来。后来把这行删掉，工作流文件单独修改。临时任务更新好两个子模块和站点配置，先构建，成功后再提交。

这里还有个容易漏掉的地方。临时任务用仓库自带的 `GITHUB_TOKEN` 推送，不能指望这次 `push` 再触发原来的自动部署工作流。[3] 所以当天上午就在同一次任务里把刚生成的 `public/` 发布出去，确认成功后再删掉临时工作流。

上午 9 点 26 分，升级任务把网页推到了发布仓库。后来对比了新旧首页，排在最前面的还是那几篇文章，只不过全屏的个人简介把它们挤到了第二屏。发文热力图挺好看，留着。倒是想给下面的圆角卡片换个样式，翻了下主题配置，能改成双列，卡片还是那个卡片。要另外写样式的话，就算了。

## 三 Vercel 为什么还是旧版

晚上在 Vercel 里看到，更新主题和删除临时工作流的两次提交都部署失败了。线上还能打开，返回的却是 Hugo `0.136.2` 和旧版 FixIt。

Vercel 给出的报错就这么一句：

```text
Command "hugo --gc" exited with 1
```

上午报错的 `-v`，这条命令里压根就没有。详细构建日志当时没取到，好在晚上已经用仓库专用的 SSH Deploy Key 把完整源码、提交历史和两个子模块都拉到了本地，可以拿同一份代码试。

用 Hugo `0.173.2`，先不把 Dart Sass 放进 `PATH`，构建失败：

```text
Dart Sass not found; install it or add its location to PATH
```

再把 Dart Sass `1.99.0` 加进去，构建通过。这能确认新版主题少不了 Dart Sass，至于 Vercel 当时具体停在哪一步，单凭那句 `exited with 1` 看不出来。

这次索性把 Vercel 的构建方法也写进仓库。根目录下增加 `vercel.json`，指定安装命令、构建脚本和输出目录。[4]

```json
{
  "framework": "hugo",
  "installCommand": "npm ci",
  "buildCommand": "bash scripts/build-vercel.sh",
  "outputDirectory": "public"
}
```

`scripts/build-vercel.sh` 负责下载指定版本的 Hugo Extended 和 Dart Sass，优先使用刚下载的程序。我的博客还会从 Git 记录取文章的修改时间，碰到浅克隆，脚本就先用 `git fetch --unshallow` 补齐历史。

GitHub Actions 那边用自己的步骤准备工具。两边都用 Hugo `0.173.2`、Dart Sass `1.99.0` 和 Node.js 22，装完依赖，最后都执行 `npm run build`。Hugo 和 Dart Sass 的版本号目前仍写在两处，下次升级得记得同时改 `.github/workflows/autodeploy.yml` 和 `scripts/build-vercel.sh`。

## 四 网页生成完还差一步

本地构建通过以后，还有一条加密提示。我的博客里有需要输入密码才能看的页面，按新版 FixIt 的做法，Hugo 生成网页以后，还要再对这些内容做一次加密处理。[5]

这也是我把两边的构建命令统一起来的原因。要是把这一步分别写在 GitHub Actions 和 Vercel 里，没准哪天又只改了一边。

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

现在执行 `npm run build`，Hugo 成功后，npm 会接着执行 `postbuild`。先加密，再检查，哪一步出错都不往下发布。直接执行 `hugo` 就少了后面这两步。

特意在临时目录里反过来试了一次，只跑 Hugo，接着执行 `npm run verify:encryption`，果然没通过。

再按完整流程跑，检查了当时生成的 194 个 HTML 文件，找到了 1 个需要保护的模板，已加密。首页、[《AI Agent 随记》](/posts/use-ai-agent/)和主样式文件，加密前后逐个对比，内容都没变。

## 五 最后再打开两个站看看

晚上 9 点 12 分提交修复。这次跑的是日常发文用的 `autodeploy.yml`。我拿同一个源码提交号去两边查，GitHub Actions 显示成功，Vercel 也变成了 `READY`。

两个首页现在都能查到 Hugo `0.173.2` 和 FixIt `v1.0.0-rc.5`。抽查《AI Agent 随记》和主样式文件，两边的文件校验值相同。

还有个小插曲。发布仓库和 Vercel 上的受保护页面都已经加密，正式域名访问同一页，EdgeOne 却还命中旧缓存。晚上 10 点多再用原地址访问，拿到的也是加密后的页面。缓存更新了，发布仓库里的历史版本还在，这是两回事。

给自己留个备忘。以后换台机器，拉好源码，装好上面提到的工具，在博客根目录执行：

```bash
git submodule update --init --recursive
npm ci
npm run build
```

平时发文章倒不用把 `public/` 再传一遍。把 Markdown 放在 `content/posts/`，提交到 `master`，就符合 GitHub Actions 里 `content/**` 的触发条件，Vercel 也会拿这次提交去构建。今天验证两边部署用的是那次配置修改，没专门发测试文章。

刚才又看了一眼当年那篇博文。我把 Hugo 的「简洁高效」记得挺清楚，倒忘了排在第一条的迁移理由：

> 可能是一颗喜欢折腾的心。

## 参考

- [1] [FixIt 书签组件 v2.0.0 的兼容要求](https://github.com/hugo-fixit/shortcode-docs-bookmark/tree/v2.0.0)
- [2] [FixIt v1 升级指南](https://fixit.lruihao.cn/guides/upgrade-to-v1)
- [3] [GitHub Actions 工作流的触发规则](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)
- [4] [Vercel 的 vercel.json 配置说明](https://vercel.com/docs/project-configuration/vercel-json)
- [5] [FixIt 构建后的加密与校验](https://github.com/hugo-fixit/FixIt/blob/v1.0.0-rc.5/packages/encrypt/README.md)


---

> 作者: [枫](https://github.com/qiuzhi)  
> URL: https://blog.iqzhi.com/posts/hugo-fixit-upgrade/  

