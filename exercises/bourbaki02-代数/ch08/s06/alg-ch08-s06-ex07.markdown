## 题面

保留前面的假设。此外，设给定了

- 一个 A-模 $\mathrm{G}(\mathbf{N})$（对每个 B-模 $\mathbf{N}$），

- 一个 A-线性同态 $\mathrm{G}(v):\mathrm{G}(\mathrm{N})\to \mathrm{G}(\mathrm{N}^{\prime})$（对每个 B-模同态 $v:\mathrm{N}\rightarrow \mathrm{N}^{\prime}$），

- 对每个 A-模 M，一个同构 $\alpha_{\mathrm{M}}: \mathrm{M} \to \mathrm{G}(\mathrm{F}(\mathrm{M}))$，以及

- 一个同构 $\beta_{\mathrm{N}}: \mathrm{N} \to \mathrm{F}(\mathrm{G}(\mathrm{N}))$（对每个 B-模 $\mathrm{N}$）。

设构造 G 具有与上面 (i)–(iii) 类似的性质，并且对每个 A-模同态 $u: M \to M'$，我们有 $\mathrm{G}(\mathrm{F}(u)) \circ \alpha_{\mathrm{M}} = \alpha_{\mathrm{M}'} \circ u$，而对每个 B-模同态 $v: N \to N'$，我们有 $\mathrm{F}(\mathrm{G}(v)) \circ \beta_{\mathrm{N}} = \beta_{\mathrm{N}'} \circ v$。

a) 设 M 与 $M'$ 是 A-模；证明同态 $u \mapsto \mathrm{F}(u)$ 是从 $\operatorname{Hom}_{\mathrm{A}}(\mathrm{M}, \mathrm{M}')$ 到 $\operatorname{Hom}_{\mathrm{B}}(\mathrm{F}(\mathrm{M}), \mathrm{F}(\mathrm{M}'))$ 的同构。

b) 设 $f \in \operatorname{Hom}_{\mathrm{A}}(\mathrm{M}, \mathrm{M}')$；则 $\mathrm{F}(f)$ 是单射（相应地，满射）当且仅当 f 是（注意 f 是单射当且仅当对每个 A-模 E 与每个非零同态 $g : E \to M$，我们有 $f \circ g \neq 0$）。

c) 设 $0 \to M' \xrightarrow{i} M \xrightarrow{p} M'' \to 0$ 是 A-模的一个正合列；证明序列 $0 \to \mathrm{F}(\mathrm{M}') \xrightarrow{\mathrm{F}(i)} \mathrm{F}(\mathrm{M}) \xrightarrow{\mathrm{F}(p)} \mathrm{F}(\mathrm{M}'') \to 0$ 是正合的。

d) 设 $(\mathrm{M}_{\alpha})_{\alpha\in\mathrm{I}}$ 是 A-模的一个族，M 是它们的直和。构造从 $\oplus\mathrm{F}(\mathrm{M}_{\alpha})$ 到 $\mathrm{F}(\mathrm{M})$ 的一个典范同构。

e) 设 M 是一个 A-模。证明 $F(M)$ 是投射的（相应地，是生成模；相应地，是有限生成的）当且仅当 M 亦然（利用 VIII, 第 92 页的习题 9）。

$f$ ) 证明 (B,A)-双模 $\mathrm{F(A_s)}$ 是可逆的，且 (A,B)-双模 $\mathrm{G(B_s)}$ 是它的一个逆。

$g)$ 证明对每个 A-模 M，同态 $\theta_{\mathrm{M}}: \mathrm{F}(\mathrm{A}_s) \otimes_{\mathrm{A}} \mathrm{M} \to \mathrm{F}(\mathrm{M})$（习题 5, $b)$ 中定义的）是双射（利用 $c$ ) 与 $d)$，通过考虑一个正合列 $\mathrm{A}^{(\mathrm{J})} \to \mathrm{A}^{(\mathrm{I})} \to \mathrm{M} \to 0$）。

## 解答

**a)** $\alpha,\beta$ 的自然性分别说明 $F,G$ 忠实。给定 $v:F(M)\to F(M')$，令 $u=\alpha_{M'}^{-1}G(v)\alpha_M$。自然性使 $G(F(u))=G(v)$，由 $G$ 忠实得 $F(u)=v$。再由加性可知这给出加群同构。

**b)** $F$ 充分忠实，且每个 $B$-模 $N$ 同构于 $F(G(N))$。任意从 $B$-模出发测试单态的两个映射，在这样的同构下由 a) 提升为 $A$-模映射，因此复合后的相等具有完全相同的判据，单态被保存及反映。同样对任意靶测试右消去，得到满态被保存及反映。模范畴中的单态和满态分别为单射和满射。

**c)** $i$ 是 $p$ 的核，$p$ 是 $i$ 的余核。通过 a) 的 Hom 双射及本质满性，任意测试核和余核的映射及其唯一分解在 $F$ 下对应，故 $F(i)$、$F(p)$ 仍互为核及余核。$F$ 将零对象送到零对象，因为其恒等映射为零映射并由加性保持。所以所得列正合。

**d)** 定义 $j:\bigoplus_\alpha F(M_\alpha)\to F(M)$，在第 $\alpha$ 分量为 $F(i_\alpha)$。给定一族从 $F(M_\alpha)$ 到 $N$ 的映射，借助 $N\simeq F(G(N))$ 和 a) 转为一族从 $M_\alpha$ 到 $G(N)$ 的映射。原直和的泛性质给出唯一共同延拓，再转回即证 $F(M)$ 满足相同泛性质。故 $j$ 为同构。

**e)** 投射性由相对于满态的提升性质刻画， 由 a)、b) 及本质满性双向保持。生成性可由每个模是其某个直和的商来刻画，由 b)、d) 双向保持。有限生成性则用习题 10 的判据：从任何生成模的某个有限直和有到该模的满射。诸操作均已证明双向保持，故结论成立。

**g)** 对 $M=A_s$，$\theta_M:P\otimes_A A\to P$ 就是右作用同构，由定义 $h_a=\rho_a$ 可见。由 d) 及张量积保持直和，$\theta_M$ 对任意自由模也是同构。取自由表式 $A^{(J)}\to A^{(I)}\to M\to0$，在上方用右正合张量函子，在下方用 c) 的正合 $F$。由习题 6 的自然性得到交换图，前两条竖映射已是同构，取余核得 $\theta_M$ 是同构。

**f)** 令 $Q=G(B_s)$，用 g) 得 $P\otimes_A Q\simeq F(G(B_s))\simeq B_s$。这个同构保持右 $B$-作用，因为 $\theta$、$\beta$ 对 $B_s$ 的每个右乘映射自然，且这些映射正定义 $Q$ 及其像的右作用。交换 $F,G$ 得 $Q\otimes_B P\simeq A$，也保持右作用。因此 $P,Q$ 是互逆双模。

---
