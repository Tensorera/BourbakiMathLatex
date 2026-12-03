## 题面

**第 14 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

a) 令 $\mu, \nu \in \mathrm{P}_{++}$，令 $\gamma$ 为 $\mathrm{E}(\mu)$ 的一个权。令 $\rho_{\mu}$ 为 $\mathfrak{g}$ 在 $\mathrm{E}(\mu)$ 上的表示。令 $X_{\alpha} \in \mathfrak{g}^{\alpha} - \{0\}, Y_{\alpha} \in \mathfrak{g}^{-\alpha} - \{0\}$。若 $\alpha \in \mathrm{B}$，置 $\nu_{\alpha} = \nu(H_{\alpha})$，并

$$
\mathrm{E} ^ {+} (\mu , \gamma , \nu) = \mathrm{E} (\mu) ^ {\gamma} \cap \bigcap_ {\alpha \in \mathrm{B}} \mathrm{Ker} \rho_ {\mu} (X _ {\alpha}) ^ {\nu_ {\alpha} + 1},
$$

$$
\mathrm{E} ^ {-} (\mu , \gamma , \nu) = \mathrm{E} (\mu) ^ {\gamma} \cap \bigcap_ {\alpha \in \mathrm{B}} \operatorname{Ker} \rho_ {\mu} (Y _ {\alpha}) ^ {\nu_ {\alpha} + 1},
$$

$$
d ^ {+} (\mu , \gamma , \nu) = \dim \mathrm{E} ^ {+} (\mu , \gamma , \nu), \quad d ^ {-} (\mu , \gamma , \nu) = \dim \mathrm{E} ^ {-} (\mu , \gamma , \nu).
$$

对所有 $\lambda \in \mathfrak{h}^*$，置 $\lambda^{*} = -w_{0}\lambda$，其中 $w_{0}$ 是 W 中把 B 变为 $-B$ 的元素。证明

$$
d ^ {+} (\mu , \gamma , \nu) = d ^ {-} (\mu , - \gamma^ {*}, \nu^ {*}).
$$

**b)** 令 $\lambda_1, \lambda_2 \in \mathrm{P}_{++}$，V 为 $\mathfrak{g}$-模 $\mathrm{Hom}_k(\mathrm{E}(\lambda_1^*), \mathrm{E}(\lambda_2))$，U 为由 $\varphi \in V$ 中满足 $Y_\alpha. \varphi = 0$（对所有 $\alpha \in B$）者组成的集合，$w$ 为 $\mathrm{E}(\lambda_1^*)$ 中的本原向量。证明 $\varphi \mapsto \varphi(w)$ 是从 U 到由 $v \in \mathrm{E}(\lambda_2)$ 中满足 $Y_\alpha^{\lambda_1^*(H_\alpha)+1}. v = 0$（对所有 $\alpha \in B$）者组成的集合的同构。（为证满射，使用§7的习题15。）

**c)** 采用命题2的记号，证明对 $\lambda_1, \lambda_2, \lambda \in \mathrm{P}_{++}$，

$$
\begin{array}{r} m (\lambda_ {1}, \lambda_ {2}, \lambda) = d ^ {+} (\lambda , \lambda_ {2} - \lambda_ {1} ^ {*}, \lambda_ {1} ^ {*}) = d ^ {-} (\lambda , \lambda_ {1} - \lambda_ {2} ^ {*}, \lambda_ {1}) \\ = d ^ {+} (\lambda_ {1}, \lambda - \lambda_ {2}, \lambda_ {2}) = d ^ {-} (\lambda_ {1}, \lambda_ {2} ^ {*} - \lambda^ {*}, \lambda_ {2} ^ {*}). \end{array}
$$

（注意 $m(\lambda_1,\lambda_2,\lambda)$ 是 $\mathfrak{g}$-不变元在

$$
\mathrm{E} (\lambda) ^ {*} \otimes \mathrm{E} (\lambda_ {1}) \otimes \mathrm{E} (\lambda_ {2}),
$$

中所成空间的维数，因而等于 $m(\lambda_1^*, \lambda, \lambda_2)$。）

$d)$ 令 $\lambda_1, \lambda_2 \in \mathrm{P}_{++}$，并令 $\lambda$ 为 $\mathrm{P}_{++} \cap \mathrm{W}.$ ( $\lambda_1 - \lambda_2^*$ ) 的唯一元素。我们有

$$
m (\lambda_ {1}, \lambda_ {2}, \lambda) = 1.
$$

（使用 c)。）由此推出 $\mathrm{E}(\lambda_1) \otimes \mathrm{E}(\lambda_2)$ 含有唯一同构于 $\mathrm{E}(\lambda)$ 的子模。

**e)** 保留 $d$ ) 的记号。证明下列条件等价：

**(i)** $\lambda = \lambda_{1} + \lambda_{2}$

**(ii)** $\| \lambda \| = \| \lambda_1 + \lambda_2 \|$

**(iii)** $\lambda_{1}$ 与 $\lambda_2^*$ 正交

**(iv)** $\lambda_{1}$ 与 $\lambda_2^*$ 不相交（习题13）

**(v)** $\lambda_{1}$ 与 $\lambda_{2}$ 不相交。

由此断定，$\mathrm{E}(\lambda_{1})\otimes\mathrm{E}(\lambda_{2})$ 不是单模，除非 $\lambda_{1}$ 与 $\lambda_{2}$ 不相交（从而给出§7习题18 f) 的又一个证明）。

## 解答

---
