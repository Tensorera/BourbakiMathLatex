## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为交换幺 Banach 代数，$x$ 为 A 的一个元素。假设由 $x$ 生成的 A 的闭全子代数等于 A，于是映射 $\chi \mapsto \chi(x)$ 使 $\mathsf{X}(\mathsf{A})$ 与 $\mathrm{Sp}_{\mathsf{A}}(x)$ 得以等同。设 $\mathcal{H}$ 为函数 $\mathcal{G}y$（在 $\mathrm{Sp}_{\mathsf{A}}(x)$ 上，其中 $y$ 取遍 A）所成的集合。则 $\check{\mathrm{S}}_{\mathcal{H}}(\mathrm{Sp}_{\mathsf{A}}(x))$（INT，IV，§7，第 4 节）是 $\mathrm{Sp}_{\mathsf{A}}(x)$ 相对于 C 的边界。（为证明 $\check{\mathrm{S}}_{\mathcal{H}}(\mathrm{Sp}_{\mathsf{A}}(x))$ 含于这个边界，利用最大模原理。反之，设 $z_0$ 为这个边界上的一点；为证明 $z_0 \in \check{\mathrm{S}}_{\mathcal{H}}(\mathrm{Sp}_{\mathsf{A}}(x))$，考虑 $(x - z_1)^{-1}$，其中 $z_1$ 充分接近于 $z_0$（在 $\mathbf{C} = \mathrm{Sp}_{\mathsf{A}}(x)$ 中）。）

## 解答

令 $K=\operatorname{Sp}_A(x)$。有理函数（极点在 $K$ 外）的函数演算值的闭包是全子代数：若某极限 $y$ 可逆，近似它的有理函数值最终也可逆，其逆仍是这样的有理函数值且趋于 $y^{-1}$。由生成条件此闭包为 $A$，故 $\mathcal G y$ 是在 $K$ 上一致极限的有理函数，且在 $K^\circ$ 全纯。最大模原理给每个此类函数的最大值可以在 $\partial K$ 上取得，所以 Shilov 边界包含于 $\partial K$。

若 $z_0\in\partial K$，给其任一邻域 $U$，取 $z_1\notin K$ 足够接近 $z_0$，使 $|z_0-z_1|<\inf_{z\in K\setminus U}|z-z_1|$（空集时自动）。函数 $(z-z_1)^{-1}$ 在 $\mathcal H$ 中，且其模的极大点均落于 $U$，所以任一闭边界均与 $U$ 相交，因而含 $z_0$。得等式。

---
