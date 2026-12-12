## 题面

在 Hausdorff 局部凸空间 E 中，设 $(\mathbf{K}_{\alpha})_{\alpha\in\mathbf{I}}$ 是由非空紧凸集组成的一个递减定向族。对所有 $\alpha\in I$ ，把 $K_{\alpha}$ 的极点所成之集记作 $A_{\alpha}$ ，并把 $F_{\alpha}$ 记作诸 $A_{\beta}$ （$\beta\geqslant\alpha$ ）之并的闭包，于是 $(\mathrm{F}_{\alpha})$ 是紧集的一个递减定向族。设 A 是诸 $F_{\alpha}$ 的（非空）交，K 是诸 $K_{\alpha}$ 的（非空）交。证明：K 是 A 的闭凸包。（如果 f 是 E 上的一个连续线性型，而 $x_{\alpha}$ 是 $F_{\alpha}$ 中使 f 在 $F_{\alpha}$ 上达到其最大值的一点，证明：$f(y)\leqslant f(x_{\alpha})$ 对所有 $y\in K$ 成立；然后沿 I 的截线滤子取族 $(x_{\alpha})$ 的一个聚点。）

## 解答

对每个 $\alpha$，由单调性有 $F_\alpha\subset K_\alpha$，而 Krein–Milman 定理保证 $A_\alpha\ne\varnothing$，故 $F_\alpha$ 为非空紧集。递减定向性给出 $A=\bigcap_\alpha F_\alpha$ 非空，且 $A\subset K$，因而 $\overline{\operatorname{conv}}A\subset K$。

对任一连续实线性型 $f$，取 $x_\alpha\in F_\alpha$ 使其达到 $F_\alpha$ 上的最大值。由于 $K_\alpha$ 是其极点的闭凸包，而 $A_\alpha\subset F_\alpha$，对每个 $y\in K$ 有 $f(y)\le f(x_\alpha)$。任意固定 $\alpha_0$ 之后，所有 $x_\alpha$ 都在紧集 $F_{\alpha_0}$ 内，故此网有聚点 $x$。对每个 $\beta$，网最终处于 $F_\beta$ 中，故聚点属于 $F_\beta$。这样 $x\in A$，而连续性给出 $f(y)\le f(x)$. 若有 $y\in K\setminus\overline{\operatorname{conv}}A$，严格分离该点与此闭凸包会与该不等式矛盾。结论成立。

---
