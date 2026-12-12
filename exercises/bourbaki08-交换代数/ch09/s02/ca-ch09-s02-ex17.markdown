## 题面

**第 17 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是完备离散赋值环，其剩余域 k 是特征为 p 的完美域，其分式域的特征为 0。设 f 是从 W(k) 到 A 的、在剩余域 k 上诱导恒等映射的唯一同态。最后，设 π 是 A 的一个单值化元。

**a)** 存在系数在 $f(\mathbf{W}(k))$ 中的 Eisenstein 多项式 P，使得 $\mathbf{P}(\pi)=0$（利用 VIII, § 5, n° 4）。

**b)** 用 $e$ 表示 $p$ 的赋值。对每个整数 $n \geqslant 0$，用 $U_n$ 表示乘法群 $1 + m_A^n$，并置 $\lambda(n) = \inf(np, n + e)$，$e_1 = e/(p - 1)$。设 $u$ 是 $k^*$ 中元素 $p\pi^{-e}$ 的类。用 $\varphi$ 表示 $U_1$ 的把 $x$ 映为 $x^p$ 的自同态。于是，对每个整数 $n \geqslant 1$，有 $\varphi(U_n) \subset U_{\lambda(n)}$，$\varphi(U_{n+1}) \subset U_{\lambda(n)+1}$，且诱导同态 $\varphi_n: U_n/U_{n+1} \to U_{\lambda(n)}/U_{\lambda(n)+1}$ 当 $n \neq e_1$ 时是同构。若 $n = e_1$，则 $\varphi_n$ 是单射当且仅当方程 $x^{p-1} + u = 0$ 在 $k$ 中无解，且是满射当且仅当方程 $x^p + ux = y$ 在 $k$ 中有解（对每个 $y \in k$）。

**c)** 下列两个条件等价：

**(i)** A 包含 p 次单位根；

**(ii)** $e_1$ 是整数且方程 $x^{p - 1} + u = 0$ 在 $k$ 中有一个解。

**d)** A 的拓扑在 $\mathbf{U}_1$ 上诱导的拓扑与 $\mathbf{U}_1$ 的 p-进拓扑一致。

**e)** 用 S 表示由整数 $n \geqslant 1$（使 A 包含 $p^n$-次单位根）组成的集合。则 $s = \text{Card}(S)$ 是有限的。

**f)** 用 I 表示整数 $i$（与 $p$ 互素且满足 $1 \leqslant i < e + e_1$）组成的集合。则有 Card(I) = $e$，且 $\mathbf{N} - \{0\}$ 在 $\lambda$ 之下的像是 $\mathbf{N} - (\mathbf{I} \cup \{0\})$。

**g)** 若 $e_1$ 是整数且 $\varphi_{e_1}$ 不是满射，则置 $\mathbf{I}' = \mathbf{I} \cup \{e + e_1\}$；否则置 $\mathbf{I}' = \mathbf{I}$。对每个整数 $i \in \mathbf{I}'$，用 $\pi_i$ 表示 A 中赋值为 $i$ 的一个元素。则从 $\mathbf{W}(k)^{\mathbf{I}'}$ 到 $\mathbf{U}_1$ 中的、把 $(a_i)_{i \in \mathbf{I}'}$ 映为 $\prod_{i \in \mathbf{I}'} (1 + \pi_i)^{a_i}$ 的映射是满射；它是

$\mathbf{Z}_{p}$-模的一个同态。

$h)$ 设 $n$ 是 $>e_{1}$ 的整数，$\mathbf{I}(n)$ 是区间 $[n, \lambda(n) - 1]$（$\mathbf{N}$ 的）。对每个整数 $i \in \mathbf{I}(n)$，用 $\pi_{i}$ 表示 $\mathbf{A}$ 中赋值为 $i$ 的一个元素。则从 $\mathbf{W}(k)^{\mathbf{I}(n)}$ 到 $\mathbf{U}_{n}$ 的、把 $(a_{i})_{i \in \mathbf{I}(n)}$ 映为 $\prod_{i \in \mathbf{I}(n)} (1 + \pi_{i})^{a_{i}}$ 的映射是 $\mathbf{Z}_{p}$-模的同构。

**i)** 假设 $k$ 有限，并用 $d$ 表示 A 的分式域在 $\mathbf{Q}_{p}$ 上的次数。则 $\mathbf{Z}_{p}$-模 $1 + m_{\mathbf{A}}$ 同构于 $(\mathbf{Z}/p^{s}\mathbf{Z}) \times \mathbf{Z}_{p}^{d}$。（可利用前面各问，也可利用第 73 页习题 13。）

## 解答

**a)** 将 $C=f(W(k))$ 视为 $A$ 的子环，取 $v(\pi)=1$。$C$ 是以 $p$ 为单值化元的离散赋值环，故非零 $c\in C$ 满足 $v(c)=e v_p(c)$。模 $pA=\pi^e A$，用剩余域逐次提升知 $1,\pi,\ldots,\pi^{e-1}$ 在 $C$ 上生成 $A/pA$。按 $p$ 逐层提升并取极限，知这些元素生成 $A$。它们线性无关，因为各非零 $c_i\pi^i$ 的赋值模 $e$ 互异。将 $\pi^e$ 写成 $\sum_{i<e}c_i\pi^i$，模 $pA$ 得 $c_i\in pC$；右侧赋值为 $e$ 迫使 $c_0\notin p^2C$。所求即 $\pi$ 满足的首一关系。

