## 题面

**第 13 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

a) 令 $\mathfrak{a}$ 为幂零李代数，$x \in \mathfrak{a}, n \in \mathbf{N}, p \in \mathbf{N}$。存在 $l \in \mathbf{N}$，使得对所有 $x^{l}y_{1} \ldots y_{n} \in \mathrm{U}(\mathfrak{a})x^{p}$，都有 $y_{1}, \ldots, y_{n} \in \mathfrak{a}$。

**b)** 令 $\lambda, \mu \in \mathfrak{h}^*$，且 $\alpha \in \mathrm{B}$ 满足

$$
\mathrm{Z} (s _ {\alpha} \mu - \rho) \subset \mathrm{Z} (\mu - \rho) \subset \mathrm{Z} (\lambda - \rho).
$$

假设 $\lambda \in \mathrm{P}$。令 $p = \lambda (H_{\alpha})\in \mathbf{Z}$。证明：

$b_{1})$ 若 $p \leq 0$，则 $\mathrm{Z}(\lambda - \rho) \subset \mathrm{Z}(s_{\alpha}\lambda - \rho)$。

$$
b _ {2}) \text {   If   } p > 0, \text {   then   } \mathrm{Z} (s _ {\alpha} \mu - \rho) \subset \mathrm{Z} (s _ {\alpha} \lambda - \rho) \subset \mathrm{Z} (\lambda - \rho).
$$

（使用 $a$，以及§6命题6的推论1。）

**c)** 令 $\lambda \in \mathfrak{h}^*$，$\alpha \in \mathrm{R}$，且 $m = \lambda(H_{\alpha})$。假设 $m \in \mathbf{N}$。证明

$$
\mathrm{Z} (s _ {\alpha} \lambda - \rho) \subset \mathrm{Z} (\lambda - \rho).
$$

(先对 $\lambda \in \mathrm{P}$ 使用 $b$ 证明此事，然后在一般情形下使用习题12 $d$。) $^{17}$

## 解答

**a)** $\operatorname{ad}x$ 在 $\mathfrak a$ 上有统一幂零指数 $d$，所以在长度 $n$ 的乘积上，次数大于 $n(d-1)$ 的导数均为零。把 $x^l y_1\cdots y_n$ 用
$x^l u=\sum_{j=0}^l\binom lj(\operatorname{ad}x)^j(u)x^{l-j}$ 展开，取 $l\ge p+n(d-1)$ 即可。

**b)** 写 $F=X_{-\alpha}$，令 $v$ 是 $Z(\lambda-\rho)$ 的最高权生成元。若 $p\le0$，对最高权参数 $s_\alpha\lambda$ 用秩一公式：$F^{-p}$ 作用于其最高生成元成为权 $\lambda-\rho$ 的最高权向量，给 b1)。若 $p>0$，$F^pv$ 是原始向量，生成 $N\simeq Z(s_\alpha\lambda-\rho)$。在商 $Z(\lambda-\rho)/N$ 中，$F$ 由 a) 局部幂零，正算子因权的上界也局部幂零，故秩一表示局部有限。令 $q=\mu(H_\alpha)$，它由第一条嵌入可知为非负整数，其嵌入生成元是 $F^q u$，其中 $u$ 是 $Z(\mu-\rho)$ 的生成元。$u$ 的像若非零，是秩一最高权 $q-1$ 的向量，所以 $F^q\bar u=0$；当 $q=0$ 时最高权为负，$\bar u$ 本身等于零。因此第一子模落在 $N$ 内，给 b2)。

**c)** 需限制为正根 $\alpha$。例如在秩一令 $\beta$ 为正根并取 $\lambda(H_\beta)=-1$，用负根 $\alpha=-\beta$ 时 $m=1$，但 $s_\alpha\lambda-\rho$ 高于 $\lambda-\rho$，嵌入不可能。对正单根结论就是秩一公式。对非单正根，选单根 $\beta$ 使 $\alpha(H_\beta)>0$，则 $s_\beta\alpha$ 仍为正且高度较小。固定 $m$，先取 $\lambda\in P,\ \lambda(H_\alpha)=m,\ \lambda(H_\beta)<0$。令 $\Lambda=s_\beta\lambda$、$M=s_\beta s_\alpha\lambda$。按高度归纳得到 $Z(M-\rho)\subseteq Z(\Lambda-\rho)$。又 $M(H_\beta)=-\lambda(H_\beta)+m\alpha(H_\beta)>0$，故秩一公式给 $Z(s_\beta M-\rho)\subseteq Z(M-\rho)$。在这两条嵌入上用 b2)，因为 $\Lambda(H_\beta)>0$，得 $Z(s_\alpha\lambda-\rho)\subseteq Z(\lambda-\rho)$。这些整点在 $\lambda(H_\alpha)=m$ 内 Zariski 稠密：$H_\alpha$ 在逆根格上本原，且切向整格上 $\lambda(H_\beta)$ 非常数，半空间内仍包含一个满秩整锥的平移。最后用 12(d) 对固定差 $m\alpha$ 取闭包。

---
