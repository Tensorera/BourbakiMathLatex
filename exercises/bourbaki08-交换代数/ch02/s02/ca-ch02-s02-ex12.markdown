## 题面

**第 12 题**

在环 A 中，用 $\mathfrak{r}(\mathfrak{a})$ 表示理想 $\mathfrak{a}$ 的根。

**(a)** 证明对 A 的三个理想 a、b、c，

$$
\mathfrak {r} (\mathfrak {a} + \mathfrak {b c}) = \mathfrak {r} (\mathfrak {a} + (\mathfrak {b} \cap \mathfrak {c})) = \mathfrak {r} (\mathfrak {a} + \mathfrak {b}) \cap \mathfrak {r} (\mathfrak {a} + \mathfrak {c}).
$$

**(b)** 给出 A 的理想的一个无穷序列 $(\mathfrak{a}_n)$ 的例子，使得 $\mathfrak{r}\left(\bigcap_{n} \mathfrak{a}_n\right) \neq \bigcap_{n} \mathfrak{r}(\mathfrak{a}_n)$ 。

\*(c) 给出一个主理想 $\mathfrak{a}$ 的例子，使得 $\mathfrak{r}(\mathfrak{a})$ 不是有限生成的，而且不存在整数 $n > 0$ 使 $(\mathfrak{r}(\mathfrak{a}))^n \subset \mathfrak{a}$ 。（考虑一个高为 1 的非离散赋值的环。）*

## 解答

**(a)** 理想的根是包含它的所有素理想的交。对一个素理想 $\mathfrak p$，若 $\mathfrak a\subseteq\mathfrak p$，则 $\mathfrak b\mathfrak c\subseteq\mathfrak p$ 当且仅当 $\mathfrak b\subseteq\mathfrak p$ 或 $\mathfrak c\subseteq\mathfrak p$。介于 $\mathfrak b\mathfrak c$ 与两因子之间的 $\mathfrak b\cap\mathfrak c$ 也满足同一等价性。因此两个左式的素理想族都是包含 $\mathfrak a+\mathfrak b$ 的素理想族与包含 $\mathfrak a+\mathfrak c$ 的素理想族之并。取交即得等式。

**(b)** 取 $A=k[X]$，$\mathfrak a_n=(X^n)$（$n\ge1$）。交为零，而各根都等于 $(X)$，故其交非零。

**(c)** 取 $K=\bigcup_{m\ge1}k((t^{1/m!}))$，以最低指数定义赋值 $v:K^\times\to\mathbb Q$。令 $A=\{0\}\cup\{x:v(x)\ge0\}$，它是秩一非离散赋值环。对 $\mathfrak a=(t)$，其根是极大理想 $\mathfrak m=\{0\}\cup\{x:v(x)>0\}$：对任一正值，乘以足够大的整数就至少为 $1$。有限多个 $\mathfrak m$ 的非零元素有一个正的最小值，而它们生成的理想的所有非零元素的值至少为此值，因此不能生成值任意接近零的 $\mathfrak m$。对任意 $n>0$，取 $0<\varepsilon<1/n$ 的有理数，则 $t^{n\varepsilon}\in\mathfrak m^n$，但其值小于 $1$，不在 $(t)$ 中。

---