**b)** 只使用 $n\ge1$ 的群 $U_n$。在等同 $U_n/U_{n+1}\simeq(k,+)$（取 $\pi^n$ 项系数）下，展开 $(1+\pi^n x)^p$。中间项中除一次项外，$2\le j<p$ 的项赋值至少 $e+nj>e+n$。故最低可能的次数为 $\lambda(n)$，相应系数为 $x^p$（$n<e_1$）、$ux$（$n>e_1$）或 $x^p+ux$（$n=e_1$），这里写的是 $k$ 中的 $x$。$\lambda$ 严格递增，故 $U_{n+1}$ 被映至 $U_{\lambda(n)+1}$。由于 $k$ 完美且 $u\ne0$，前两式为双射；末式的核与像给出题中的判据。

**c)** 条件 (i) 应读为含有本原 $p$ 次单位根。对这样的 $\zeta$，由 $\prod_{1\le a<p}(1-\zeta^a)=p$ 得 $v(\zeta-1)=e_1$，故 $e_1$ 为整数；从 b) 得 $(\overline{(\zeta-1)/\pi^{e_1}})^{p-1}+u=0$。反过来，将 $((1+\pi^{e_1}T)^p-1)/(\pi^{p e_1}T)$ 在 $A[T]$ 中展开，模 $\mathfrak m$ 后为 $T^{p-1}+u$。其非零根为单根，由 Hensel 引理可提升为一个单位 $b$，于是 $1+\pi^{e_1}b$ 是本原 $p$ 次单位根。

**d)** 对 $m>e_1$，b) 中的分次同构及完备性给出 $U_m\xrightarrow{x\mapsto x^p}U_{m+e}$ 的同构：逐层修正恰好解出每个目标值，且一个非单位元首个非零分次项经此映射仍非零。因此 $U_{m+re}\subset U_1^{p^r}\subset U_{\lambda^r(1)}$。由于 $\lambda(n)\ge n+1$，两种邻域列共尾。

**e)** 这里也以本原 $p^n$ 次单位根为准。若有这样的 $\zeta$，则 $\prod_{(a,p)=1}(1-\zeta^a)=p$（取 $1\le a\le p^n$），各因子赋值相同，故 $v(\zeta-1)=e/(p^{n-1}(p-1))\ge1$。这只容许有限个 $n$。

**f)** 在 $n\le e_1$ 时 $\lambda(n)=pn$，在 $n\ge e_1$ 时 $\lambda(n)=n+e$，故正整数的像只遗漏严格小于 $e+e_1$ 的正的非 $p$ 倍数。写 $e=(p-1)q+r$，$0\le r<p-1$。若 $r=0$，$1,\ldots,pq-1$ 中剔除 $q-1$ 个倍数后余 $e$ 个；若 $r>0$，在 $1,\ldots,pq+r$ 中剔除 $q$ 个倍数后同样余 $e$ 个。

**g)** 由习题 12，所示映射是 $\mathbb Z_p$-线性的。由 $\delta(T)=1-T+\cdots$ 与 $E_F(a,T)=1-aT+\cdots$，$(1+\pi_i)^a$ 在第 $i$ 层的首项，由 $a\bmod p$ 乘以 $\pi_i$ 的首项得到，因而遍历该层。对任意层 $d\ge1$，沿 $\lambda$ 的唯一逆像向下追溯，遇到 $I'$ 便停止；最终有 $d=\lambda^r(i)$，$i\in I'$。其中每一步的 $\varphi_n$ 均满射，因为非满射时我们特意将相应目标层加入了 $I'$。所以 $(1+\pi_i)^{p^r a}$ 随 $a$ 遍历第 $d$ 层。给任意目标元素，按 $d=1,2,\ldots$ 逐次修正它的分次项，每次在相应第 $i$ 个参数上加 $p^r a$。对固定 $i$，$d$ 越大时相应的 $r$ 越大，参数和在 $W(k)$ 中收敛。指数运算连续（见习题 12），故所得参数的像便是目标元素。

**h)** 对 $n>e_1$，从 $i=n,\ldots,n+e-1$ 出发的数列 $i+re$ 分割所有 $d\ge n$，且相应分次映射均为同构。按 g) 的逐层方法得到满射。若参数族非零，取各非零 $a_i$ 的 $i+e v_p(a_i)$ 中的最小值，它唯一出现，因为各 $i$ 模 $e$ 互异。对应积的该分次项非零（初始项非零，随后经过的分次映射皆为同构），故核为零。

**i)** 若 $[k:\mathbb F_p]=f_0$，$W(k)$ 在 $\mathbb Z_p$ 上自由秩 $f_0$，由剩余基逐层提升即证。a) 给出 $d=ef_0$，h) 给出深层 $U_n\simeq\mathbb Z_p^d$。由 b) 中的分次群，$U_1/U_n$ 是有限 $p$ 群，所以 $U_1$ 是秩 $d$ 的有限生成 $\mathbb Z_p$-模。其挠元恰为 $p$ 幂阶单位根，组成循环群，按 e) 及原始根的逐次取幂，其阶为 $p^s$。有限生成主理想整环模的结构定理即给出所述同构。

---
