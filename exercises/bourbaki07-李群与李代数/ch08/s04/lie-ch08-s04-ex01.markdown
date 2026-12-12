## 题面

**第 1 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

本段中所考察的李代数不一定是有限维的。

保留第2节的记号。令 $\lambda \in k^{\mathrm{B}}$。对任意 $\alpha \in \mathrm{B}$，将向量空间 E 的自同态 $X_{-\alpha}^{\lambda}, H_{\alpha}^{\lambda}, X_{\alpha}^{\lambda}$ 与之关联，使得

$$
X _ {- \alpha} ^ {\lambda} (\alpha_ {1}, \ldots , \alpha_ {n}) = (\alpha , \alpha_ {1}, \ldots , \alpha_ {n})
$$

$$
H _ {\alpha} ^ {\lambda} (\alpha_ {1}, \ldots , \alpha_ {n}) = (\lambda (\alpha) - \sum_ {i = 1} ^ {n} n (\alpha_ {i}, \alpha)) (\alpha_ {1}, \ldots , \alpha_ {n}).
$$

向量 $X_{\alpha}^{\lambda}(\alpha_{1},\ldots,\alpha_{n})$ 由关于 n 的归纳用下式定义

$$
X _ {\alpha} ^ {\lambda} (\alpha_ {1}, \ldots , \alpha_ {n}) = (X _ {- \alpha_ {1}} ^ {\alpha} X _ {\alpha} ^ {\lambda} - \delta_ {\alpha , \alpha_ {1}} H _ {\alpha} ^ {\lambda}) (\alpha_ {2}, \ldots , \alpha_ {n}),
$$

其中 $\delta_{\alpha, \alpha_1}$ 是 Kronecker 符号；约定，如果 $(\alpha_1, \ldots, \alpha_n)$ 是空字，则 $X_{\alpha}^{\lambda}(\alpha_1, \ldots, \alpha_n)$ 为零。

证明引理1和2对这些自同态仍然成立。于是得到一个表示 $\rho_{\lambda}:\mathfrak{a}\to \mathfrak{gl}(\mathrm{E})$，使得

$$
\rho_ {\lambda} (x _ {\alpha}) = X _ {\alpha} ^ {\lambda}, \rho_ {\lambda} (h _ {\alpha}) = H _ {\alpha} ^ {\lambda}, \rho_ {\lambda} (x _ {- \alpha}) = X _ {- \alpha} ^ {\lambda}.
$$

## 解答

将递推首因子改读为 $X_{-\alpha_1}^{\lambda}$。记首位添加算子为 $F_\beta$、题定权算子为 $H_\alpha$、递推算子为 $E_\alpha$。递推即 $[E_\alpha,F_\beta]=-\delta_{\alpha\beta}H_\alpha$。各 $H_\alpha$ 同时在字基上对角，故彼此交换；添加 $\beta$ 使 $H_\alpha$ 的权减少 $n(\beta,\alpha)$，所以 $[H_\alpha,F_\beta]=-n(\beta,\alpha)F_\beta$。递推的每个非零项从原字恰删掉一个 $\beta$（对字长归纳），故 $[H_\alpha,E_\beta]=n(\beta,\alpha)E_\beta$。这验证引理 1。

三个族的字长次数分别为 $1,0,-1$，分别验证独立即可。$F_\beta$ 在空字上的像彼此独立。若 $\sum_\alpha c_\alpha H_\alpha=0$，与各 $F_\beta$ 作括号，Cartan 矩阵可逆给所有 $c_\alpha=0$。若 $\sum_\alpha d_\alpha E_\alpha=0$，与 $F_\beta$ 作括号得 $d_\beta H_\beta=0$；刚证各 $H_\beta$ 非零，所以 $d_\beta=0$。引理 2 因此成立。由 $\mathfrak a$ 的生成关系表示，指定像唯一延拓为李代数表示 $\rho_\lambda$。

---
