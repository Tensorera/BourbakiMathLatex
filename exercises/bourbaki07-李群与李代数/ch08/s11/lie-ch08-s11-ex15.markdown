## 题面

**第 15 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 g 是半单的。

**a)** 令 $x$ 为 $\mathfrak{g}$ 的幂零元素。证明 $x$ 含于 $\operatorname{Im}(\operatorname{ad} x)^2$（使用命题2）。由此推出 $(\operatorname{ad} x)^2 = 0$ 蕴含 $x = 0$。

**b)** 令 $(x,h,y)$ 为一个 $\mathfrak{sl}_2$ 三元组（在 $\mathfrak{g}$ 中），并令 $\mathfrak{s} = kx\oplus kh\oplus ky$。证明下列条件等价：

**(i)** $\operatorname{Im}(\operatorname{ad} x)^{2}=k.x;$

**(ii)** $\mathfrak{s}$-模 $\mathfrak{g} / \mathfrak{s}$ 是维数为 1 或 2 的单模之和；

**(iii)** $\mathrm{ad}_{\mathfrak{g}}h$ 的异于 0、1 和 -1 的特征值只有 2 和 -2，且它们的重数都等于 1。

**c)** 假设 g 是可分裂单李代数。令 h 为 g 的分裂嘉当子代数，B 为 $\mathrm{R}(\mathfrak{g},\mathfrak{h})$ 的基，$\gamma$ 为 $\mathrm{R}(\mathfrak{g},\mathfrak{h})$ 相对于 B 的最高根。令 $(x,h,y)$ 为一个 $sl_{2}$ 三元组，满足 $h\in h_{Q}$ 且 $\alpha(h)\geq0$ 对所有 $\alpha\in B$（参见命题5）。证明 b) 中的条件 (i)、(ii)、(iii) 成立当且仅当 $h=H_{\gamma}$，此时 $x\in g^{\gamma}$ 且 $y\in g^{-\gamma}$。

**d)** 保留 c) 的假设，并置 $\mathrm{G} = \mathrm{Aut}_{0}(\mathfrak{g})$。证明满足 (i)、(ii) 和 (iii) 的 $sl_{2}$ 三元组是 G-共轭的（使用习题10）。证明：若 $x$ 是 $\mathfrak{g}$ 的满足 (i) 的非零幂零元素，则 $G.x$ 在 Zariski 拓扑中的闭包等于 $\{0\} \cup G.x$。

## 解答

**(a)** 若 $x\ne0$，由 Jacobson–Morozov 定理有三元组 $(x,h,y)$，按本节约定 $[x,y]=-h,\ [h,x]=2x$，故 $(\operatorname{ad}x)^2 y=2x$。这证明 $x$ 在像中，也立即给出末一结论。

**(b)** 按完全可约性将 $\mathfrak g$ 分为伴随的三维简单分量 $\mathfrak s$ 与一个模补。三维分量上 $(\operatorname{ad}x)^2$ 的像为 $kx$。对其余任一最高权为 $m$ 的简单模，此平方为零恰在 $m\le1$，因为升算子的一条 Jordan 链长度为 $m+1$。故（i）、（ii）等价。若其余分量最高权均至多一，显然仅三维分量给出 $\pm2$，各一次；反过来若存在 $m\ge2$ 的其余分量，则 $m>2$ 会带来额外本征值，$m=2$ 会增加 $\pm2$ 的重数，故（iii）也等价。

**(c)** 假设（iii）成立。$h$ 位于正室闭包，而最高根 $\gamma$ 的简单根系数逐项不小于任何正根的对应系数，故 $\gamma(h)$ 是所有正根值的最大值。由于 $\operatorname{ad}h$ 有值 $2$ 的一维权空间，$\gamma(h)=2$ 且 $\gamma$ 是唯一取此值的根。于是 $x\in\mathfrak g^\gamma,\ y\in\mathfrak g^{-\gamma}$，故 $-h=[x,y]$ 为 $H_\gamma$ 的倍数，以 $\gamma(h)=2$ 得 $h=H_\gamma$。反过来，最高根是长根，对所有 $\beta\ne\pm\gamma$，由 Cauchy–Schwarz 及根长不超过 $\gamma$，整数 $\beta(H_\gamma)=2(\beta,\gamma)/(\gamma,\gamma)$ 的绝对值严格小于 $2$。所以只有 $\pm\gamma$ 给值 $\pm2$，各重数一，得到（iii）。

**(d)** 用第 10 题把三元组的中间分量放入一个分裂 Cartan，再用 $\operatorname{Aut}_0(\mathfrak g)$ 的分裂 Cartan 及根基共轭，把 Cartan 和正室选定。由（c），所有中间分量就是同一个 $H_\gamma$，且 $x$ 是最高根线上的非零向量。根 $\gamma$ 在根格中本原，因为它 Weyl 共轭于某个简单根。故根格的乘法特征可以在 $\gamma$ 上取任意指定的非零值，而相应对角自同构属于 $\operatorname{Aut}_0(\mathfrak g)$。以此可把两个 $x$ 对齐；中间分量固定时，第三分量由本节引理 1 唯一。得到三元组共轭。

现在 $Gx$ 中的元素均满足幂零性和 $\operatorname{rank}((\operatorname{ad}u)^2)\le1$，这是由矩阵幂和子式给出的闭条件。闭包中的任何非零 $u$ 由（a）满足 $u\in\operatorname{Im}(\operatorname{ad}u)^2$，因此其平方像正是 $ku$，所以由刚证的共轭性（先补成三元组）仍在 $Gx$ 中。另一方面，对角自同构可把 $x$ 乘以任意非零标量，故外加原点在闭包内。这给出所求闭包。

---
