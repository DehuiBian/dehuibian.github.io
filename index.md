---
layout: archive
author_profile: true
title: "About Me"
---

<!-- GoatCounter 后台统计（保留） -->
<script data-goatcounter="https://dehuibian.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>

<style>
/* 顶部标题同行栏 */
.about-stats-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  margin: -2.6rem 0 1.6rem 0;
  flex-wrap: wrap;
  position: relative;
  z-index: 10;
}
.about-stats-left {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  margin-left: 9.5rem; /* 紧贴 About Me 标题右侧 */
}
.about-stats-right {
  display: inline-flex;
  align-items: center;
  margin-left: auto;
}

.gc-visit-widget {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.3rem 0.75rem;
  background: #f8f9fa;
  border: 1px solid #e5e7eb;
  border-radius: 999px;
  font-size: 0.85rem;
  color: #555;
  box-shadow: 0 1px 2px rgba(0,0,0,0.04);
  white-space: nowrap;
}

.heart-widget {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.28rem 0.75rem;
  background: #fff5f5;
  border: 1px solid #fecdd3;
  border-radius: 999px;
  cursor: pointer;
  user-select: none;
  transition: background 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease, transform 0.15s ease;
  font-size: 0.85rem;
  color: #be123c;
  white-space: nowrap;
}
.heart-widget:hover {
  background: #ffe4e6;
  border-color: #fda4af;
  box-shadow: 0 2px 6px rgba(244, 63, 94, 0.15);
}
.heart-widget:active {
  transform: scale(0.96);
}
.heart-icon {
  display: inline-block;
  font-size: 1.1rem;
  line-height: 1;
  transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
  transform-origin: center;
}
.heart-widget:hover .heart-icon {
  transform: scale(1.35);
}
.heart-widget.liked .heart-icon {
  transform: scale(1.15);
  animation: heartPop 0.35s ease;
}
.heart-widget.liked {
  background: #ffe4e6;
  border-color: #fb7185;
}
.heart-count {
  font-weight: 700;
  color: #9f1239;
  min-width: 1.2em;
  text-align: left;
}

@keyframes heartPop {
  0% { transform: scale(1); }
  40% { transform: scale(1.55); }
  70% { transform: scale(0.95); }
  100% { transform: scale(1.15); }
}
</style>

<!-- 顶部统计栏（直接渲染，不会丢失） -->
<div class="about-stats-top">
  <div class="about-stats-left">
    <span id="heart-widget" class="heart-widget" title="Send a little red heart">
      <span id="heart-icon" class="heart-icon">🤍</span>
      <span id="heart-count" class="heart-count">0</span>
    </span>
  </div>

  <div class="about-stats-right">
    <div class="gc-visit-widget">
      <span>👀 Total Visits:</span>
      <span id="gc-visitor-count" style="font-weight: 700; color: #2c3e50;">0</span>
    </div>
  </div>
</div>

Hi there! My name is **Dehui Bian**. Dehui is my given name, Bian is my family name.

My research interests focus on the integration of **water resources management**, **hydrology**, **flood risk analysis**, **wetland ecosystems**, and **hydrological modelling** to address water-related challenges.

