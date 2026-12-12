## 题面

设 $G$ 为局部紧群，$\beta$ 为 $G$ 上的一个左 Haar 测度。证明：代数 $L^1(G, \beta)$ 有单位元当且仅当 $G$ 是离散的。（设 $G$ 非离散，并取 $f_0 \in L^1(G, \beta)$ 。存在一个紧邻域 $V$ （$e$ 的）使得

$$
\int_ {V} | f _ {0} (x) | d \beta (x) <   1.
$$

设 $\mathbf{U}$ 是 $e$ 的一个对称紧邻域，使得 $\mathbf{U}^2 \subset \mathbf{V}$ 。那么对几乎每个 $x \in \mathbf{U}$ ，

$$
\left| \left(\varphi_ {\mathrm{U}} * f _ {0}\right) (x) \right| = \int_ {\mathrm{U}} \left| f _ {0} \left(y ^ {- 1} x\right) \right| d \beta (y) \leqslant \int_ {\mathrm{V}} \left| f _ {0} (x) \right| d \beta (x) <   1,
$$

因而 $f_0$ 不是 $L^1(G, \beta)$ 的单位元。

## 解答

若 $G$ 离散，则 $\varepsilon_e=\beta(\{e\})^{-1}1_{\{e\}}\beta$，对应的密度即 $L^1(G,\beta)$ 中单位元。

反之，设 $f_0$ 为单位元，$\lambda=f_0\beta$。取紧支承连续的非负近似单位 $u_i$，Haar 积分为一且支集趋于 $e$。按单位元性质有 $\lambda*(u_i\beta)=u_i\beta$。因为 $u_i\beta\to\varepsilon_e$ 淡收敛且变差有界、支集最终在共同紧集内，左边淡趋于 $\lambda*\varepsilon_e=\lambda$。故 $\lambda=\varepsilon_e$，于是 $\beta(\{e\})>0$。Haar 不变性使每个单点都有同样正质量；由于紧集质量有限，任何紧邻域都只能是有限集。因此 $e$ 是孤立点，$G$ 离散。

---
