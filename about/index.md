# 关于


<div class="about-note">

{{< about-profile greeting="你好，我是枫" >}}

我叫邱志，80 后程序猿，毕业于广东工业大学，在广州工作。喜欢写 Java，算是个技术上的杂食动物。

<!--more-->

<div class="about-note__social">
  <a href="https://github.com/qiuzhi"><i class="fa-brands fa-github" aria-hidden="true"></i> GitHub</a>
  <a href="/index.xml"><i class="fa-solid fa-rss" aria-hidden="true"></i> RSS 订阅</a>
</div>
{{< /about-profile >}}

<section class="about-note__section" aria-labelledby="本站内容">
  <div class="about-note__section-head">
    <h2 id="本站内容">本站内容</h2>
    <a class="about-note__more" href="/posts/" title="全部文章列表，按照分类筛选。">全部文章 <span aria-hidden="true">→</span></a>
  </div>
  <p class="about-note__aim">争取每日有积累，每周有产出。</p>
  <ul class="about-note__topics" role="list">
  {{< about-topic name="人间值得" icon="fa-solid fa-mug-hot" subtitle="生活是美好的，会记录生活琐事；" >}}
  {{< about-topic name="玩乐随心" icon="fa-solid fa-screwdriver-wrench" subtitle="折腾乐趣很多，分享工具与效率；" >}}
  {{< about-topic name="好读生花" icon="fa-solid fa-book-open" subtitle="阅读使我安静，分享心得和体会；" >}}
  {{< about-topic name="胡思乱想" icon="fa-regular fa-lightbulb" subtitle="平常想法较多，一本正经胡说八道。" >}}
  {{< about-topic name="智趣随笔" icon="fa-solid fa-terminal" subtitle="记录日常一些技术学习总结及实践中的收获。" >}}
  </ul>
</section>

<section class="about-note__section about-note__thoughts" aria-labelledby="想法">
  <h2 id="想法">想法</h2>
  <div class="about-note__words">
    <p>坚信一名好的工程师，绝不仅仅是能够实现项目需求。</p>
    <p>技术是一种信仰。</p>
  </div>
</section>

<section class="about-note__section about-note__history" aria-labelledby="关于博客">
  <div class="about-note__section-head">
    <h2 id="关于博客">博客历程</h2>
  </div>
  <ol class="about-note__timeline" role="list">
    <li>
      <time datetime="2026-12" title="2026 年 12 月 29 日至 30 日">2026.12</time>
      <div>
        <strong>三个平台共用一套构建流程</strong>
        <p>GitHub Pages、Vercel 和 Cloudflare Pages 各自部署，共用一份构建脚本。脚本统一了 Hugo 和 Dart Sass 的版本，发布前自动加密受保护的内容并校验结果。</p>
        <div class="about-note__versions"><span>Hugo Extended <b>0.136.2</b> → <b>0.173.2</b></span><span>FixIt <b>v0.3.17</b> 开发版 → <b>v1.0.0-rc.5</b></span><span>Dart Sass <b>1.99.0</b></span><span>书签组件 <b>v2.0.0</b></span></div>
      </div>
    </li>
    <li>
      <time datetime="2025-01-07" title="2025 年 1 月 7 日">2025.01</time>
      <div>
        <strong>主题和扩展分开维护</strong>
        <p>网页、RSS 和搜索索引的输出格式由 FixIt 统一管理。主题和书签组件各用一个 Git 子模块，可以分别升级。</p>
        <div class="about-note__versions"><span>FixIt <b>v0.3.13</b> → <b>v0.3.17</b> 开发版</span><span>书签组件 <b>v1.0.3</b></span></div>
      </div>
    </li>
    <li>
      <time datetime="2024-06-10" title="2024 年 6 月 10 日">2024.06</time>
      <div>
        <strong>从 FixIt 0.2 长期支持版迁到 0.3 系列</strong>
        <p>站点构建时开始生成归档页和离线页。</p>
        <div class="about-note__versions"><span>Hugo <b>0.119.0</b> → <b>0.127.0</b></span><span>FixIt <b>v0.2.18-lts.5</b> → <b>v0.3.8-RC</b></span></div>
      </div>
    </li>
    <li>
      <time datetime="2023-10-24" title="2023 年 10 月 24 日">2023.10</time>
      <div>
        <strong>GitHub Pages 改为自动发布</strong>
        <p>源码和静态网页分两个仓库存放。推送源码后，GitHub Actions 运行 Hugo，把生成的网页推到发布仓库。</p>
        <div class="about-note__versions"><span>Hugo Extended <b>0.119.0</b></span><span>FixIt <b>v0.2.18-lts.2</b></span></div>
      </div>
    </li>
    <li>
      <time datetime="2023-09-10" title="2023 年 9 月 10 日">2023.09</time>
      <div>
        <strong>从 Hexo 迁到 Hugo</strong>
        <p>我在 Debian 上用 Hugo 预览，写完把源码推到 GitHub，交给 Vercel 自动构建和部署。</p>
        <div class="about-note__versions"><span>主题 <b>Butterfly</b> → <b>FixIt v0.2.18</b></span></div>
      </div>
    </li>
    <li>
      <time datetime="2023-02">2023.02</time>
      <div>
        <strong>Hexo 主题从 NexT.Mist 换成 Butterfly</strong>
        <div class="about-note__versions"><span>Hexo <b>6.2.0</b> → <b>6.3.0</b></span></div>
      </div>
    </li>
    <li>
      <time datetime="2016-04">2016.04</time>
      <div>
        <strong>从 WordPress 转向静态博客</strong>
        <p>改用 Markdown 写文章，在本地用 Hexo 生成网页，再发布到 GitHub Pages。</p>
      </div>
    </li>
    <li>
      <time datetime="2007">2007 年起</time>
      <div>
        <strong>从博客平台到独立站</strong>
        <p>最早在新浪博客和 CSDN 写文章，后来用 WordPress 搭了自己的博客。</p>
      </div>
    </li>
  </ol>
</section>

<section class="about-note__section about-note__contact" aria-labelledby="联系我">
  <h2 id="联系我">联系我</h2>
  <a class="about-note__mail" href="mailto:qiuyufeng@gmail.com"><i class="fa-regular fa-envelope" aria-hidden="true"></i> qiuyufeng@gmail.com</a>
</section>

</div>


---

> 作者: [枫](https://github.com/qiuzhi)  
> URL: https://blog.iqzhi.com/about/  

