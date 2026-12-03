## 题面

a) 设 $\mathbf{K}$ 为一个域，$\mathbf{X}_1, \ldots, \mathbf{X}_n$ 为不定元。证明对任意指数 $\nu_1 < \nu_2 < \ldots < \nu_n$，行列式 $\det(\mathbf{X}_i^{\nu_j})$ 在 $\mathbf{K}(\mathbf{X}_1, \ldots, \mathbf{X}_n)$ 中非零。

b) 设 $s_k$ ( $1 \leqslant k \leqslant n$ ) 为 $X_j$ 中的初等对称多项式，且 $r_1, \ldots, r_n$ 为 $n$ 个元素，均属域 $K(X_1, \ldots, X_n)$ 。我们令（引入新的不定元 T）

$$
\mathrm{R} (\mathrm{T}) = \frac {1 + r _ {1} \mathrm{T} + \cdots + r _ {n} \mathrm{T} ^ {n}}{1 + s _ {1} \mathrm{T} + \cdots + s _ {n} \mathrm{T} ^ {n}} = 1 + u _ {1} \mathrm{T} + \dots + u _ {k} \mathrm{T} ^ {k} + \dots .
$$

证明如果有 $n$ 个系数 $u_{k}$ 为零，则所有 $u_{k}$ 都为零。（把 $R(T)$ 分解为部分分式。）

\* $c$ ) 假设 $\mathbf{K}$ 的特征为零。令 $\{\nu_1,\nu_2,\dots,\nu_n\}$ 为 $n$ 个 $\geqslant 1$ 的 $\mathbf{N}$ 中元素构成的集合，并设 $\mathbf{M}$ 为该集合在 $\mathbf{N}$ 中的补集；再假设 $\mathbf{M}$ 在加法下稳定。证明若 $y_{1},\ldots ,y_{n}$ 是 $n$ 个元素，均属 $\mathbf{K}(\mathbf{X}_1,\dots,\mathbf{X}_n)$ ，使得

$$
p _ {\nu _ {j}} (y _ {1}, \dots , y _ {n}) = p _ {\nu _ {j}} (\mathbf {X} _ {1}, \dots , \mathbf {X} _ {n})
$$

对 $1 \leqslant j \leqslant n$ 成立，则 $y_{j} = X_{j}$ 对 $1 \leqslant j \leqslant n$ 成立，至多相差一个置换。（考察 $\log R(T) = v_{1}T + v_{2}T^{2} + \cdots + v_{k}T^{k} + \cdots$ 的展开式，注意 $v_{\nu_{j}} = 0$ 对 $1 \leqslant j \leqslant n$ 成立，并考察 $v_{k}$ 与 $u_{k}$ 之间的关系。） \*

## 解答

**a)** 展开行列式。每个置换项的指数族不同，因为各 $\nu_j$ 不同，且其系数是 $1$ 或 $-1$。因此没有抵消，行列式非零。若允许负指数，相同论证在洛朗多项式环中成立。

**b)** 分母为 $\prod_i(1+X_iT)$，一次因子互异。部分分式分解给出 $R(T)=C+\sum_i a_i/(1+X_iT)$。故 $u_j=\sum_i a_i(-X_i)^j$ 对每个 $j\ge1$ 成立。若 $n$ 个不同正指标上的 $u_j$ 为零，a) 表明系数矩阵可逆，从而所有 $a_i=0$。因 $R(0)=1$，这时 $R=1$，全部正次系数为零。

**c)** 在 b) 中取分子为 $\prod_i(1+y_iT)$。形式对数的 $T^k$ 系数为

$$
\frac{(-1)^{k-1}}{k}\bigl(p_k(y_1,\ldots,y_n)-p_k(X_1,\ldots,X_n)\bigr).
$$

因此 $\log R$ 的支撑包含在 $M$ 中。由于 $M$ 对加法稳定，$R=\exp(\log R)$ 的正次支撑也包含在 $M$ 中。于是 $u_{\nu_j}=0$，由 b) 得 $R=1$。两个一次因子积相等，且右面的次数为 $n$，故没有 $y_i$ 为零。比较一次因子即知两组元素仅相差一个置换。

---