I graduated from the School of Environment, [Beijing Normal University](https://www.bnu.edu.cn) in October 2023 with a Ph.D. degree majoring in Environmental Science. My research topic was about **water resource spatial equilibrium**. The topic of my Ph.D. thesis is *"Measurements and Regulation Strategies of China's Urban Water Resource Spatial Equilibrium under the Background of High-Quality Development"*. You may find it at [Figshare](https://figshare.com/s/ae82d63fbe074280dfee) or [Bian-tastic Cloud](https://file-preview.lx.netease.com/onlinePreview?officePreviewType=pdf&fullFileName=%25E8%25BE%25B9%25E5%25BE%2597%25E4%25BC%259A%25E5%258D%259A%25E5%25A3%25AB%25E8%25AE%25BA%25E6%2596%2587.pdf&url=https%3A%2F%2Fedisk-cdn.office.163.com%2Fdisk%252F2026%252F06%252F24%252Fd567bf4d74ac46939de017b6e28251c3.pdf%3FSignature%3DpSSP8Wt9obrm1NQXWbq6oulMKeyEiIVDvnk1gDy8fJI%253D%26Expires%3D1782264866%26NOSAccessKeyId%3Dc13174d8c5e24f68ac17df16f7a0aab7%26download%3D%25E8%25BE%25B9%25E5%25BE%2597%25E4%25BC%259A%25E5%258D%259A%25E5%25A3%25AB%25E8%25AE%25BA%25E6%2596%2587.pdf%26filename%3D%25E8%25BE%25B9%25E5%25BE%2597%25E4%25BC%259A%25E5%258D%259A%25E5%25A3%25AB%25E8%25AE%25BA%25E6%2596%2587.pdf&fid=295a49ffb59bc5b5af5a2f264cbbc34e&product=E_DISK).

I have published some academic papers, you may find them at my [**Scopus Profile**](https://www.scopus.com/authid/detail.uri?authorId=57217677784) or my [**Google Profile**](https://scholar.google.com/citations?user=jgljlHoAAAAJ&hl=en&oi=ao).

I am currently working at **Jilin Province Hydraulic Research Institute** **[吉林省水利科学研究院]**, which belongs to [Jilin Provincial Department of Water Resources](https://slt.jl.gov.cn). The working environment is good, and my colleagues are very kind and friendly to me.

In my spare time, I enjoy developing automated softwares, getting close to nature, and I also like doing [pixel art creation](https://www.bilibili.com/video/BV1yFFFzpEeV/?spm_id_from=333.1387.homepage.video_card.click&vd_source=4595e507882d4d13deb3445101e60309) via codes. More Pixel Art Creation finished by Dr. Dehui Bian, you may find it at [Dr. Dehui Bian's Pixel Art](https://dehuibian.github.io/pixelart/). The painting below, is the one I redraw myself by using VBA language. Not bad, huh?

<div style="text-align:left; margin:1.5rem 0 2rem;">
  <img src="/images/PixelArt1.jpg" alt="Pixel art by Dehui Bian" style="max-width:100%; height:auto; border-radius:6px;">
  <div style="font-size:0.85rem; color:#777; margin-top:0.5rem;">The Starry Night by Vincent van Gogh, is not subject to any copyright dispute and is free to be reused and adapted, it is a public-domain work right now. Vincent van Gogh passed away in 1890, and the copyright protection for his works expired long ago.</div>
</div>

I am also an **Editorial Board Member** of:

- [*Sustainable Water Resources Management*](https://link.springer.com/journal/40899) (IF: 2.1) — Springer
- [*Water Practice & Technology*](https://iwaponline.com/wpt) (IF: 1.8) — IWA Publishing
- [*Global Environmental Change Advances*](https://www.sciencedirect.com/journal/global-environmental-change-advances) (CiteScore: 1.9) — Elsevier
- [*Discover Water*](https://link.springer.com/journal/43832) — Springer

Please submit your manuscripts to these scientific journals if they align with your research field.

I previously worked full-time as a Publishing Specialist for the [*Sustainability*](https://www.mdpi.com/journal/sustainability) (IF: 4.1) journal of [MDPI](https://www.mdpi.com) company. Although I am no longer affiliated with this journal, I must say that its author services are truly outstanding. If you have relevant manuscripts, please feel free to submit them to this journal.

I am a reasonable person, and I am easy-going. If you are interested in my research, outdoor activities, or pixel art, do not hesitate to contact me.

> Recently, I have to say, I need a research fund so badly that my empty bank account just started writing its own funding proposal. 😄

**Email:** [dehui@mail.bnu.edu.cn](mailto:dehui@mail.bnu.edu.cn) / [201931180020@mail.bnu.edu.cn](mailto:201931180020@mail.bnu.edu.cn)  
**Tel:** +86 135-9648-7890 (Please do not call me unless it is really necessary — because I check my mailbox every day!)

<div style="text-align:center; color:#666; margin:3rem 0 2rem; font-size:0.95rem;">
  🟢 Status: Reading Papers, Writing Papers, Waiting for Reviewers' Comments, Applying Fund
</div>

<script>
(function () {
  // ============================================================
  // 配置：使用无延迟公共计数服务 Abacus
  // 命名空间：dehuibian_github_io
  // ============================================================
  var NS = "dehuibian_github_io";
  var BASE = "https://abacus.jasoncameron.dev";

  // ========== 1. Total Visits 实时逻辑 ==========
  var visitorCountEl = document.getElementById("gc-visitor-count");
  var VISIT_STORAGE = "dehui_visit_count_v2";

  function setVisitUI(val) {
    if (!visitorCountEl) return;
    var num = (typeof val === "number" && !isNaN(val)) ? val : 0;
    visitorCountEl.textContent = num;
  }

  // 页面打开瞬间：先从本地恢复，避免闪烁
  var localVisit = parseInt(localStorage.getItem(VISIT_STORAGE) || "0", 10);
  if (isNaN(localVisit) || localVisit < 0) localVisit = 0;
  setVisitUI(localVisit);

  // 每次页面加载：向 Abacus 请求 +1（实时全网计数）
  fetch(BASE + "/hit/" + NS + "_visits")
    .then(function (res) { return res.json(); })
    .then(function (data) {
      if (data && typeof data.value === "number") {
        localVisit = data.value;
        localStorage.setItem(VISIT_STORAGE, String(localVisit));
        setVisitUI(localVisit);
      }
    })
    .catch(function () {
      // 网络失败：本地乐观 +1 显示，保证即时反馈
      localVisit += 1;
      localStorage.setItem(VISIT_STORAGE, String(localVisit));
      setVisitUI(localVisit);
    });

  // ========== 2. 小红心实时逻辑 ==========
  var heartWidget = document.getElementById("heart-widget");
  var heartIcon = document.getElementById("heart-icon");
  var heartCountEl = document.getElementById("heart-count");
  var HEART_STORAGE_COUNT = "dehui_heart_count_v2";
  var HEART_STORAGE_LIKED = "dehui_heart_liked_v2";

  function setHeartUI(val) {
    if (!heartCountEl) return;
    var num = (typeof val === "number" && !isNaN(val)) ? val : 0;
    heartCountEl.textContent = num;
  }

  function markLikedUI() {
    if (!heartWidget || !heartIcon) return;
    heartWidget.classList.add("liked");
    heartIcon.textContent = "❤️";
    heartWidget.title = "Thank you for the heart! ❤️";
  }

  var localHeart = parseInt(localStorage.getItem(HEART_STORAGE_COUNT) || "0", 10);
  if (isNaN(localHeart) || localHeart < 0) localHeart = 0;
  var liked = localStorage.getItem(HEART_STORAGE_LIKED) === "1";

  // 初始化 UI
  setHeartUI(localHeart);
  if (liked) markLikedUI();

  // 拉取当前红心数（不自动 +1）
  fetch(BASE + "/get/" + NS + "_hearts")
    .then(function (res) { return res.json(); })
    .then(function (data) {
      if (data && typeof data.value === "number") {
        localHeart = data.value;
        localStorage.setItem(HEART_STORAGE_COUNT, String(localHeart));
        setHeartUI(localHeart);
      }
    })
    .catch(function () {
      setHeartUI(localHeart);
    });

  // 点击红心：立即响应 + 全网 +1
  if (heartWidget) {
    heartWidget.addEventListener("click", function () {
      // 已经点过：仅播放弹跳动画，不重复计数
      if (localStorage.getItem(HEART_STORAGE_LIKED) === "1") {
        heartWidget.classList.remove("liked");
        void heartWidget.offsetWidth;
        heartWidget.classList.add("liked");
        return;
      }

      // 立即本地反馈：心变红、数字+1、弹跳动画
      localHeart += 1;
      localStorage.setItem(HEART_STORAGE_COUNT, String(localHeart));
      localStorage.setItem(HEART_STORAGE_LIKED, "1");
      setHeartUI(localHeart);
      markLikedUI();

      heartWidget.classList.remove("liked");
      void heartWidget.offsetWidth;
      heartWidget.classList.add("liked");

      // 异步向全网真实 +1（无延迟接口）
      fetch(BASE + "/hit/" + NS + "_hearts")
        .then(function (res) { return res.json(); })
        .then(function (data) {
          if (data && typeof data.value === "number") {
            localHeart = data.value;
            localStorage.setItem(HEART_STORAGE_COUNT, String(localHeart));
            setHeartUI(localHeart);
          }
        })
        .catch(function () {
          // 失败也保留本地 +1
          setHeartUI(localHeart);
        });

      // 同时保留 GoatCounter 事件上报，用于后台统计明细
      if (window.goatcounter && typeof window.goatcounter.count === "function") {
        window.goatcounter.count({
          path: "heart",
          title: "Heart",
          event: true
        });
      }
    });
  }
})();
</script>
