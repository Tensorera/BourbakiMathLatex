## 题面

设 F 是一个特征为 p > 0 的代数闭体，G 是一个有限群。

a) 设 $x \in G$。证明存在唯一的分解 $x = x_{u}x_{s}$，其中 $x_{u}$ 的阶是 p 的幂，$x_{s}$ 的阶与 p 互素，且 $x_{u}$ 与 $x_{s}$ 交换。元素 $x_{u}$ 与 $x_{s}$ 都是 x 的幂。

b) 设 $\pi$ 是 $G$ 在 $F$ 上的一个有限次数线性表示。证明我们有 $\chi_{\pi}(x) = \chi_{\pi}(x_s)$（对每个 $x \in G$）。

c) 若 G 的元素 x 的阶与 p 互素，则称它是 p-正则的；用 $G^{reg}$ 表示 G 的 p-正则元素所成的集合，用 $\mathcal{Z}_{\mathrm{F}}(\mathrm{G}^{\mathrm{reg}})$ 表示从 $G^{reg}$ 到 F 的中心函数所成的空间。由同态 $\mathrm{R}_{\mathrm{F}}(\mathrm{G}) \to \mathcal{Z}_{\mathrm{F}}(\mathrm{G}^{\mathrm{reg}})$（把表示 $\pi$ 的类映为 $\chi_{\pi}$ 在 $G^{reg}$ 上的限制的同态），我们导出一个环同态 $\psi : F \otimes_{\mathbf{Z}} R_{\mathrm{F}}(G) \to \mathcal{Z}_{\mathrm{F}}(\mathrm{G}^{\mathrm{reg}})$。证明 $\psi$ 是单射（利用 b) 以及 VIII, 第 384 页的推论）。

d) 设 x 是 G 的一个 p-正则元素，$Z(x)$ 是它的交换子，P 是 $Z(x)$ 的一个西罗 p-子群，$H_{x}$ 是由 P 与 x 生成的 G 的子群。证明 $H_{x}$ 是 P 与由 x 生成的 G 的子群的直积，并且它的共轭类由 x 的共轭类完全确定。

e) 构造次数为 1 的表示 $\sigma_{1},\ldots,\sigma_{m}$（$H_{x}$ 的表示）与 F 的元素 $a_{1},\ldots,a_{m}$，使得函数 $\sum a_{i}\chi_{\sigma_{i}}$ 在 x 处取值 1，在 x 的其他幂处取值 0（先构造由 x 生成的子群的表示）。令 $\rho_{i}=\operatorname{Ind}_{H_{x}}^{G}\pi_{i}$（对 $i=1,\ldots,m$），并令 $f=\sum_{i}a_{i}\chi_{\rho_{i}}$。证明 $f(x)$ 等于 $(\mathrm{Z}(x):\mathrm{H}_{x})1_{\mathrm{F}}$——它在 F 中非零，并且 $f(y)$ 对 G 的每个不与 x 共轭的 p-正则元素 y 都为零。

$f$ ) 由 $e$ 推出，同态 $\psi : \mathrm{F} \otimes_{\mathbf{Z}} \mathrm{R}_{\mathrm{F}}(\mathrm{G}) \to \mathcal{Z}_{\mathrm{F}}(\mathrm{G}^{\mathrm{reg}})$ 是双射。特别地，单 F[G]-模的同构类的个数等于 G 的 $p$-正则元素的共轭类的个数。

## 解答

a) 若 $|x|=p^a m$（$p\nmid m$），在 $\mathbf Z/|x|$ 中以中国剩余定理把 $1$ 分解成一个 $0\bmod m$ 的元和一个 $0\bmod p^a$ 的元，相应幂即 $x_u,x_s$。若有另一交换分解，则分别取合适的 CRT 幂就能单独恢复两项，故唯一。

b) $\pi(x_u)$ 是幺幂矩阵，因为 $(T^{p^a}-1)=(T-1)^{p^a}$；$\pi(x_s)$ 可对角化。二者交换，所以在后者每个特征空间上，前者的所有特征值都是 $1$。乘积与 $\pi(x_s)$ 有相同的带重数特征值，故迹相同。

c) 简单模的迹线性型在整个 $F[G]$ 上线性无关：模掉 Jacobson 根得到分裂矩阵代数的有限积，可在各块用一个迹为 $1$ 的矩阵单位测试。由于群元是基，且 b) 将所有迹还原到 $p$-正则元素，限制后仍线性无关。$R_F(G)$ 以简单模类为整数基，故 $\psi$ 单射，张量性使它保乘法。

d) $P$ 与 $\langle x\rangle$ 交换，阶互素，故生成直积。换 $P$ 时由中心化子内的 Sylow 共轭得共轭；换 $x$ 的代表则同时共轭整个构造。

e) 写 $\ell=|x|$，取本原 $\ell$ 次单位根 $\zeta$。令 $\sigma_j(x)=\zeta^j$，在 $P$ 上平凡，并取 $a_j=\zeta^{-j}/\ell$（$0\le j<\ell$）。循环 Fourier 和使线性组合在 $\langle x\rangle$ 上恰为 $x$ 的指示函数。诱导后按固定陪集求迹；这个公式无需在 $F$ 中除以 $|H_x|$。若 $y$ 为 $p$-正则，落在 $H_x$ 的任何共轭都在 $\langle x\rangle$ 内，所以仅有共轭到 $x$ 时贡献。对于 $y=x$，贡献陪集恰为 $C_G(x)/H_x$，数目与 $p$ 互素，因为 $P$ 已是中心化子的 Sylow 子群。

f) e) 的函数经缩放给每个正则类的指示函数，故 $\psi$ 满射。和 c) 合起来即为同构，并给两边维数相等。

---
