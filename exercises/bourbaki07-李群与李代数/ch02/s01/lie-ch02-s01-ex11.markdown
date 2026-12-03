## 题面

**第 11 题** ¶

设 E 为双代数，I 为有限集。给定一组基 $(e_{\alpha})$

它由 $\alpha$ 中的元素 $\mathbf{N}^{\mathrm{I}}$ 编号，并满足：

**(i)** $e_{0} = 1$；

**(ii)** 对所有 $c(e_{\gamma}) = \sum_{\alpha + \beta = \gamma} e_{\alpha} \otimes e_{\beta}$，有 $\gamma \in \mathbf{N}^{\mathrm{I}}$。

条件 (ii) 蕴含，作为余代数，E 同构于 $\mathrm{TS}(\mathrm{K}^{\mathrm{I}})$ 的对称张量余代数 $\mathrm{K}^{\mathrm{I}}$（参见《代数》，第 IV 章，§ 5，第 7 号）。

**(a)** 令 $\mathrm{E}' = \mathrm{Hom}(\mathrm{E},\mathrm{K})$ 为 $\mathbf{E}$ 的对偶代数，令 $\Lambda = \mathrm{K}[[(\mathrm{X}_i)_{\mathrm{i}\in I}]]$ 为关于由 I 编号的不定元 $\mathbf{X}_i$ 的形式幂级数代数。对所有 $u\in \mathrm{E}'$，令 $\phi_u$ 为形式幂级数

$$
\sum_ {\alpha} u (e _ {\alpha}) x ^ {\alpha},
$$

其中 $x^{\alpha} = \prod_{i\in I}\mathrm{X}_{i}^{\alpha (i)}$

证明 $u \mapsto \phi_u$ 是从 $E'$ 到 $\Lambda$ 的同构，并且这个同构将 $E'$ 上的逐点收敛拓扑映到 $\Lambda$ 上的乘积拓扑。

**(b)** 令 $c_{\alpha \beta \gamma}$ 为代数 $E$ 关于基 $(e_{\alpha})$ 的结构常数。则

$$
e _ {\alpha} e _ {\beta} = \sum_ {\gamma} c _ {\alpha \beta \gamma} e _ {\gamma}.
$$

用 x 代替 $(\mathbf{X}_{i})_{i\in\mathbb{I}}$，用 y 代替 $(\mathbf{Y}_{i})_{i\in\mathbb{I}}$，其中 $Y_{i}$ 是新的不定元。证明，存在关于变量 x、y 的形式幂级数族 $f(\boldsymbol{x},\boldsymbol{y})=(f_{i}(\boldsymbol{x},\boldsymbol{y}))_{i\in\mathbb{I}}$，使得

$$
\boldsymbol {f} (\boldsymbol {x}, \boldsymbol {y}) ^ {\gamma} = \sum_ {\alpha , \beta} c _ {\alpha \beta \gamma} \boldsymbol {x} ^ {\alpha} \boldsymbol {y} ^ {\beta} \quad \text { for   all } \gamma \in \mathbf {N} ^ {\mathrm{I}},
$$

其中如上记 $x^{\alpha} = \prod_{i} X_{i}^{\alpha(i)}$，对于 $y^{\beta}$ 和 $f(x, y)^{\gamma}$ 也作类似记号。

证明 $f(x, y)$ 是 $K$ 上维数为 $n = \text{Card}(I)$ 的形式群律，其意义见第 I 章 § 1 习题 24†；定义这个形式群律到李代数 $P(E)$ 的李代数同构，其中 $e_{\alpha}$（满足 $|\alpha| = 1$）构成一组基。

**(c)** 反之，证明 K 上关于 x、y 的每个形式群律都可由上述步骤得到，并且所得结果在同构意义下唯一。

**(d)** 当 K 是 Q-代数时，将上述结果应用于在 K 上具有有限基的李代数 g 的包络双代数。推出存在以 g 为李代数的形式群律（且在同构意义下唯一）。

**(e)** 明确给出与单参数形式群律 $f(x, y) = x + y$（分别为 $f(x, y) = x + y + xy$）相对应的双代数。

## 解答

---
