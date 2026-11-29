# Phigros Charter

网页版 Phigros 谱面编辑器（TypeScript + Vite + PixiJS，自带 WebGL2 兜底渲染）。

在线使用：https://lizms0818.github.io/phigros-charter/

## 功能
- 官方 formatVersion 3 谱面解析（噪域/判定线/事件按官方坐标与缓动换算）
- 判定线 + 事件编辑（位移/旋转/透明度/速度），缓动 29 项与起终点
- 长条时间以“小节:分子/分母”显示，音符类型工具条与快捷键
- 官方材质皮肤（Phigros Official，含命中特效）与打击音效（tap/drag/flick）
- 导入谱面 JSON / .pez、导入音乐与曲绘、导出 webm 视频
- 音符窗口化渲染（2 万音符可编辑不卡）

## 本地开发
```
cd editor
npm install
npm run dev
```
构建：`npm run build`，产物同步到本仓库 `docs/`，由 GitHub Pages 发布。
