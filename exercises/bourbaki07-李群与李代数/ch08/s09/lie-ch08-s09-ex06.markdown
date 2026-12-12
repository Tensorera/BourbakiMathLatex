## 题面

**第 6 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

令 $x \mapsto x^*$ 为 $k[\mathrm{P}]$ 上的对合，将所有 $e^p$ 的 $e^{-p}$ 变为 $p \in \mathrm{P}$。$a)$ 置 $\mathrm{D} = d^* d = \prod_{\alpha \in \mathrm{R}} (1 - e^\alpha)$。证明 $d^* = (-1)^{\mathrm{N}} d$，其中 $\mathrm{N} = \mathrm{Card}(\mathrm{R}_+)$，从而 $\mathrm{D} = (-1)^{\mathrm{N}} d^2$。

**b)** 按下列公式在 $\varepsilon$ 上定义两个线性形式 $k[\mathrm{P}]$ 和 I：

$$
\varepsilon (1) = 1, \quad \varepsilon (e ^ {p}) = 0 \quad \text { if } p \in \mathrm{P} - \{0 \}
$$

以及

$$
\mathrm{I} (f) = \frac {1}{m} \varepsilon (\mathrm{D}. f), \quad \mathrm{where} m = \mathrm{Card} (\mathrm{W}).
$$

利用公式 $d = \mathrm{J}(e^{\rho})$，证明 $\mathrm{I}(1) = 1$。

**c)** 令 $\lambda \in \mathrm{P}_{++}$，且 $c_{\lambda} = \operatorname{ch} \mathrm{E}(\lambda) = \mathrm{J}(e^{\lambda + \rho}) / d$。证明若 $\mathrm{I}(c_{\lambda}) = 0$，则 $\lambda \neq 0$。（方法同 $b$。）

$d$ ) 证明 I 在 $\mathbf{Z}[\mathrm{P}]^{\mathrm{W}} = \operatorname {ch}\operatorname {R}(\mathfrak{g})$ 的子代数 $k[\mathrm{P}]$ 上取整数值。若 E 是 $\mathfrak{g}$-模，则 E 中 $\mathfrak{g}$ 的不变子空间的维数等于 I(ch E)。（将情形化归为 E 为单的情形，并使用 $b$）和 $c$。）$e$ ) 有 $\dim \mathrm{E} = \sum_{\lambda \in \mathrm{P}_{++}}\mathrm{I}(c_\lambda^*\mathrm{ch}\mathrm{E})d(\lambda)$，其中 $d(\lambda) = \dim \mathrm{E}(\lambda)$。特别地：

$$
\mathrm{I} (c _ {\lambda} ^ {*} c _ {\mu}) = \delta_ {\lambda \mu} \quad \text { if } \lambda , \mu \in \mathrm{P} _ {+ +}.
$$

$f)$ 若 $\lambda, \mu, \nu \in \mathrm{P}_{++}$，则命题2中的整数 $m(\lambda, \mu, \nu)$ 等于 $\mathrm{I}(c_{\lambda} c_{\mu} c_{\nu}^{*})$。推出恒等式

$$
d (\lambda) d (\mu) = \sum_ {\nu \in \mathrm{P} _ {+ +}} m (\lambda , \mu , \nu) d (\nu) \quad \lambda , \mu , \nu \in \mathrm{P} _ {+ +}.
$$

（将 e) 应用于 g-模 $\mathrm{E} = \mathrm{E}(\lambda) \otimes \mathrm{E}(\mu).$

## 解答

**a)** $w_0\rho=-\rho$，故 $d^*=J(e^{-\rho})=\epsilon(w_0)d=(-1)^Nd$。分母乘积式再给 $d^*d=\prod_{\alpha\in R}(1-e^\alpha)$。

**b)–c)** 从 $d^*J(e^{\lambda+\rho})$ 取常数项，只有等式 $w\rho=u(\lambda+\rho)$ 的配对贡献。当 $\lambda=0$，$\rho$ 正则故 $w=u$，每项符号积为一，共 $|W|$ 项；当 $\lambda\ne0$ 两个正则占优权不同，没有配对。

**d)** 任何角色是简单角色按整数重数相加。不变量维数正是平凡角色重数，b)–c) 给出所求。虚角色同理给整数值。

**e)** $E(\lambda)^*\otimes E$ 的不变量就是 $\operatorname{Hom}_{\mathfrak g}(E(\lambda),E)$，维数为相应重数。由 d) 即得正交性与按重数计算维数的公式。

**f)** 对 $E=E(\lambda)\otimes E(\mu)$ 应用 e)，按重数写出各单因子，得两个公式。

---
