## 题面

设 $\mu$ 是 T 上的测度，使得 Banach 空间 $L^1 (\mu)$ 可分。试证：$L^1 (\mu)$ 到强对偶 $F'$（任意 Banach 空间 $F$ 的强对偶）中的每个连续线性映射，都可以由形如 $g\mapsto \int g\mathbf{f}d\mu$ 的映射通过过渡到商而得到，其中 $\mathbf{f}\in \mathcal{L}_{\mathrm{F}_s'}^\infty$。（利用 TVS，IV，§2 习题 19，化归到 Dunford-Pettis 定理。）

## 解答

设 $u:L^1(\mu)\to F'$ 连续，$Y=\overline{u(L^1)}$ 由 $L^1$ 可分而可分。取 $Y$ 的可数范数稠密集，对每个成员选单位球中一列几乎赋范的 $F$ 中向量。它们所生成的闭子空间 $F_0\subset F$ 可分，并使限制映射 $r:Y\to F_0'$ 等距（先对稠密集验证，再延拓）。算子 $r u$ 的目标是可分 Banach 空间的对偶，故由 Dunford–Pettis 表示定理，存在 $f_0\in\mathcal L^\infty_{(F_0)'_s}$，使 $ru(g)=\int g f_0\,d\mu$。所有积分属于 $r(Y)$。对这一像使用 $r^{-1}$，便恢复 $u$；等价地，是先把目标与限制到可分预对偶后的空间识别，再取所得积分的对应类。

---
