## 题面

设 A 是域 K 上有限秩的代数，具有单位元。

a) 证明：若 A 的根不等于零，则 A 上的双线性型 $(x, y) \to \mathrm{Tr}_{\mathbf{A}/\mathbf{K}}(xy)$ 是退化的。

b) 假设 K 的特征为 0。证明：若 A 是矩阵代数 $\mathbf{M}_{n}(\mathrm{K})$，S 是 A 在 K 上的典范基，则有 $\mathrm{D}_{\mathrm{A}/\mathrm{K}}(\mathrm{S}) \neq 0$。

c) 由 a) 与 b) 推出：要使特征 0 的域 K 上有限秩的代数 A 绝对半单，必须且只需双线性型 $(x,y)\to\mathrm{Tr}_{\mathbf{A}/\mathbf{K}}(xy)$ 非退化（或者等价地，对 A 在 K 上的每个基 S 有 $\mathrm{D}_{\mathbf{A}/\mathbf{K}}(\mathrm{S})\neq0$）。

## 解答

**a)** 记 $J$ 为 $A$ 的 Jacobson 根。有限维代数的 $J$ 幂零。若 $0\ne x\in J$，任意 $xy\in J$ 的左乘算子皆幂零，从而其迹 $\operatorname{Tr}_{A/K}(xy)=0$。故 $x$ 在型的左根空间。

**b)** 对 $A=M_n(K)$，左乘 $Z$ 分别在每个列空间上作用为 $Z$，因此 $\operatorname{Tr}_{A/K}(Z)=n\operatorname{tr}(Z)$。所以矩阵单位上的 Gram 矩阵由
$$
\operatorname{Tr}_{A/K}(E_{ij}E_{kl})=n\,\delta_{jk}\delta_{il}
$$
给出，是 $n$ 倍的置换矩阵。特征零时其行列式非零。

**c)** 迹型与扩标交换，因为左乘矩阵可用同一基扩系数。若源型非退化，每个扩标型仍非退化，故由 a) 每个扩标代数的根为零，即 $A$ 绝对半单。反过来，在代数闭包上，绝对半单代数为矩阵代数的有限直积；不同因子之间的迹型配对为零，各因子非退化（b)），所以整体非退化，下降至 $K$ 仍非退化。Gram 矩阵可逆恰等价于型非退化，故得到相应的判别式表述。

---
