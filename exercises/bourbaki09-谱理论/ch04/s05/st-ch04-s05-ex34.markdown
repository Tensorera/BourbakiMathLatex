## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间。对 E 的所有自同态 $u$ 与 $v$ ，我们记 $[u,v] = uv - vu$ ，并定义 $\mathrm{E}_{u,v} = \overline{\mathrm{Im}(u)} \cap \mathrm{Ker}(v)$ 。

设 $p$ 与 $q$ 为 E 的正交投影算子。我们令 $a = p - q$ 且 $b = 1_{\mathrm{E}} - p - q$ 。 a) 若存在 E 的酉自同态 $u$ 使 $upu^{-1} = q$ 且 $uqu^{-1} = p$ ，则 $\mathrm{E}_{p,q}$ 与 $\mathrm{E}_{1 - p,1 - q}$ 的希尔伯特维数相等。

**b)** 我们有关系式

$$
a ^ {2} + b ^ {2} = 1 _ {\mathrm{E}}, \qquad a b + b a = 0, \qquad [ p, a ] = [ q, a ] = [ p, b ] = [ q, b ] = 0.
$$

**c)** 直到并包括问题 $f$ ) 为止，我们都假设 $\mathrm{E}_{p,q} = \mathrm{E}_{1 - p,1 - q} = \{0\}$ 。自同态 $b$ 是单射；设 $s$ 为从 $\mathbf{R}$ 到 $\mathbf{R}$ 的、满足下式的函数

$$
s (x) = \left\{ \begin{array}{l l} 1 & \text { if } x > 0 \\ 0 & \text { if } x = 0 \\ - 1 & \text { if } x <   0. \end{array} \right.
$$

自同态 $u = s(b)$ 是酉的。

$d)$ 对每个 $\varepsilon > 0$ ，我们有 $(|b| + \varepsilon)a = a(|b| + \varepsilon)$ 。

**e)** 我们有 $uau^{-1} = -a$ （验证 $s(b) = \lim_{\varepsilon \to 0} b(|b| + \varepsilon)^{-1}$ ）以及 $ubu^{-1} = b$ 。

**f)** 我们有 $upu^{-1} = q$ 且 $uqu^{-1} = p$ 。

**g)** 我们假设 $E_{p,q}$ 的希尔伯特维数等于 $E_{1-p,1-q}$ 的希尔伯特维数。则存在 E 的酉自同态 u 使 $upu^{-1} = q$ 且 $uqu^{-1} = p$ 。（空间 $E_{p,q}$ 与 $E_{1-p,1-q}$ 正交；考虑希尔伯特空间 $F = E_{p,q} \oplus E_{1-p,1-q}$ ，并对由 p 与 q 通过过渡到子空间导出的 $F^{\circ}$ 的正交投影算子应用前面的情形。）

**h)** 假设 $\|p-q\|<1$ 。存在 E 的酉自同态 u 使 $upu^{-1}=q$ 且 $uqu^{-1}=p$ 。

**i)** 假设 $a = p - q$ 是紧的。自同态 $k = qp$ 通过过渡到子空间诱导出弗雷德霍姆线性映射 $\widetilde{k}$ （从 $p$ 的像到 $q$ 的像）。存在 E 的酉自同态 $u$ 使 $upu^{-1} = q$ 且 $uqu^{-1} = p$ ，当且仅当 $\widetilde{k}$ 的指标为零。

## 解答

令 $P=\operatorname{im}p$、$Q=\operatorname{im}q$，则 $E_{p,q}=P\cap Q^\perp$，而 $E_{1-p,1-q}=P^\perp\cap Q$。

**(a)** 同时交换 $p,q$ 的酉算子将前一空间酉地送到后一空间，故维数相等。

**(b)** 展开平方得 $a^2=p+q-pq-qp$、$b^2=1-p-q+pq+qp$，且 $ab=qp-pq=-ba$。题面的四个一次交换子一般不为零；例如 $[p,a]=-[p,q]$，取二维中对两条不同且不正交的直线的投影即可得反例。平方才满足 $[p,a^2]=[q,a^2]=[p,b^2]=[q,b^2]=0$，这可由展开直接得到。

**(c)** 若 $bx=0$，则 $x=px+qx$，再乘 $p$ 或 $q$ 得 $pqx=qpx=0$，故 $x\in(P\cap Q^\perp)\oplus(P^\perp\cap Q)$。反向由定义成立。假设这两空间为零，谱投影 $1_{\{0\}}(b)$ 为零，因此 $s(b)^2=1$，且 $s(b)$ 自伴，故为酉算子。

**(d, e)** $ab=-ba$ 推出 $a$ 与 $b^2$ 交换，故由连续谱演算与 $|b|$ 及 $(|b|+\varepsilon)^{-1}$ 交换。因此 $b(|b|+\varepsilon)^{-1}$ 与 $a$ 反交换。由谱定理和有界收敛，它强收敛到 $s(b)$，故 $ua=-au$。又谱演算使 $u$ 与 $b$ 交换。

**(f)** 由 $p=(1-b+a)/2$、$q=(1-b-a)/2$，共轭于 $u$ 就把两投影互换。

**(g)** 令 $F=(P\cap Q^\perp)\oplus(P^\perp\cap Q)$。两直和分量正交且同时约化 $p,q$，维数相同让我们选择酉同构，并用其逆构成 $F$ 上交换两分量的酉算子。在 $F^\perp$ 上套用 (c)–(f)，两所得算子的直和即为所求。

**(h)** 在 $F$ 的两个分量上，$a$ 分别为 $1$ 与 $-1$。若 $\|a\|<1$，二者都为零，再用 (f)。

**(i)** 记 $\widetilde k=q|_P:P\to Q$，其伴随为 $p|_Q$。则 $\widetilde k^*\widetilde k=1_P+p(q-p)|_P$、$\widetilde k\widetilde k^*=1_Q+q(p-q)|_Q$，二者为恒等加紧算子。这给出 $\widetilde k$ 的闭像及有限维的核与余核，亦即 Fredholm 性。其核为 $P\cap Q^\perp$，伴随核为 $P^\perp\cap Q$，故指标为二者维数之差。由 (a,g)，指标为零恰是可由酉算子互换的条件。

---
