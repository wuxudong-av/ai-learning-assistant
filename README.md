# AI 智慧学习助手

人工智能课程作业作品：一个面向大学生的人工智能学习工具介绍网站，单页滚动布局，纯前端实现（HTML + CSS + 少量原生 JavaScript），无任何框架与第三方库依赖。

## 网站访问链接

https://4mumg361u4dun.doubao.link/app/app_17mxt61z31s

已设置为「任何人可访问」，无需登录即可打开。

## 仓库地址

https://github.com/wuxudong-av/ai-learning-assistant

## 项目简介

「AI 智慧学习助手」是面向大学生日常学习场景的介绍型单页网站。页面按「标题 — 简介 — 图片展示区 — 功能说明」四段推进：先用一句主张建立印象，再用「智能问答、错题解析、学习报告」三张插图说明使用场景，最后用六张功能卡片交代完整能力。整站内容集中在一个 HTML 文件里，打开即可访问。

## 目录与文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 网站完整源代码（14240 字节），双击即可在浏览器中打开 |
| `网站说明文档.docx` | 项目简介、运行环境、安装与使用步骤、提示词记录、完整源代码、网站链接 |
| `README.md` | 本文件：项目说明、运行环境、使用步骤、开发过程、完整源代码 |

## 开发工具

- AI 建站工具：WorkBuddy（生成页面结构、文案与配色方案）
- 图像生成：AI 文生图工具（首页示意图 + 三张功能插图）
- 代码编辑：Visual Studio Code
- 预览与截图：Microsoft Edge
- 版本与提交：GitHub 公开仓库（网页端上传）

## 运行环境

- 浏览器：现代浏览器（Chrome / Edge / Firefox / Safari），电脑与手机均可，无需安装任何软件
- 本地服务器（可选）：Python 3.x（`python -m http.server`）或任意静态服务器（Nginx、Node http-server 等）
- 不需要 Node 依赖、不需要构建工具、不需要数据库

## 安装与使用步骤

1. 下载或克隆本仓库，得到 `index.html`。
2. 本地预览，两种方式任选：
   - 方式 A：直接双击 `index.html`，用浏览器打开。
   - 方式 B：在该目录启动静态服务器（路径更稳定）：`python -m http.server 8080`，然后访问 `http://localhost:8080`。
3. 在线访问：直接打开上方「网站访问链接」，可在任意设备上查看，也可分享给他人。
4. 部署到自己的服务器：把 `index.html` 上传到任意静态托管平台（GitHub Pages、Vercel、Netlify、腾讯云 CloudBase 等）即可，无需额外配置。

## 关键提示词

> 制作一个介绍网站，适合人工智能课程作业。页面包含标题、简介、图片展示区、功能说明，排版简洁美观，带一张示意图。完成后直接发布上线，给出可访问的公开网站链接。

配图提示词（四张，风格统一）：扁平矢量风格，蓝紫到青绿渐变配色，留白充足，无写实阴影；分别表现「AI 学习助手主视觉」「智能问答」「错题解析」「学习报告」。

## 页面结构

| 区块 | 内容 |
| --- | --- |
| 首屏 Hero | 主标题、副标题、行动按钮、主视觉插图 |
| 简介 | 三句话交代产品定位与解决的问题 |
| 数据卡 | 核心使用场景、响应速度、覆盖学科三项指标 |
| 图片展示区 | 三张功能插图 + 图注，说明智能问答、错题解析、学习报告 |
| 功能说明 | 六张功能卡片：答疑、错题归因、学习计划、报告生成、多学科覆盖、隐私保护 |
| 关于与页脚 | 项目说明、技术栈、版权信息 |

## 完整源代码（index.html）

点击展开查看全部代码（14240 字节，单文件，含内联样式与脚本）：

