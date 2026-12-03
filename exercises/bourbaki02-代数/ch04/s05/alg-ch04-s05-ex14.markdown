## 题面

沿用练习 13 中的记号，假设 $\sigma \in S(E, F)$ 的阶为 $\geqslant 1$ 。

a) 证明对每个 $p \in \mathbf{N}$，$\sigma^{(p)}$ 的阶为 $\geqslant p$ 。由此推出族 $(\sigma^{(p)})_{p \in \mathbf{N}}$ 是可和的。记 $\mathbf{A}(\sigma) = \sum_{p} \sigma^{(p)}$，验证对每个 $n \in \mathbf{N}$，

$$
\mathbf {A} (\sigma) \left(\Gamma_ {n} (\mathrm{E})\right) \subset \Gamma_ {0} (\mathrm{F}) + \dots + \Gamma_ {n} (\mathrm{F}).
$$

b) 证明如果 $\operatorname{Ker}(\sigma) \supset \Gamma_m(E)$ 对所有 $m \neq 1$ 成立，则 $A(\sigma) = \Gamma(\sigma \circ \gamma_1)$ 。

c) 证明 $\mathbf{A}(\sigma)$ 是余代数 $\Gamma(\mathbf{E})$ 到余代数 $\Gamma(\mathbf{F})$ 中的同态，且与余单位相容（参见练习 13，e)）。

d) 证明如果 $\sigma, \tau \in S(E, F)$ 是两个阶为 $\geqslant 1$ 的级数，则 $A(\sigma + \tau) = A(\sigma)A(\tau)$，其中乘积 $A(\sigma)A(\tau)$ 由 $\Gamma(E)$ 中的乘积定义（参见练习 13，c)）。

## 解答

**(a)** 在第 13 题 (b) 的公式中，$\alpha=0$ 时 $\sigma(\gamma_\alpha(x))=\sigma(1)=0$。而对 $s>0$，$\gamma_s(0)=0$，由分幂标量公式取标量 $0$ 可知。因此非零贡献中每个被选用的 $\alpha$ 都有 $|\alpha|\geqslant1$。于是
$|\eta|=\sum_\alpha\xi(\alpha)|\alpha|\geqslant\sum_\alpha\xi(\alpha)=p$。这些单项式生成各次分量，故 $\sigma^{(p)}$ 的阶至少为 $p$。任一输入只有有限个非零齐次分量，于是只有限多个 $p$ 有贡献，故数值逐点可和。又 $\sigma^{(p)}$ 的值在 $\Gamma_p(F)$，所以 $A(\sigma)$ 将 $\Gamma_n(E)$ 映入 $\bigoplus_{0\leqslant p\leqslant n}\Gamma_p(F)$。

**(b)** 令 $f=\sigma\gamma_1:E\to F$。若 $\sigma$ 仅有一次分量，它就是与线性律 $f$ 相伴的级数。第 13 题的系数事实表明，$\sigma^{(p)}$ 与 $\boldsymbol\gamma_p\circ f$ 相伴。这是 $p$ 次齐次律，并且由 $\Gamma_p(f)$ 表示，因为 $\Gamma(f)$ 与分幂生成映射相容，且与基变换相容。由表示的唯一性，$\sigma^{(p)}$ 在 $\Gamma_p(E)$ 上恰为 $\Gamma_p(f)$，在其余次数上为零。求和即 $A(\sigma)=\Gamma(f)$。

**(c)** 对每个输入，在第 13 题 (e) 的等式中对 $p$ 求和。因 (a) 及余积保持总次数，所有和在该输入上有限。于是

$$
\Delta_F A(\sigma)
=\sum_{r,s}(\sigma^{(r)}\otimes\sigma^{(s)})\Delta_E
=(A(\sigma)\otimes A(\sigma))\Delta_E.
$$

余单位 $\varepsilon_F$ 消去次数 $p>0$ 的所有值，零次项 $\sigma^{(0)}$ 是由常值 $1$ 产生的级数，等于 $\varepsilon_E$ 乘以单位。因此 $\varepsilon_F A(\sigma)=\varepsilon_E$。

**(d)** 将第 13 题 (c) 对 $p$ 求和，由卷积的双线性及各输入上的有限性，得到

$$
A(\sigma+\tau)
=\sum_{r,s}\sigma^{(r)}\tau^{(s)}
=\left(\sum_r\sigma^{(r)}\right)\left(\sum_s\tau^{(s)}\right).
$$

此处是 $S(E,\Gamma(F))$ 中由 $\Delta_E$ 和 $\Gamma(F)$ 的乘法定义的卷积。余积对每个输入取值于张量积，且只涉及有限次数，因此第二个等号确可逐项计算。

---
