## 题面

设 T 与 X 为两个局部紧空间，P 为 T 到 X 中的逆紧连续映射所成之集，赋以紧收敛拓扑。设 H 为 P 的一个子集，使对 X 的每个紧子集 K，诸集 $\overline{\pi}^{-1}(K)$（其中 $\pi$ 跑遍 H）的并在 T 中相对紧。

**a)** 证明：映射 $(\pi, \lambda) \mapsto \pi(\lambda)$（从 $\mathrm{H} \times \mathcal{M}(\mathrm{T})$ 到 $\mathcal{M}(\mathrm{X})$ 中）当空间 $\mathcal{M}(\mathrm{T})$ 与 $\mathcal{M}(\mathrm{X})$ 都赋以拟强拓扑时未必连续（Ch. III, §1, 习题 8）。

**b)** 若 B 为 $\mathcal{M}(\mathrm{T})$ 的一个有界子集，证明 $\mathrm{H} \times \mathrm{B}$ 上的限制（即映射 $(\pi, \lambda) \mapsto \pi(\lambda)$ 的限制）当空间 $\mathcal{M}(\mathrm{T}), \mathcal{M}(\mathrm{X})$ 中每一个都赋以淡拓扑时是连续的（利用 Ch. III, §1 的命题 15）。

**c)** 证明：映射 $(\pi, \lambda) \mapsto \pi(\lambda)$（从 $\mathrm{H} \times \mathcal{M}_{+}(\mathrm{T})$ 到 $\mathcal{M}_{+}(\mathrm{X})$ 中）当 $\mathcal{M}(\mathrm{T})$ 与 $\mathcal{M}(\mathrm{X})$ 赋以淡拓扑时连续（参见 Ch. III, §1, 习题 10）。 d) 给出一个例子，其中 $\mathrm{T} = \mathrm{X}$ 为紧的，且映射 $(\pi, \lambda) \mapsto \pi(\lambda)$（从 $\mathcal{P} \times \mathcal{M}(\mathrm{T})$ 到 $\mathcal{M}(\mathrm{X}) = \mathcal{M}(\mathrm{T})$ 中）当 $\mathcal{M}(\mathrm{T})$ 赋以淡拓扑时不连续（取 $\mathrm{T}$ 为环面 $\mathbf{T}$，并利用 Ch. III, §4 的习题 2 b)）。

## 解答

**(a)** 取 \(T=X=\mathbf R/\mathbf Z\)，\(H\) 为全体平移，\(\lambda=\varepsilon_0\)。若 \(\pi_a(x)=x+a\)，则 \(\pi_a\) 在 \(a\to0\) 时一致趋于恒等，但 \(\pi_a(\lambda)=\varepsilon_a\)。任意非零 \(a\) 有 \(\|\varepsilon_a-\varepsilon_0\|=2\)。紧空间上拟强拓扑就是变差范数拓扑，故不连续。因 \(T\) 紧，共同原像的条件自动成立。

**(b)** 固定测试函数 \(f\in\mathcal K(X)\)，支撑为 \(K\)，并取紧 \(L\subset T\) 包含题设的所有 \(\pi^{-1}(K)\)。函数 \(f\circ\pi\) 全部支撑于 \(L\)。当 \(\pi\to\pi_0\) 紧收敛时，\(f\circ\pi\to f\circ\pi_0\) 一致于 \(L\)：连续紧支撑函数对任一相容一致结构一致连续，或在固定的紧像附近按紧性取有限个值邻域。测度有界性给出 \(\sup_{\lambda\in B}|\lambda|(L)<\infty\)。于是
\[
 \lambda(f\circ\pi)-\lambda_0(f\circ\pi_0)
 =\lambda(f\circ\pi-f\circ\pi_0)+(\lambda-\lambda_0)(f\circ\pi_0).
\]
第一项一致趋零，第二项按淡收敛趋零，故联合连续。

**(c)** 若 \(\lambda\ge0\)，取 \(\varphi\in\mathcal K_+(T)\) 使 \(\varphi\ge1\) 于 \(L\)。因 \(\lambda(L)\le\lambda(\varphi)\)，在 \(\lambda_0\) 的一个淡邻域内有统一界。因此 (b) 的同一估计适用，得到正测度空间上的联合淡连续性。

**(d)** 仍取圆群，取实连续函数 \(f(x)=\sum_{n\ge1}2^{-n}\cos(2\pi nx)\)。任意不同的有限多个平移 \(f(x+a_j)\) 线性无关：若线性组合为零，取频率 \(n=1,\ldots,m\) 的复 Fourier 系数，所得矩阵为对不同的非零 \(e^{2\pi i a_j}\) 的 Vandermonde 矩阵乘一个可逆对角矩阵，故所有系数为零。因而在任意小的平移参数邻域中，平移函数族不包含在任何固定有限维空间中。

给定零测度的一个基本淡邻域，其约束函数张成某有限维子空间 \(E\)。在恒等映射的任意邻域中取 \(\pi_a\)，使 \(f\circ\pi_a\notin E\)。由 Hahn–Banach 定理与 Riesz 表示，存在实测度 \(\lambda\) 在 \(E\) 上为零而 \(\lambda(f\circ\pi_a)=1\)。它满足给定淡约束，却使像测度对固定的 \(f\) 的评价为 \(1\)。故在 \((\mathrm{id},0)\) 不联合淡连续。

---
