# 隐私政策镜像 · 《失落遗迹 / Lost Ruins》

这个仓库只做一件事：**给隐私政策页做个备用地址**。

| | 地址 |
| --- | --- |
| 正式地址 | <https://baolongzhanshi.online/privacy/> |
| 镜像地址（本仓库） | <https://dayongdi.github.io/lostruins-privacy/> |

## 为什么要有镜像

TapTap 后台填的隐私政策链接，审核员会点开看。正式地址跑在自己的云服务器上，
机器挂了 / 欠费了 / 出故障了，链接就打不开，审核可能因此被卡。
本仓库托管在 GitHub Pages，跟那台机器完全无关，作为兜底。

**主站挂了的应急操作**：把 TapTap 开发者后台的「隐私政策链接」改成上面的镜像地址，1 分钟生效。

## 内容从哪来

不要直接在本仓库改 `index.html`。源文件在游戏仓库：

```
GameOne/docs/privacy.html
```

改完在游戏仓库跑：

```bash
tools/sync_privacy_mirror.sh
```

脚本会把 `docs/privacy.html` 覆盖到这里的 `index.html` 并推送，
所以两边内容永远一致（可以用 md5 对）。

## 注意

`github.io` 在中国大陆的访问速度不稳定，偶尔会连不上。
镜像的定位是「主站挂了的临时替代」，不是主要入口。
如果希望兜底地址在国内也稳，可以再挂一份到腾讯云 COS / 阿里云 OSS 的静态网站托管，
那边是境内 CDN，比 GitHub Pages 可靠得多。
