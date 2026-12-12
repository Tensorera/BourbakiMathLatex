## 题面

**第 5 题** ¶

设 A 是整环，B ⊃ A 是 A 的分式域 K 的子环；设 A 在 B 中整闭，且 B 包含元素 t，使 B 是有限生成 A[t]-模。

**(a)** 设 F 是一个 $\neq 0$ 的多项式，属于 A[X]，使 $F(t)$ 属于导子 $\mathfrak{f}$（B 相对于 A[t] 的）；证明：若 $c$ 是 F 的首项系数，则 $c$ 属于 $\mathfrak{f}$ 的根。（通过考虑环 A[ $c^{-1}$ ] 与 B[ $c^{-1}$ ]，化归为证明：当 $c = 1$ 时必有 B = A[t]。另一方面，可设 F(t) $\neq 0$，否则 $t \in \mathbf{A}$。对每个 $x \in \mathbf{B}$，由假设

$$
x \mathrm{F} (t) = \mathrm{F} (t) \mathrm{Q} (t) + \mathrm{R} (t)
$$

其中 Q 与 R 是 A[X] 中的多项式，且 $\deg(\mathrm{R}) < \deg(\mathrm{F})$；只需考虑 $\mathrm{R}(t) \neq 0$ 的情形；若 $y = \mathrm{R}(t)(\mathrm{F}(t))^{-1} = x - \mathrm{Q}(t)$，证明 t 在 $A[y^{-1}]$ 上整，并由此推出 y 在 A 上整。）

**(b)** 再设 A 是 Noether 的；设 q 是属于 $\operatorname{Ass}(B/\mathfrak{f})$ 的 B 的素理想。证明：若 $\omega$ 是从 B 到 $B/q$ 的分式域的典范同态，则 $\omega(t)$ 在 $\mathbf{A}/(\mathfrak{q} \cap \mathbf{A})$ 的分式域上是超越的。（若 $p = q \cap A[t]$，则存在元素 $y \in B$，使 q 是由那些 $z \in B$（满足 $zy \in \mathfrak{f}$）组成之集；证明 p 是 $B' = A[t] + By$ 相对于 A[t] 的导子。然后利用 (a) 以反证法论证。）

**(c)** 设 A 是 Noether 的。设 n 是 B 的一个极大理想，$p = A \cap n$。证明：若 $A_{p} \neq B_{n}$，则存在 B 的素理想，它含于 n、异于 n 且包含 p。（设 $\mathfrak{f}$ 是 B 相对于 A[t] 的导子。先设 $n \supset \mathfrak{f}$；在 B 的含于 n 且包含 $\mathfrak{f}$ 的素理想所成之集中考虑一个极小元 q；考虑 A 在 B/q 中的典范像，并利用 (b) 与习题 4。若 $n \not\supset \mathfrak{f}$，则局部环 B\_n 等于局部环 A[t]\_\{n\_1\}，其中 n\_1 = n ∩ A[t]（§ 1 习题 16）。若 t ∈ A\_p，证明 A\_p = B\_n。反之，若 A\_p ≠ B\_n，则由 § 2 习题 14 (c) 推出 pA\_p[t] 是 A\_p[t] 的一个非极大素理想，并断定 pB\_n 是 B\_n 的异于 nB\_n 的素理想。）

## 解答

**(a)** 记 $R=A[t]$。由于 $B$ 是有限 $R$-模，$B/R$ 的零化子即导子在局部化时与之交换。$A$ 在 $B$ 中相对整闭的性质也在局部化时保持（清分母可使某个局部化分母乘待检验整元后整于 $A$）。所以倒置 $c$ 后可把 $F$ 取成首一；若此时证明导子为单位理想，原导子就包含某个 $c$ 的幂。

现在 $F$ 首一。若 $F(t)=0$，则由相对整闭性 $t\in A$，而 $B$ 整于 $A$，故 $B=A$。否则对任意 $x\in B$，由导子性质 $xF(t)\in R$，首一除法写成 $F(t)Q(t)+R_0(t)$，其中 $\deg R_0<\deg F$。若 $R_0(t)=0$ 则 $x\in A[t]$。否则令 $y=x-Q(t)=R_0(t)/F(t)$。由于 $F(T)-y^{-1}R_0(T)$ 首一且零化 $t$，$t$ 整于 $A[y^{-1}]$。又 $y$ 整于 $A[t]$，由传递性 $y$ 整于 $A[y^{-1}]$。将其首一方程乘以足够高的 $y$ 幂，清去各系数中的负幂，其首项仍严格高于其他项。这是 $y$ 在 $A$ 上的首一方程。故 $y\in A$，从而 $x\in A[t]$，所证结论成立。

**(b)** 取 $y\in B$ 使 $\mathfrak q=(\mathfrak f:_B y)$（伴随素理想的定义）。$B'=R+By$ 是 $B$ 的子环，是有限 $R$-模，且 $A$ 在其中整闭。某个 $a\in R$ 属于 $B'/R$ 的导子当且仅当 $ayB\subset R$，即 $ay\in\mathfrak f$。故导子就是 $\mathfrak q\cap R$。若 $t$ 的像在 $\operatorname{Frac}(A/(\mathfrak q\cap A))$ 上代数，清分母可取 $F\in A[T]$，使 $F(t)\in\mathfrak q\cap R$，且 $F$ 的首项系数不在 $\mathfrak q\cap A$。对 $B'/R$ 应用 (a)，该首项系数却属于 $\sqrt{\mathfrak q\cap R}=\mathfrak q\cap R$，矛盾。

**(c)** 若 $\mathfrak f\subseteq\mathfrak n$，在其中取一个 $\mathfrak f$ 之上的极小素理想 $\mathfrak q$。因 $B$ Noether，$\mathfrak q\in\operatorname{Ass}_B(B/\mathfrak f)$。由 (b)，$B/\mathfrak q$ 整于其子环 $(A/(\mathfrak q\cap A))[\bar t]$，其中 $\bar t$ 超越。对 $\mathfrak n/\mathfrak q$ 用习题 4，可得它下方真小的素理想，且含 $A$ 在该商中的相应 $\mathfrak p$ 的像；收缩回 $B$ 即得。

若 $\mathfrak f\nsubseteq\mathfrak n$，由 §1 习题 16 有 $B_{\mathfrak n}=A[t]_{\mathfrak n\cap A[t]}$。若 $t\in A_{\mathfrak p}$，则 $A_{\mathfrak p}[t]=A_{\mathfrak p}$，此同构给出 $B_{\mathfrak n}=A_{\mathfrak p}$。否则 $t\notin A_{\mathfrak p}$；同时 $t^{-1}\notin A_{\mathfrak p}$：若其为单位，$t$ 已在其中，若在其极大理想内，它在 $B_{\mathfrak n}$ 中又因逆元 $t$ 存在而可逆，矛盾。因 $A_{\mathfrak p}$ 在 $A_{\mathfrak p}[t]$ 中相对整闭，§2 习题 14 (c) 给出 $\mathfrak p A_{\mathfrak p}[t]$ 是非极大素理想。它包含于 $\mathfrak n\cap A_{\mathfrak p}[t]$，后者是极大理想（$\mathfrak n$ 在整扩张上方）。于是把这个严格包含局部化到 $B_{\mathfrak n}$，再收缩到 $B$ 即得所求素理想。

---
