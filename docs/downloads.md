---
title: 下载与部署
hide:
  - navigation
  - toc
---

# 下载与部署

选择与你的运行环境对应的安装方式。

<div class="wa-downloads" id="wa-downloads">
  <p class="wa-downloads-status" role="status">正在读取最新发布版本...</p>
  <div class="wa-downloads-grid">
    <a class="wa-download-card wa-card wa-card--interactive" id="wa-vos-package" href="https://github.com/huluxiaohuowa/wa-dd-docs/releases/latest" target="_blank" rel="noopener">
      <span class="wa-download-title">VOS 应用安装包</span>
      <span class="wa-download-meta">在 ictrek.app / VOS 应用商店中导入安装。</span>
      <span class="wa-download-action">获取安装包 <span aria-hidden="true">↗</span></span>
      <span class="wa-download-name"></span>
    </a>
    <a class="wa-download-card wa-card wa-card--interactive" id="wa-deploy-package" href="https://github.com/huluxiaohuowa/wa-dd-docs/releases/latest" target="_blank" rel="noopener">
      <span class="wa-download-title">独立部署包</span>
      <span class="wa-download-meta">在独立服务器上启动或更新 WA-DD。</span>
      <span class="wa-download-action">获取部署包 <span aria-hidden="true">↗</span></span>
      <span class="wa-download-name"></span>
    </a>
  </div>
  <p class="wa-downloads-fallback">
    <a href="https://github.com/huluxiaohuowa/wa-dd-docs/releases/latest" target="_blank" rel="noopener">在 GitHub 查看发布详情</a>
  </p>
</div>

<script>
(function () {
  var repo = "huluxiaohuowa/wa-dd-docs";
  var latestReleaseUrl = "https://github.com/" + repo + "/releases/latest";
  var status = document.querySelector("#wa-downloads .wa-downloads-status");
  var vos = document.getElementById("wa-vos-package");
  var deploy = document.getElementById("wa-deploy-package");

  function setCard(card, asset) {
    card.href = asset.browser_download_url;
    card.querySelector(".wa-download-name").textContent = asset.name;
  }

  function findAsset(assets, pattern) {
    return assets.find(function (asset) {
      return pattern.test(asset.name);
    });
  }

  fetch("https://api.github.com/repos/" + repo + "/releases/latest", {
    headers: { Accept: "application/vnd.github+json" }
  })
    .then(function (response) {
      if (!response.ok) {
        throw new Error("release request failed: " + response.status);
      }
      return response.json();
    })
    .then(function (release) {
      var assets = release.assets || [];
      var vosAsset = findAsset(assets, /^wa-dd_[0-9]+\.[0-9]+\.[0-9]+_pull\.tar$/);
      var deployAsset = findAsset(assets, /^wa-dd_deploy_[0-9]+\.[0-9]+\.[0-9]+\.tar\.gz$/);
      if (!vosAsset || !deployAsset) {
        throw new Error("expected package assets were not found");
      }
      setCard(vos, vosAsset);
      setCard(deploy, deployAsset);
      status.textContent = "当前最新版本：" + release.tag_name;
    })
    .catch(function () {
      status.textContent = "暂时无法自动读取最新发布版本。";
      vos.href = latestReleaseUrl;
      deploy.href = latestReleaseUrl;
    });
})();
</script>
