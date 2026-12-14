# 宇宙學粒子網格模擬 Particle-Mesh Cosmology

2D Particle-Mesh N-body 教學模擬：在膨脹的共動座標中演化 4,096 個粒子，
看宇宙網（filaments / nodes / voids）如何由重力形成。單一 `index.html`，零外部相依。

## 功能
- 自製 radix-2 FFT（1D/2D）、CIC 質量分配與內插、頻域 Poisson 求解 ∇²φ=(3/2)Ωm δ/a
- Zel'dovich 近似初始條件：高斯隨機場、功率譜 P(k)∝kⁿ、可調自由流平滑（HDM）
- 平坦 ΛCDM 背景 E(a)、成長率 f≈Ωm(a)^0.55、週期邊界
- 預設：CDM / HDM / 低 Ωm / 強漲落；粒子與密度場雙檢視；即時 δ rms、最大 δ、質量守恆讀數
- `window.__app` 暴露 fft1d/fft2d、cicAssign、solvePoisson、initSim、stepSim 供測試

## 免責聲明
非營利教育用途之教學模型／示意（2D、64×64 網格、簡化積分與單位），
結果為近似，不代表真實宇宙學 N-body 模擬精度。
