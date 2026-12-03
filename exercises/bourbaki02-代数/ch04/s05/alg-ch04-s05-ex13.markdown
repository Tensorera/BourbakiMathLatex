## 题面

（级数的分幂。）记号同练习 10 和练习 11。设 E 和 F 为两个 $k$ -模，$\sigma$ 为 E 上取值于 F 的一个级数。用 $\sigma$ 表示 $\Gamma(E)$ 到 F 中、由 $\sigma$ 所定义的 1 次齐次多项式律。对任意整数 $p$ , $m \in \mathbf{N}$，我们用 $\sigma_m^{(p)}$ 表示与多项式律 $\gamma_p \circ \sigma \circ (\gamma_0 + \gamma_1 + \ldots + \gamma_m)$ 相伴的级数（参见练习 10）。

a) 证明当 $m$ 趋于 $\infty$ 时，序列 $\sigma_{m}^{(p)}$ 在 $S(E, \Gamma_p(F))$ 中收敛于一个级数 $\sigma^{(p)}$ 。级数 $\sigma^{(p)}$ 称为分 $p$ 次幂（对级数 $\sigma$ 而言）。

b) 证明如果 $(x_{i})_{i\in I}$ 是 $E$ 中元素的一个族，且 $\eta \in \mathbf{N}^{(I)}$ ，则

$$
\sigma^ {(p)} \left(\gamma_ {\eta} (x)\right) = \sum_ {\xi \in \mathscr {L}} \prod_ {\alpha \in N ^ {(I)}} \gamma_ {\xi (\alpha)} \left(\sigma \left(\gamma_ {\alpha} (x)\right)\right),
$$

，其中 $\mathcal{L}$ 是 $\mathbf{N}^{(I)}$ 到 $\mathbf{N}$ 中的、满足条件 $\sum_{\alpha} \xi(\alpha) = p$ 与 $\sum_{\alpha} \xi(\alpha) \alpha = \eta$ 的所有有限支撑映射的集合（应用练习 10， $a$）。

c) 证明如果 $\sigma, \tau \in S(E, F)$，则对每个 $p \in \mathbf{N}$ 我们有

$$
\left(\sigma + \tau\right) ^ {(p)} = \sum_ {r + s = p} \sigma^ {(r)} \sigma^ {(s)}
$$

（乘积在代数 $S(E, \Gamma(E))$ 中计算，参见练习 12）。

$d$ ）证明对每个整数 $p\in \mathbf{N}$ 我们有 $\sigma^p = p!\sigma^{(p)}$ ，其中 $\sigma^p$ 是 $p$ 次幂，即 $\sigma$ 在代数 $\mathrm{S}(E, \Gamma(F))$ 中的幂

e) 设 $\Delta_{\mathrm{E}}$ 与 $\Delta_{\mathrm{F}}$ 分别为 $\Gamma(\mathrm{E})$ 与 $\Gamma(\mathrm{F})$ 中的余积。证明对所有 $p \in \mathbf{N}$ 我们有

$$
\Delta_ {F} \circ \sigma^ {(p)} = \sum_ {r + s = p} \left(\sigma^ {(r)} \otimes \sigma^ {(s)}\right) \circ \Delta_ {E}.
$$

## 解答

**(a)、(b)** 记 $\sigma_{\leqslant m}$ 为 $\sigma$ 在次数 $>m$ 上改为零的截断。由第 10 题，其有限多个分量相伴的律之和是多项式律 $P_m$，其值为

$$
(P_m)_L(u)=\sum_{j=0}^m(\operatorname{Id}_L\otimes\sigma)\gamma_{j,L}(u).
$$

所以 $\sigma_m^{(p)}$ 是与 $\boldsymbol\gamma_p\circ P_m$ 相伴的级数，符合题中定义。

取有限多个互相独立的通用变量 $T_i$，并置 $u=\sum_iT_i\otimes x_i$。由第 10 题 (a)，

$$
(P_m)_L(u)=\sum_{|\alpha|\leqslant m}T^\alpha\otimes\sigma(\gamma_\alpha(x)).
$$

再对该和应用分幂加法和标量公式。所得 $T^\eta$ 的系数为

