## 题面

设 $\mathbf{T}$ 与 $\mathbf{X}$ 为两个局部紧空间，$\mu$ 为 $\mathbf{T}$ 上的正测度，$\pi$ 为一个连续且 $\mu$ -逆紧的映射，把 $\mathbf{T}$ 映入 $\mathbf{X}$ 中，并令 $\nu = \pi(\mu)$。

**a)** 证明：对每个数值函数 $g \geqslant 0$（在 $X$ 上定义且下半连续），$g \circ \pi$ 在 $T$ 上下半连续，且 $\nu^{*}(g) = \mu^{*}(g \circ \pi)$。

**b)** 证明：若 $\mathbf{f}$ 是取值于一个 Banach 空间的 $\nu$ -可积函数，则 $\mathbf{f} \circ \pi$ 是 $\mu$ -可积的，且 $\int \mathbf{f} d\nu = \int (\mathbf{f} \circ \pi) d\mu$。在没有附加条件时逆命题是否成立（参见 §4, 习题 2b)）？

## 解答

**(a)** 连续 \(\pi\) 保持下半连续函数的合成。对非负下半连续 \(g\)，两边的普通上积分都等于本质上积分，故本节命题 2 给出
\[
 \nu^*(g)=\nu^\bullet(g)=\mu^\bullet(g\circ\pi)=\mu^*(g\circ\pi).
\]

**(b)** 本节定理 1 已给出 \(\mathbf f\circ\pi\) 的本质可积性及积分等式。还要验证普通可积性。对任意非负下半连续 \(h\ge|\mathbf f|\)，有 \(|\mathbf f\circ\pi|\le h\circ\pi\)。由 (a) 并对 \(h\) 取下确界，得
\[
 \mu^*(|\mathbf f\circ\pi|)\le\nu^*(|\mathbf f|)<\infty.
\]
再结合可测性，即得普通可积。

逆向一般不成立。取 §4 第 2(b) 题：\(X\) 为第 IV 章 §1 第 5 题的拓扑空间，\(T\) 为同一底集取离散拓扑，\(\mu\) 为离散空间上以同样质量赋给各格点的测度，\(\pi\) 为恒等底集映射。它连续且 \(\mu\)-适当，像测度为 \(\nu\)。若 \(D=\{0\}\times\mathbf R\) 且 \(f=1_D\)，则 \(f\circ\pi\) 在离散空间上零测，故可积，但 \(\nu^*(D)=+\infty\)，故 \(f\) 不可积。

---
