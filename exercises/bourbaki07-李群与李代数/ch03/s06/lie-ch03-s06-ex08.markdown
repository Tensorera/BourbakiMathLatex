## 题面

**第 8 题** ¶

设 H 是维数 $\aleph_{0}$ 的复 Hilbert 空间, G 是视为实李群的 H 的酉群. 群 G 是单连通的. $\dagger$ (a) 令 Z 为 G 的中心, 它同构于 T. 令 a 为无理数. 令 $\hat{\mathbf{a}}$ 为 $\mathrm{L}(\mathrm{G})\times \mathrm{L}(\mathrm{G})$ 中由 $(x,ax)$ ($x\in \mathrm{L}(Z)$) 组成的李子代数. 令 S 为相应的 $\mathrm{G}\times \mathrm{G}$ 的积分子群. 则 $\hat{\mathbf{a}}$ 是 $\mathrm{L}(\mathrm{G})\times \mathrm{L}(\mathrm{G})$ 的理想; 然而 S 不是闭的, 且在 $\mathbf{Z}\times \mathbf{Z}$ 中稠密.

**(b)** 令 $\mathfrak{g} = (\mathrm{L}(\mathrm{G})\times \mathrm{L}(\mathrm{G})) / \tilde{\mathfrak{s}}$. 不存在李代数为 $\mathfrak{g}$ 的李群. (若 $\mathrm{H}$ 是这样的群. 由于 $\mathrm{G}$ 是单连通的, 存在态射 $\phi : \mathrm{G}\times \mathrm{G}\to \mathrm{H}$, 使 $\mathrm{L}(\phi)$ 是从 $\mathrm{L}(\mathrm{G})\times \mathrm{L}(\mathrm{G})$ 到 $\mathfrak{g}$ 的典范映射. 令 $\mathrm{N} = \operatorname{Ker}\phi$. 则 $\mathrm{L}(\mathrm{N})\supset \tilde{\mathfrak{s}}$, 因而 $\mathrm{N}\supset \mathrm{S}$, 再由 (a) 得 $\mathrm{N}\supset \mathrm{Z}\times \mathrm{Z}$. 于是 $\mathrm{L}(\mathrm{N})\supset \mathrm{L}(\mathrm{Z})\times \mathrm{L}(\mathrm{Z})$, 矛盾.)

## 解答

**(a)** 酉群的中心是标量酉算子：若与所有酉变换交换，则与每条复直线的正交反射交换，故保持每条直线，进而是标量。于是 $L(Z)=i\mathbb RI$ 位于 Lie 代数中心，题给直线 $\mathfrak s$ 是中央理想。其积分子群为
$$
S=\{(e^{it}I,e^{iat}I):t\in\mathbb R\}.
$$
由 $a$ 无理，取 $t=2\pi n$ 得其在第二因子的纯竖直圆中稠密，且第一坐标投影满射，故在 $Z\times Z$ 整体稠密。它不等于该环面，因为竖直交集只有可数多个点，故不闭。

**(b)** 若存在李群 $H$ 的 Lie 代数为商 $\mathfrak g$，由题给的单连通性，连续商李同态积分为 $\phi:G\times G\to H$。它沿 $\mathfrak s$ 的指数曲线恒为单位，故核包含 $S$。核闭，由 (a) 含整个 $Z\times Z$。对包含的圆群微分，推出 $L(\phi)$ 消灭 $L(Z)\times L(Z)$，但典范商映射的核恰为这二维空间中的一维直线 $\mathfrak s$。矛盾。

---
