# 混音 Reverb & Delay 计算器

一个网页版小工具：输入歌曲 BPM，算出混响和延迟该设多少。

**在线使用：https://sqt3089912177.github.io/mixing-reverb-delay-calculator/**

## 功能

### 功能一：Reverb 混响 Decay 与 Predelay

- 输入 BPM，自动算出不同拍数档位下的总混响时长和建议 Decay
- 总混响时长 = Predelay + Decay，尾巴落在拍点上结束，不糊下一拍
- Predelay 同步推荐，标出人声甜点区间 15–40ms
- 空间感预设：贴身紧凑 Room、标准流行人声 Plate、宽广抒情 Hall / Ballad

### 功能二：Delay 延迟时间矩阵

- 1/1 到 1/64 各时值的标准、附点、三连音延迟毫秒数
- 常用延迟一键复制：1/4 拍、1/8 拍、1/8 附点、1/16 拍
- Slapback 区间标注（70–130ms）

## 其他

- TAP 测速：连续点击或按 T 键测 BPM
- 曲风预设：抒情 Ballad、R&B / Hip-Hop、Pop 流行、电子 / 轻快、House / EDM、Trap / Dubstep、Drum & Bass
- 点击任意毫秒数值即可复制，直接粘贴到 DAW / 插件

## 计算逻辑

基于 4/4 拍：1 拍（1/4 音符）= 60000 / BPM（ms），附点 ×1.5，三连音 ×2/3，频率 Hz = 1000 / ms，混响 Decay = 总时长 − Predelay。

## 说明

数值是按拍点对齐的起点，不是死规矩。混响大小、EQ、阻尼还要结合编曲密度用耳朵定。
