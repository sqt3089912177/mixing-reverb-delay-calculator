# 混音工具箱

录音棚日常速查工具集，单文件、零依赖，手机和桌面都能用。输入 BPM，实时算出混响、延迟和压缩器的常用参数，点一下就能复制数值。

## 在线使用

https://sqt3089912177.github.io/mixing-reverb-delay-calculator/

手机可加入主屏幕，桌面可收藏，打开就能用。

## 工具一：Reverb & Delay 计算器

- **Reverb 混响（按小节）**：按 BPM 算 Decay 时值（1/2、1、2、4 小节）
- **Predelay 预延迟推荐**：1/64、1/32、1/16 甜点值与毫秒数
- **Delay 延迟时值矩阵**：1/4、1/8、1/16、1/32 等普通 / 附点 / 三连音时值
- BPM 可用滑杆、± 按钮、数字输入或 Tap 测速，结果一键复制

## 工具二：压缩器 Attack / Release 速查器

- **Release 回弹（跟拍）**：按 BPM 算跟拍的 Release 时值
- **Attack 起音速查**：不同乐器 / 人声的 Attack 参考
- **GR / Ratio 速算**：增益衰减与压缩比换算
- **dB ↔ 线性比例**：分贝与线性比例互转

## 本地使用

下载仓库里的 HTML 文件，双击用浏览器打开即可：`index.html` 是工具箱入口，`reverb.html` 和 `compressor.html` 可单独使用。无需联网或安装。

## 说明

- 时值按 4/4 拍计算，Decay、Attack、Release 都是参考起点，最终按听感微调
- 纯 HTML/CSS/JS，无追踪、无数据收集

Built for mixing sessions.