$$
\sum_{\substack{\sum_\alpha \xi(\alpha)=p\\
                 \sum_\alpha\xi(\alpha)\alpha=\eta\\
                 \xi(\alpha)=0\ \text{若 }|\alpha|>m}}
\prod_\alpha\gamma_{\xi(\alpha)}\!\left(\sigma(\gamma_\alpha(x))\right).
$$

按第 10、11 题，这正是 $\sigma_m^{(p)}$ 在 $\gamma_\eta(x)$ 上的值。若某项 $\xi(\alpha)>0$，则逐坐标有 $\alpha\leqslant\eta$，所以即使指标集无限，可能的 $\alpha$ 也只有有限多个。再由 $\sum\xi(\alpha)=p$，整个和有限。若 $m\geqslant|\eta|$，最后的截断限制已自动满足。因此 $\sigma_m^{(p)}$ 在每个固定次数上最终恒定，因为这种单项式生成该次部分。各次的稳定值定义一个级数 $\sigma^{(p)}$，且正是在题给拓扑下的极限。去掉截断限制便得到 (b) 的公式。尤其是，$\sigma^{(p)}$ 在次数 $\leqslant n$ 上只依赖 $\sigma$ 的次数 $\leqslant n$ 的部分。

下面用到一个系数事实。给定同一输入上的两个多项式律，其乘积律的级数是两个级数的卷积。事实上，对通用输入，两个系数展开的 $T^\alpha,T^\beta$ 项都由第 10、11 题给出，逐项相乘后，$T^\eta$ 的系数是对 $\alpha+\beta=\eta$ 求和。而第 3 题给出

$$
\Delta\gamma_\eta(x)=\sum_{\alpha+\beta=\eta}\gamma_\alpha(x)\otimes\gamma_\beta(x),
$$

故与卷积完全一致。类似地，对逐点作张量积的两个律，所得级数是 $(\sigma\otimes\tau)\Delta$。这些系数检验对所有生成单项式成立，足以确定级数。

**(c)** 对有限截断的律 $P_m,Q_m$ 使用分幂加法，
$\boldsymbol\gamma_p(P_m+Q_m)=\sum_{r+s=p}\boldsymbol\gamma_r(P_m)\boldsymbol\gamma_s(Q_m)$。用上述卷积事实，即得截断级数的相应等式。对任意固定次数 $n$ 取 $m\geqslant n$，由 (a) 的稳定性以及 $\Delta$ 保持总次数，等式两边在次数 $\leqslant n$ 已经与极限一致。于是得到所求公式。乘积在 $S(E,\Gamma(F))$ 中计算，因各分幂的值属于 $\Gamma(F)$。

**(d)** 在 $\Gamma(F)$ 中，由分幂乘积关系有 $y^p=p!\gamma_p(y)$，这里 $y$ 通过 $\gamma_1$ 视为一次元素。对每个基代数中的 $P_m(u)$ 使用同一公式，再用卷积事实，得到 $\sigma_{\leqslant m}^p=p!\sigma_m^{(p)}$。逐次取稳定值便得 $\sigma^p=p!\sigma^{(p)}$。$p=0$ 时两边都是 $x\mapsto\varepsilon(x)1$。

**(e)** 对 $\boldsymbol\gamma_p(P_m(u))$ 应用目标余积，由第 3 题，逐点得到 $\sum_{r+s=p}\boldsymbol\gamma_r(P_m(u))\otimes\boldsymbol\gamma_s(P_m(u))$。比较相伴级数，应用上述张量积版本并在固定次数上取稳定值，得到

$$
\Delta_F\sigma^{(p)}
=\sum_{r+s=p}(\sigma^{(r)}\otimes\sigma^{(s)})\Delta_E.
$$

以后还可用同一个系数论证：若 $\sigma$ 已与多项式律 $P$ 相伴，则 $\sigma^{(p)}$ 与实际的复合律 $\boldsymbol\gamma_p\circ P$ 相伴。因为在任一通用展开中，比较总次数 $n$ 的系数时，超过次数 $n$ 的输入项不能贡献，故可用 $P_m$（$m\geqslant n$）代替 $P$。

---
