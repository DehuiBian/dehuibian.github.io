---
layout: single
title: "Pixel Art"
permalink: /pixelart/
author_profile: true
---

<!-- 强制覆盖主题默认宽度，并彻底去除任何可能的边框 -->
<style>
  /* 1. 解除父级宽度限制，铺满页面 */
  .page__content, .archive {
    max-width: 100% !important;
  }

  /* 2. 彻底清除所有表格元素的相关边框（防止旧代码残留或主题干扰） */
  table, thead, tbody, tr, th, td {
    border: none !important;
    border-collapse: collapse !important;
    background: transparent !important;
  }

  /* 3. 自定义左右布局 */
  .pixel-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
    width: 100%;
    border: none !important; /* 确保行没有边框 */
  }

  /* 4. 左侧图片容器 (占 25%) */
  .pixel-left {
    width: 25%;
    padding-right: 15px;
    border: none !important;
  }

  /* 5. 右侧图片容器 (占 75%) */
  .pixel-right {
    width: 75%;
    padding-left: 15px;
    border: none !important;
  }

  /* 6. 确保图片本身没有边框，并自适应宽度 */
  .pixel-row img {
    width: 100%;
    height: auto;
    display: block;
    border: none !important;
    box-shadow: none !important; /* 去除图片可能自带的阴影 */
  }
</style>

<!-- 以下是 8 行图片的布局 -->
<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt2.jpg" alt="PixelArt2">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt2-0.jpg" alt="PixelArt2-0">
  </div>
</div>

<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt3.jpg" alt="PixelArt3">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt3-0.jpg" alt="PixelArt3-0">
  </div>
</div>

<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt4.jpg" alt="PixelArt4">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt4-0.jpg" alt="PixelArt4-0">
  </div>
</div>

<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt5.jpg" alt="PixelArt5">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt5-0.jpg" alt="PixelArt5-0">
  </div>
</div>

<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt6.jpg" alt="PixelArt6">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt6-0.jpg" alt="PixelArt6-0">
  </div>
</div>

<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt7.jpg" alt="PixelArt7">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt7-0.jpg" alt="PixelArt7-0">
  </div>
</div>

<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt8.jpg" alt="PixelArt8">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt8-0.jpg" alt="PixelArt8-0">
  </div>
</div>

<div class="pixel-row">
  <div class="pixel-left">
    <img src="/assets/images/PixelArt9.jpg" alt="PixelArt9">
  </div>
  <div class="pixel-right">
    <img src="/assets/images/PixelArt9-0.jpg" alt="PixelArt9-0">
  </div>
</div>