<details>
<summary>展开 index.html 完整代码</summary>

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI 智慧学习助手 · 人工智能课程作业</title>
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Sans+SC:wght@300;400;500;700&family=Noto+Serif+SC:wght@600;700&display=swap">
<style>
  :root{
    --ink:#12172b;
    --ink-2:#4a5372;
    --line:rgba(28,38,72,.10);
    --brand:#5b5bf0;
    --brand-2:#14c8b0;
    --bg:#fbfcff;
    --card:#ffffff;
    --shadow:0 18px 40px -22px rgba(30,40,90,.35);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{
    font-family:"Noto Sans SC","PingFang SC","Microsoft YaHei",system-ui,-apple-system,sans-serif;
    color:var(--ink);
    background:var(--bg);
    line-height:1.75;
    -webkit-font-smoothing:antialiased;
  }
  img{display:block;max-width:100%}
  a{color:inherit;text-decoration:none}
  .wrap{width:100%;max-width:1120px;margin:0 auto;padding:0 24px}

  /* ===== 顶部导航 ===== */
  header{
    position:sticky;top:0;z-index:50;
    backdrop-filter:saturate(160%) blur(14px);
    background:rgba(251,252,255,.82);
    border-bottom:1px solid var(--line);
  }
  .nav{display:flex;align-items:center;justify-content:space-between;height:64px}
  .logo{display:flex;align-items:center;gap:10px;font-weight:700;letter-spacing:.5px}
  .logo i{
    width:30px;height:30px;border-radius:9px;display:inline-block;
    background:linear-gradient(135deg,var(--brand),var(--brand-2));
    box-shadow:0 6px 16px -8px rgba(91,91,240,.9);
  }
  .nav ul{display:flex;gap:26px;list-style:none;font-size:14px;color:var(--ink-2)}
  .nav ul a:hover{color:var(--brand)}
  @media (max-width:720px){.nav ul{display:none}}

  /* ===== 首屏 ===== */
  .hero{position:relative;overflow:hidden;padding:72px 0 56px}
  .hero:before,.hero:after{
    content:"";position:absolute;border-radius:50%;filter:blur(70px);opacity:.55;z-index:0;
  }
  .hero:before{width:420px;height:420px;left:-120px;top:-140px;background:radial-gradient(circle,#c9c8ff,transparent 68%)}
  .hero:after{width:460px;height:460px;right:-140px;top:40px;background:radial-gradient(circle,#b6f2e8,transparent 68%)}
  .hero .wrap{position:relative;z-index:1;display:grid;grid-template-columns:1.05fr .95fr;gap:48px;align-items:center}
  .tag{
    display:inline-flex;align-items:center;gap:8px;font-size:13px;color:var(--brand);
    background:rgba(91,91,240,.08);border:1px solid rgba(91,91,240,.18);
    padding:6px 14px;border-radius:999px;margin-bottom:20px;
  }
  h1{font-family:"Noto Serif SC",serif;font-size:clamp(30px,4.2vw,50px);line-height:1.25;letter-spacing:-.5px}
  h1 em{font-style:normal;background:linear-gradient(120deg,var(--brand),var(--brand-2));-webkit-background-clip:text;background-clip:text;color:transparent}
  .lead{margin-top:18px;font-size:16.5px;color:var(--ink-2);max-width:34em}
  .btns{display:flex;flex-wrap:wrap;gap:14px;margin-top:30px}
  .btn{
    display:inline-flex;align-items:center;gap:8px;padding:12px 24px;border-radius:12px;
    font-size:15px;font-weight:500;transition:.25s;border:1px solid transparent;
  }
  .btn-main{color:#fff;background:linear-gradient(120deg,var(--brand),#7b6cf6 60%,var(--brand-2));box-shadow:0 14px 26px -14px rgba(91,91,240,.85)}
  .btn-main:hover{transform:translateY(-2px)}
  .btn-ghost{border-color:var(--line);background:#fff;color:var(--ink)}
  .btn-ghost:hover{border-color:rgba(91,91,240,.4);color:var(--brand)}
  .hero-img{position:relative}
  .hero-img img{
    width:100%;border-radius:22px;box-shadow:var(--shadow);
    border:1px solid rgba(255,255,255,.7);
  }
  .hero-img span{
    position:absolute;left:-14px;bottom:22px;background:#fff;border:1px solid var(--line);
    border-radius:14px;padding:10px 16px;font-size:13px;color:var(--ink-2);box-shadow:var(--shadow);
  }
  @media (max-width:900px){
    .hero{padding:44px 0 36px}
    .hero .wrap{grid-template-columns:1fr;gap:32px}
    .hero-img{order:-1}
  }

  /* ===== 通用区块 ===== */
  section{padding:64px 0}
  .sec-head{max-width:640px;margin-bottom:38px}
  .sec-head h2{font-family:"Noto Serif SC",serif;font-size:clamp(23px,2.6vw,31px);letter-spacing:-.3px}
  .sec-head p{margin-top:12px;color:var(--ink-2);font-size:15.5px}
  .eyebrow{font-size:13px;letter-spacing:2px;color:var(--brand);font-weight:500;margin-bottom:10px}

  /* ===== 简介 + 数据 ===== */
  .intro{display:grid;grid-template-columns:1fr 1fr;gap:44px;align-items:center}
  .intro p+p{margin-top:14px}
  .intro .card{
    background:linear-gradient(160deg,#fff,#f6f8ff);
    border:1px solid var(--line);border-radius:22px;padding:12px;box-shadow:var(--shadow);
  }
  .intro .card img{border-radius:14px}
  .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:26px}
  .stat{border:1px solid var(--line);background:#fff;border-radius:16px;padding:16px 14px;text-align:center}
  .stat b{display:block;font-size:24px;font-family:"Noto Serif SC",serif;color:var(--brand)}
  .stat span{font-size:13px;color:var(--ink-2)}
  @media (max-width:900px){.intro{grid-template-columns:1fr;gap:28px}}

  /* ===== 图片展示区 ===== */
  .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
  figure{
    background:var(--card);border:1px solid var(--line);border-radius:20px;overflow:hidden;
    box-shadow:0 10px 30px -24px rgba(30,40,90,.5);transition:.3s;
  }
  figure:hover{transform:translateY(-4px);box-shadow:var(--shadow)}
  figure img{width:100%;aspect-ratio:1/1;object-fit:cover}
  figcaption{padding:16px 18px 20px}
  figcaption b{display:block;font-size:15.5px;margin-bottom:6px}
  figcaption small{color:var(--ink-2);font-size:13px;line-height:1.6}
  @media (max-width:820px){.gallery{grid-template-columns:1fr}}

  /* ===== 功能说明 ===== */
  .features{background:#0f1430;color:#e7eaff;border-radius:32px;padding:56px 40px}
  .features .eyebrow{color:#8ee9dc}
  .features h2{font-family:"Noto Serif SC",serif;font-size:clamp(23px,2.6vw,31px)}
  .features .sec-head p{color:#a9b1d6}
  .fgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:8px}
  .fcard{
    background:rgba(255,255,255,.055);border:1px solid rgba(255,255,255,.10);
    border-radius:18px;padding:22px 20px;transition:.3s;
  }
  .fcard:hover{background:rgba(255,255,255,.10);transform:translateY(-3px)}
  .fcard i{
    display:flex;align-items:center;justify-content:center;width:38px;height:38px;border-radius:11px;
    background:linear-gradient(135deg,rgba(91,91,240,.9),rgba(20,200,176,.9));margin-bottom:14px;
    font-style:normal;font-size:16px;font-weight:700;color:#fff;
  }
  .fcard b{display:block;font-size:15.5px;margin-bottom:6px}
  .fcard p{font-size:13.5px;color:#a9b1d6;line-height:1.7}
  @media (max-width:900px){.fgrid{grid-template-columns:1fr 1fr}.features{padding:40px 24px;border-radius:24px}}
  @media (max-width:560px){
    .fgrid{grid-template-columns:1fr}
    .stat{padding:14px 6px}
    .stat span{font-size:12px}
    .stat b{font-size:22px}
    .stats{gap:8px}
  }

  /* ===== 页脚 ===== */
  footer{border-top:1px solid var(--line);padding:34px 0;color:var(--ink-2);font-size:13.5px}
  footer .wrap{display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between;align-items:center}
  .reveal{opacity:0;transform:translateY(16px);transition:opacity .7s ease,transform .7s ease}
  .reveal.on{opacity:1;transform:none}
</style>
</head>
<body>

<header>
  <div class="wrap nav">
    <div class="logo"><i></i><span>AI 智慧学习助手</span></div>
    <ul>
      <li><a href="#intro">项目简介</a></li>
      <li><a href="#gallery">图片展示</a></li>
      <li><a href="#features">功能说明</a></li>
    </ul>
  </div>
</header>

<!-- ===== 首屏 ===== -->
<div class="hero">
  <div class="wrap">
    <div>
      <span class="tag">人工智能课程作业 · 智能学习工具</span>
      <h1>让每一次学习，<br>都有<em>AI 陪你走</em>。</h1>
      <p class="lead">
        AI 智慧学习助手是一个面向大学生的一站式学习网页应用：把提问、错题、复习计划和学情数据放在同一个页面里，
        用大模型把「查资料、啃难题、排计划」这些琐碎环节交给 AI，把时间留给真正的理解与思考。
      </p>
      <div class="btns">
        <a class="btn btn-main" href="#features">查看功能说明</a>
        <a class="btn btn-ghost" href="#gallery">浏览图片展示</a>
      </div>
    </div>
    <div class="hero-img">
      <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/EArLbG3KyoLIlZxxql5cdFNxnTf" alt="AI 智慧学习助手示意图">
      <span>示意图 · AI 生成</span>
    </div>
  </div>
</div>

<!-- ===== 项目简介 ===== -->
<section id="intro">
  <div class="wrap">
    <div class="intro reveal">
      <div>
        <div class="eyebrow">PROJECT</div>
        <h2 style="font-family:'Noto Serif SC',serif;font-size:clamp(23px,2.6vw,31px)">项目简介</h2>
        <p style="margin-top:16px;color:var(--ink-2)">
          这个网站本身就是一个「介绍型作品」：用简洁的排版、图文分区和数据卡片，
          讲清楚一款 AI 学习助手是什么、能解决什么问题、适合谁来用。全部内容放在一个 HTML 文件里，
          打开即可访问，无需安装任何软件。
        </p>
        <p style="color:var(--ink-2)">
          页面按「标题 — 简介 — 图片展示 — 功能说明」四段推进：先给一句让人记得住的主张，
          再用三张功能插图说明使用场景，最后用六张功能卡片交代产品能力，形成完整的介绍闭环。
        </p>
        <div class="stats">
          <div class="stat"><b>3</b><span>核心使用场景</span></div>
          <div class="stat"><b>6</b><span>功能模块</span></div>
          <div class="stat"><b>1</b><span>文件即整站</span></div>
        </div>
      </div>
      <div class="card">
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/EArLbG3KyoLIlZxxql5cdFNxnTf" alt="学习助手界面示意图">
      </div>
    </div>
  </div>
</section>

<!-- ===== 图片展示区 ===== -->
<section id="gallery" style="background:linear-gradient(180deg,#fbfcff,#f5f7ff)">
  <div class="wrap">
    <div class="sec-head reveal">
      <div class="eyebrow">GALLERY</div>
      <h2>图片展示区</h2>
      <p>三张插图分别对应「问、练、看」三个最常用的学习动作，风格统一，方便一眼看懂产品在做什么。</p>
    </div>
    <div class="gallery reveal">
      <figure>
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/ZhSxbMSo9o60kBx9hMzcouDTnOf" alt="智能问答示意图">
        <figcaption>
          <b>智能问答</b>
          <small>把课本里绕口的概念换成自己的话讲一遍，遇到不懂的随时追问，答案跟着上下文走。</small>
        </figcaption>
      </figure>
      <figure>
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/QkEmb7tdMoVkRzxbLfgc9J2JnZd" alt="错题解析示意图">
        <figcaption>
          <b>错题解析</b>
          <small>不止给答案：拆开每一步怎么来的，指出错在哪个环节，再补一道同类型的题。</small>
        </figcaption>
      </figure>
      <figure>
        <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/QD6obFongous90xy8YkczL7lnNb" alt="学习报告示意图">
        <figcaption>
          <b>学习报告</b>
          <small>把学习时长、进度和趋势画成图表，哪科在拖后腿、哪天效率最高，一眼就能看出来。</small>
        </figcaption>
      </figure>
    </div>
  </div>
</section>

<!-- ===== 功能说明 ===== -->
<section id="features">
  <div class="wrap">
    <div class="features reveal">
      <div class="sec-head">
        <div class="eyebrow">FEATURES</div>
        <h2>功能说明</h2>
        <p>六个模块围绕「课前预习 — 课中答疑 — 课后复盘」串成一条线，每个模块都可以单独使用。</p>
      </div>
      <div class="fgrid">
        <div class="fcard">
          <i>1</i>
          <b>智能问答</b>
          <p>支持多轮追问，能结合教材上下文解释概念，并给出可继续深挖的方向。</p>
        </div>
        <div class="fcard">
          <i>2</i>
          <b>错题解析</b>
          <p>按步骤拆解解题思路，定位知识盲点，自动生成同类型练习巩固。</p>
        </div>
        <div class="fcard">
          <i>3</i>
          <b>学习计划</b>
          <p>根据考试时间和当前进度排出每日任务，进度落后时会自动重排。</p>
        </div>
        <div class="fcard">
          <i>4</i>
          <b>文档速读</b>
          <p>上传讲义或论文，秒出摘要、关键词和重点段落，长文档不再从头啃。</p>
        </div>
        <div class="fcard">
          <i>5</i>
          <b>学情报告</b>
          <p>把学习时长、正确率和知识掌握度做成可视化图表，趋势变化清楚可见。</p>
        </div>
        <div class="fcard">
          <i>6</i>
          <b>随时可用</b>
          <p>纯前端网页，电脑和手机浏览器直接打开，不用安装客户端、不用注册。</p>
        </div>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <span>AI 智慧学习助手 · 人工智能课程作业</span>
    <span>静态网页作品 / HTML + CSS 实现</span>
  </div>
</footer>

<script>
  // 滚动进入视口时淡入，减少一次性铺满页面的生硬感
  var items = document.querySelectorAll('.reveal');
  if ('IntersectionObserver' in window) {
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (e.isIntersecting) { e.target.classList.add('on'); io.unobserve(e.target); }
      });
    }, { threshold: 0.12 });
    items.forEach(function (el) { io.observe(el); });
  } else {
    items.forEach(function (el) { el.classList.add('on'); });
  }
</script>
</body>
</html>

```

</details>

## 许可与说明

本项目内容（文案、配图）仅供课程学习与展示使用；配图由 AI 生成。代码可自由参考。
