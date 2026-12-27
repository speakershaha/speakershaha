# Xiaosheng Han · speakershaha

Electronic Information Engineering undergraduate at Southwest University. I study how a measurement can look right even when the input is incomplete.

西南大学电子信息工程本科生。关注信号处理、嵌入式测量和验证，尤其是数据不完整时，哪些读数依然可信。

[Portfolio · 作品集](https://speakershaha.github.io/) · [CV](https://speakershaha.github.io/assets/cv/CV.pdf) · [中文简历](https://speakershaha.github.io/assets/cv/CV-zh.pdf) · [Email · 邮件](mailto:hanxiaosheng536@gmail.com)

## When should a display stay blank? · 什么时候应该留空？

**[Lock-in measurement lab](https://github.com/speakershaha/lockin-measurement-lab)** · [Case study](https://speakershaha.github.io/lockin/) · [中文案例](https://speakershaha.github.io/lockin/zh/) · [Video](https://speakershaha.github.io/assets/lockin/demo.mp4)

Two simulated windows produce the same I and Q, but one is missing a sample. C receives and dequeues the frames. Before display, Python compares the batch digest with a trusted digest from the source handshakes. Erasing a gap flag in transit hides all 16 frames from the display. A zero silently inserted before capture escapes detection.

两个窗口的投影相同，旧接收端都可能显示 **0°**。C 负责接收和出队。显示前，Python 将整批摘要与源端握手记录生成的可信摘要比对。传输中擦除缺样标志，整批 16 帧都不显示。采集前静默补零则无法检出。[复跑与反例](https://github.com/speakershaha/lockin-measurement-lab/blob/6478e35a4c921aa62bab28dcd80d7f49428b82df/VALIDATION.md)

## Two errors in a spectrum · 频谱里的两种误差

**[robust-psd-bench](https://github.com/speakershaha/robust-psd-bench) + [robust-psd-c](https://github.com/speakershaha/robust-psd-c)** · [Study](https://speakershaha.github.io/case-study/) · [中文报告](https://speakershaha.github.io/case-study/zh/)

- **Estimator error.** At fixed duty and energy, splitting a 256-sample burst into isolated samples raised median Welch band MAE by [3.8823 dB](https://github.com/speakershaha/robust-psd-bench/blob/ede064e1b0d7b786e59d4ebb11cd974acf31ab4f/results/pilot-01/summary.json). 合成实验中，干扰总能量相同，分布改变仍会影响估计误差。
- **Implementation error.** Across [14,124 PSD comparisons](https://github.com/speakershaha/robust-psd-c/blob/48db378805e934d69268af0df81d2465a8f9785a/README.md#L70-L86), the largest Python–C99 bin difference was about 3.42e-14 dB. 两种实现高度一致，仍可能同时偏离参考谱。

## Four experiments to rerun · 四个可复跑的实验

| Project | What changes the answer? |
| --- | --- |
| [OFDM receiver](https://github.com/speakershaha/ofdm-receiver-lab) | Branch search matched dense decisions on 384 synthetic bursts. 频偏 +8,499 Hz 时，两者分别接受 6/16 和 10/16 个突发。 |
| [Streaming DSP RTL](https://github.com/speakershaha/streaming-dsp-rtl) | Move a stall by one sample and the loss ranking reverses. 第二次停顿从样点 12 移至 13，两策略丢样数从 1 比 2 变为 2 比 1。 |
| [Silverbox identification](https://github.com/speakershaha/silverbox-system-identification) | A free run beat one-step prediction after simulation fitting. 在 950 个合成留出点上，自由运行误差反而更小。 |
| [Digital trace analysis](https://github.com/speakershaha/digital-trace-analysis#compare-two-time-axes) | A 0.3 ps row difference hides a 0.6 ps grid error. 以 0.4 ps 为容差，只对比同一行会漏报。 |

## Upstream work · 上游协作

- **Merged · 已合并** — [xarray #12055](https://github.com/pydata/xarray/pull/12055). Fixed positional deletion in `Dataset.drop_isel` with duplicate coordinate labels. 修复重复坐标下的按位置删除，附回归测试。
- **Open · 未合并** — [python-quantities #312](https://github.com/python-quantities/python-quantities/pull/312). Documented angular velocity and frequency for one cycle per turn. 补充每转一个周期时的单位换算说明。

The examples above use synthetic inputs, software comparisons and simulation. AI-assisted development and testing. Independently reviewed and verified by the project author. AI also assisted with writing.

以上案例未做实板测量。AI 辅助开发与测试。项目作者已独立复检。AI 亦协助撰写。
