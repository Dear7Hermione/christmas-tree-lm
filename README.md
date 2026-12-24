# 拾光圣诞 · 冰雪星蓝版

基于原版「拾光圣诞」前端工程部署的个人版本，目标是通过 GitHub Pages 提供手机可访问的网页。

- 主题：冰雪星蓝（ice）
- 默认形态：圣诞树
- 不预置个人照片；可在页面内选择照片
- 保留原版 Three.js 场景、照片球、形态切换与手势交互代码

## 在线访问

启用 GitHub Pages 并完成首次部署后，访问：

https://dear7hermione.github.io/christmas-tree-lm/

## 手机使用

建议先在 Safari / Chrome 中打开验证。微信内置浏览器可能受 WebGL、摄像头权限及缓存策略影响；如果微信内无法正常显示，可选择“在浏览器打开”。触控旋转、缩放和照片点击优先于摄像头手势。

## 手势模型说明

原版部署脚本会从外部源准备 MediaPipe 运行库和 hand_landmarker.task 模型。GitHub Pages 不运行 Python 部署脚本，因此手势识别资源仍需单独确认；如果模型尚未就绪，3D 场景和触控功能不应被误认为已经完成手势支持。

## 来源与版权

本仓库基于原作者项目的前端发布文件进行个人部署适配，原版项目、代码及相关素材的权利归原作者及各自权利人所有。上游项目：https://github.com/Iris-change/shiguang-christmas-tree
