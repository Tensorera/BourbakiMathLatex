## 题面

**第 42 题**

设 $G$ 是有限维连通实李群。假设

G 具有一个单射连续线性表示 $\rho: \mathrm{G} \to \mathbf{GL}(n, \mathbf{C})$。则 G 具有一个线性表示 $\sigma: \mathrm{G} \to \mathbf{GL}(n', \mathbf{C})$，它把 G 同态到 $\mathbf{GL}(n', \mathbf{C})$ 的一个闭子群上。（根据练习 41，$\rho((\mathrm{G}, \mathrm{G}))$ 在 $\mathbf{GL}(n, \mathbf{C})$ 中闭，因而 (G, G) 在 G 中闭。令 $\rho: \mathrm{G} \to (\mathrm{G}, \mathrm{G})$ 为典范态射，$\tau$ 为一个像闭的单射线性表示，其像 $\mathrm{G}/(\mathrm{G}, \mathrm{G})$ 连通且交换。取 $\sigma = \rho \oplus (\tau \circ p)$。）

## 解答

置 $D=(G,G)$，由练习 41，$\rho(D)$ 闭，忠实性给 $D=\rho^{-1}(\rho(D))$，故 $D$ 闭。取商态射 $p:G\to G/D$。连通交换群 $G/D\simeq\mathbb R^a\times\mathbb T^b$ 有忠实且像闭的线性表示 $\tau$，例如把实坐标以正实指数、圆坐标以复单位数作为对角元。取 $\sigma=\rho\oplus(\tau\circ p)$，其忠实性来自 $\rho$。

若 $\sigma(g_n)$ 在可逆矩阵群中收敛，两个对角块分别收敛至可逆矩阵 $A,B$。因 $\tau$ 是闭嵌入，$p(g_n)$ 收敛于某个 $y$，且 $B=\tau(y)$。在 $y$ 附近取 $p$ 的局部截面 $s$，写 $g_n=s(p(g_n))d_n$，$d_n\in D$。则 $\rho(d_n)\to\rho(s(y))^{-1}A$，由 $\rho(D)$ 闭，此极限等于某个 $\rho(d)$。故原极限是 $\sigma(s(y)d)$，证明像闭。$\sigma$ 是对该闭像的双射李群态射，因此是李群同构。

---
