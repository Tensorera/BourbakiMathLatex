## 题面

**第 5 题**

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

令 $\Gamma = \Gamma(X)$ 是 $X$ 上的 Magnus 群，令 $(\Gamma_n)$ 是其自然滤过（第 2 号）。证明与此滤过相应的分次李代数 $\mathrm{gr}(\Gamma)$ 同构于李子代数 $\bigoplus_{n\geqslant 1}A_n(X)$，它是 $A(X)$ 的子代数。若 $X\neq \emptyset$，此李代数不由其次数为 1 的元素生成；推出 $(\Gamma_n)$ 不是 $\Gamma$ 的下中心列。

## 解答

记 $\widehat A=\prod_{n\ge0}A_n(X)$，则 $\Gamma=1+\widehat A_1$、$\Gamma_n=1+\widehat A_n$。对每个 $n\ge1$，映射 $1+a\mapsto a_n$ 在取商后给出 $\Gamma_n/\Gamma_{n+1}\simeq A_n$ 的加法同构：乘法项 $ab$ 在更高次，且任何 $A_n$ 元素均可如此提升。群交换子的首部是 $a_nb_m-b_m a_n$，故该同构保括号。

若 $X$ 非空，取 $x\in X$。由一次项生成的李子代数的二次项只能由 $xy-yx$ 张成，其 $x^2$ 系数恒为零；但是 $x^2$ 是 $A_2$ 中非零基字。因此关联李代数不由一次项生成。下中心列的关联李代数一定由一次项生成，于是自然滤过不是下中心列。

---
