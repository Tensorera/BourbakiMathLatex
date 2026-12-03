## 题面

设 $n \in \mathbf{N}$ ，U 是 $R^{n}$ 的开子集。广义函数 $f \in \mathcal{D}'(U)$ 称为正的，如果 $\langle f, \varphi \rangle \geqslant 0$ 对每个 $\varphi \in \mathcal{D}(U)$ （它满足 $\varphi \geqslant 0$ ）成立。证明 f 是正的当且仅当 f 是与 U 上一个正测度相伴的广义函数。

## 解答

正测度的分布显然作用于非负测试函数时非负。反过来设 $f$ 为正。对任一紧集 $K\subset U$，取 $\chi\in\mathcal D(U)$ 非负且在 $K$ 的邻域为 $1$。对支撑于 $K$ 的实值测试函数 $\phi$，
$$
-\|\phi\|_\infty\chi\le\phi\le\|\phi\|_\infty\chi.
$$
正性说明 $f$ 在实测试函数上取实值，并给出 $|\langle f,\phi\rangle|\le\|\phi\|_\infty\langle f,\chi\rangle$。对复值 $\phi$，取单位复因子把 $\langle f,\phi\rangle$ 旋转成非负实数，再用实部，可得同一估计。

任一紧支撑连续函数都可用支撑落在稍大固定紧集内的测试函数在一致范数下逼近，非负者可用非负核实现非负逼近。上述估计给出一个唯一的正延拓到 $C_c(U)$。由 Riesz 表示定理，它由 $U$ 上唯一的正 Radon 测度给出，限制回测试函数即为 $f$。

---
