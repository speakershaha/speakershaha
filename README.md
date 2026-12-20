# Xiaosheng Han · speakershaha

Electronic Information Engineering undergraduate at Southwest University  
西南大学电子信息工程本科生 · 低资源信号处理与工程验证

**Can a streaming C99 estimator match Python and still miss the underlying spectrum?**  
C99 和 Python 算得一样，为什么仍可能偏离真实频谱？

[Portfolio · 作品集](https://speakershaha.github.io/) · [PSD study](https://speakershaha.github.io/case-study/) · [中文技术报告](https://speakershaha.github.io/case-study/zh/) · [CV](https://speakershaha.github.io/assets/cv/CV.pdf) · [Email · 邮件](mailto:hanxiaosheng536@gmail.com)

**[xarray #12055](https://github.com/pydata/xarray/pull/12055) · Merged 2026-12-15**  
Fixed positional deletion in `Dataset.drop_isel` with duplicate coordinate labels and added a [regression test](https://github.com/pydata/xarray/pull/12055/files). The PR records AI assistance and local review.  
修复坐标标签重复时按位置删除报错的问题。改动限于 `drop_isel`，附回归测试及 AI 协助说明。

## Two ways to check a spectrum · 频谱的两种核验

**[robust-psd-bench](https://github.com/speakershaha/robust-psd-bench) → [robust-psd-c](https://github.com/speakershaha/robust-psd-c)**

- **Estimator error.** With injected energy and duty cycle fixed, splitting a 256-sample burst into single samples raised median Welch band MAE by [3.8823 dB](https://github.com/speakershaha/robust-psd-bench/blob/ede064e1b0d7b786e59d4ebb11cd974acf31ab4f/results/pilot-01/summary.json#L5-L77).  
  **估计误差**取决于干扰的分布。这里比较的是合成白噪声上的配对结果。
- **Implementation error.** The largest Python–C99 bin difference was [3.42 × 10⁻¹⁴ dB across 14,124 PSD comparisons](https://github.com/speakershaha/robust-psd-c/blob/48db378805e934d69268af0df81d2465a8f9785a/README.md#L70-L86).  
  **实现误差**很小，不能证明估计器在所有场景都准确。Cortex-M4F 检查使用 QEMU，未做实板计时。

## Four counterexamples · 四个反例

- [Streaming DSP RTL](https://github.com/speakershaha/streaming-dsp-rtl) — Move a stall by one clock and the loss ranking reverses.  
  第二次停顿后移一拍，两种抽取策略的丢样排序反转。
- [OFDM receiver](https://github.com/speakershaha/ofdm-receiver-lab) — Zero wrong locks, yet all 384 synthetic frames had bit errors.  
  配对主测试中，分支搜索零错锁，384 帧却全部有误码。
- [Silverbox identification](https://github.com/speakershaha/silverbox-system-identification) — A refined model beats its own one-step prediction in a synthetic free run.  
  在 950 个合成评分点上，递推优化后，自由运行误差反而小于单步误差。
- [Digital trace analysis](https://github.com/speakershaha/digital-trace-analysis) — At 50 MHz and phase 7/8, 49 ns and 51 ns pulses look identical.  
  两种脉宽跨过 50 ns 门限，采样结果却相同，只能保留待复核结论。

AI assisted the engineering work and local tests. My independent reproduction is pending.  
AI 参与工程实现与本地测试，本人待独立复验。四个反例均用合成输入，频谱研究另有第三方录音叠加合成干扰的测试。
