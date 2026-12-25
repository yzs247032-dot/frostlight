# FROSTLIGHT
银白圣诞魔法粒子互动网页。当前版本采用单文件 `index.html`，方便直接在 GitHub 网页端维护。

## 部署
1. 将 `index.html` 放在仓库根目录。
2. GitHub 仓库 Settings → Pages。
3. Build and deployment 选择 Deploy from a branch。
4. Branch 选择 `main`，目录选择 `/(root)`，保存。
5. 等待部署完成后打开 GitHub Pages 地址。

## 操作
- 点击“开启圣诞魔法”
- 下方按钮可切换圣诞树、名字、星云、祝福
- 点击“开启手势”并允许摄像头权限
- 手势识别依赖浏览器摄像头权限及外部 CDN，建议通过 HTTPS 的 GitHub Pages 访问

## 注意
本文件是可运行的第一版实现。高级视觉细节、真正分阶段的粒子解体、精准的滑动方向校准和低端设备性能调优仍可继续迭代。手势识别的捏合、张掌、握拳是基础阈值识别，实际设备上需要测试和调整。
