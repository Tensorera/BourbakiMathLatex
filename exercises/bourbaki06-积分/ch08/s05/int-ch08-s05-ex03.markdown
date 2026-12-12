## 题面

设 $G$ 为局部紧群，$\chi$ 是 $G$ 在 $\mathbf{R}_+^*$ 中的一个连续表示。把命题 4、5 与 6 推广到集合 $\Gamma_{\chi}$ （诸测度 $\alpha \in \Gamma$ 所成的），其中 $\chi$ 在 $H_{\alpha}$ 上的限制是 $\alpha$ 的模。（把测度 $\mu$ 换成 $\chi \cdot \mu$ ，并考虑商测度 $(\chi \cdot \mu) / \overset{\vee}{\alpha}$ 。）

## 解答

取右 Haar 测度 $\mu$，令 $m=\chi\mu$，并对 $\alpha\in\Gamma_\chi$ 令 $\lambda_\alpha=\check\alpha$，它是 $H_\alpha$ 的左 Haar 测度。按本书的模约定，$m$ 受 $x\mapsto xh^{-1}$ 推前的乘子是 $\chi(h)$，等于 $\Delta_{H_\alpha}(h)$，所以商测度 $m_\alpha=m/\lambda_\alpha$ 存在。其积分公式为
$$
m(f)=m_\alpha(F_\alpha f),\qquad
F_\alpha f(xH_\alpha)=\int f(xh)\,d\lambda_\alpha(h).
$$
因为 $\lambda_\alpha$ 左不变，纤维平均在右陪集上有定义。$\Gamma_\chi$ 在 $\Gamma$ 中闭，因为其条件等价于 $\check\alpha=\chi\alpha$，而反演与乘以连续函数都淡连续。

**命题 4 的推广。** 函数 $\alpha\mapsto m_\alpha(G/H_\alpha)$ 在 $\Gamma_\chi$ 上淡下半连续。确实，正的紧支承商空间连续函数都可写为 $F_\alpha f$，其中 $f\in C_c(G)$ 非负（纤维平均的满射性）。所以总质量是
$$
m_\alpha(G/H_\alpha)=
\sup_{0\ne f\in C_c(G),\ f\ge0}
\frac{m(f)}{\|F_\alpha f\|_\infty}.
$$
若 $K=\operatorname{supp} f$，则 $F_\alpha f$ 在 $\pi_\alpha(K)$ 外为零，而上确界范数可在 $x\in K$ 取。随 $x$ 在 $K$ 变化，$h\mapsto f(xh)$ 在一个固定紧支集上的一致范数拓扑中组成紧集。淡收敛的正测度在此紧支集上的质量最终一致有界，故对这一测试族的积分一致收敛。由此分母随 $\alpha$ 连续，且对 $f\ne0$ 严格正，给出下半连续性。

**命题 5 的推广。** 若 $g\ge0$ 对 $m$ 可积，则在
$$
\Gamma_\chi(g)=\{\alpha\in\Gamma_\chi:\ \int^*g(xh)\,d\lambda_\alpha(h)\ge1\ \text{对每个 }x\in G\}
$$
上，总质量淡连续。纤维积分公式延伸到正可积函数，故这些商测度的总质量至多 $m(g)<\infty$。固定 $\alpha\in\Gamma_\chi(g)$ 与 $\epsilon\in(0,1)$。取紧 $K$ 使 $\int_{G\setminus K}g\,dm<\epsilon$。对任意 $\alpha'\in\Gamma_\chi(g)$，由纤维积分公式，
$$
m_{\alpha'}\bigl((G/H_{\alpha'})\setminus\pi_{\alpha'}(K)\bigr)
\le\int_{G\setminus KH_{\alpha'}}g\,dm<\epsilon .
$$
取非负 $f\in C_c(G)$，使 $F_\alpha f\le1$，且在 $\pi_\alpha(K)$ 上等于一，这可由商上截断函数及纤维平均的满射性得到。由上段的一致收敛，邻近 $\alpha$ 的 $\alpha'$ 在 $K$ 上有 $F_{\alpha'}f>1-\epsilon$。于是
$$
(1-\epsilon)m_{\alpha'}(\pi_{\alpha'}(K))\le m(f)\le m_\alpha(G/H_\alpha).
$$
加上对补集的估计，令 $\epsilon\downarrow0$，得上半连续性。

**命题 6 的推广。** 若 $G$ 由对称紧单位邻域 $L$ 生成，则商紧的 $\alpha$ 在 $\Gamma_\chi$ 内构成开集，总质量在此开集上连续。对一个这样的 $\alpha$，取 $g\in C_c(G)$ 非负且 $F_\alpha g\equiv2$。设 $K=\operatorname{supp}g$。由在紧集 $LK$ 上的一致连续依赖，对 $\alpha'$ 在 $\alpha$ 的某淡邻域内有 $F_{\alpha'}g\ge1$ 于 $LK$，因而 $LK\subset KH_{\alpha'}$。归纳得 $L^nK\subset KH_{\alpha'}$，于是 $G=KH_{\alpha'}$，商空间紧。又 $F_{\alpha'}g$ 在右陪集上恒定，故它在整个群上 $\ge1$。此邻域遂包含于 $\Gamma_\chi(g)$，结论由推广后的命题 5 得到。

---
