## 题面

**第 10 题**

设 $\mathfrak{g}$ 是域上的有限维李代数，U 是其包络代数，$\mathbf{U}_n$ 是 U 中滤过 $\leqslant n$ 的元素所成的集合。

**(a)** 设 $x \in \mathrm{U}_n, y \in \mathrm{U}_n$ 是两个非零元素。证明存在 $u \in \mathrm{U}, v \in \mathrm{U}$ 使得 $ux = vy$。（比较 $\dim(\mathrm{U}_p x) = \dim \mathrm{U}_p$，$\dim(\mathrm{U}_p y) = \dim \mathrm{U}_p$ 和 $\dim \mathrm{U}_{p+n}$。推出 $\mathrm{U}_p x \cap \mathrm{U}_p y \neq \{0\}$ 对于 $p$ 足够大时成立。）

**(b)** 证明 U 存在一个左商域（《代数学》，第 I 章第 9 节练习 8），同时也是右商域。

## 解答

**(a)** 记 $d=\dim\mathfrak g$。由第 2 题，$U$ 无零因子，故 $\dim U_p x=\dim U_p y=\dim U_p$。两者都在 $U_{p+n}$ 内。由 PBW，$\dim U_p=\binom{p+d}{d}$，所以当 $p$ 充分大时 $2\dim U_p>\dim U_{p+n}$，两子空间有非零交。取其一非零元素即可得 $ux=vy\ne0$。

**(b)** （a）正给出非零元集合的左 Ore 条件，且由于无零因子，另一个消去条件自动成立。在右乘情形同样比较 $xU_p,yU_p$（或取主反自同构）得到右 Ore 条件。因此左 Ore 商是除环，每个非零元素在其中也可写为右分式：若它为 $s^{-1}a$ 且 $a\ne0$，取 $a t=s b\ne0$ 即有 $s^{-1}a=b t^{-1}$。故该同一除环也是右商域。

---
