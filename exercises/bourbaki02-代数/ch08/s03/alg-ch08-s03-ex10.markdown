## 题面

设 $\rho : \mathrm{A} \to \mathrm{B}$ 是一个环同态，用它把 B 看作一个右 A-模。假设左 B-模 $\operatorname{Hom}_{\mathrm{A}}(\mathrm{B}, \mathrm{A})$ 同构于 $\mathrm{B}_s$ 。

a) 设 M 是一个 B-模，$\varphi : \mathrm{B}_s \to \mathrm{Hom}_{\mathrm{A}}(\mathrm{B}, \mathrm{A})$ 是一个同构。证明映射 $u \mapsto \varphi(1) \circ u$（从 $\mathrm{Hom}_{\mathrm{B}}(\mathrm{M}, \mathrm{B})$ 到 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{M}, \mathrm{A})$）是双射。

b) 此外，设 A-模 B 是有限生成的。环 B 自内射（习题 8）当且仅当 A 也如此。

c) 设 G 是一个有限群。证明：当把 B 取作赋有这样环结构的 A-模 A[G]——其中 $(ae_{g})(a^{\prime}e_{g^{\prime}})=aa^{\prime}e_{gg^{\prime}}$（对 A 中 $a,a^{\prime}$ 与 G 中 $g,g^{\prime}$）——时，上述条件满足。特别地，若 K 是交换域，则代数 K[G] 是自内射的。

## 解答

**a)** 以下按题面的左 $B$-模公式，$B$ 在 $\operatorname{Hom}_A(B,A)$ 中须视为左 $A$-模，用 $(b\cdot f)(x)=f(xb)$ 给左 $B$ 作用。若按题首“右 $A$-模”使用右模，则须同时将此问中的各模改为右模、将 $x b$ 改为 $b x$。这是因为右乘 $b$ 一般不是右 $A$-线性的。

在左模约定下，置 $\theta=\varphi(1)$，于是 $\varphi(b)(x)=\theta(xb)$。给定 $h\in\operatorname{Hom}_A(M,A)$，把 $m$ 送到函数 $x\mapsto h(xm)$，得到 $B$-线性映射 $M\to\operatorname{Hom}_A(B,A)$。与 $\varphi^{-1}$ 复合得到 $u:M\to B$，且在 $x=1$ 处求值得 $\theta(u(m))=h(m)$。反之，由 $B$-线性有 $\varphi(u(m))(x)=\theta(u(xm))$，所以此构造恰是所求映射的逆。

**b)** 只有有限生成性，即使将左右模约定修好，原命题仍不成立。令 $C=k[X,Y]/(X,Y)^2$、$A=k\times C$、$B=k$，令 $\rho$ 为投影。$B$ 是有限生成的左、右 $A$-模，且 $\operatorname{Hom}_A(B,A)\simeq B$（在其中的 $1$ 处求值，像恰是直积的第一个因子），$B$ 自内射。但 $A$ 的由 $C$ 因子给出的简单模，其对偶是 $C$ 中二维的根 $(X,Y)$，不是简单模，所以 $A$ 不自内射。c) 中的双侧自由性和系数投影则能给出双向推论，见下。

**c)** 对有限群 $G$，$B=A[G]$ 在两侧都是有限自由 $A$-模。记 $\theta:B\to A$ 为取单位元系数，它是 $A$-双线性的，且限制至 $A$ 为恒等。在左模约定下，$b\mapsto[x\mapsto\theta(xb)]$ 为左 $B$-模同态，并为双射：在 $e_h$ 处的值恰是 $b$ 的 $h^{-1}$ 系数，可任意指定。右模约定下用 $\theta(bx)$ 给出对偶结论。故 a) 的同构在两侧成立。

若 $A$ 自内射，$B$ 两侧正则模有有限长度（它们的子模亦为有限自由 $A$-模的子模）。习题 8 给出对偶在有限生成 $A$-模上正合，a) 的自然同构将这条性质传给两侧的有限生成 $B$-模，因为它们限制到 $A$ 后仍有限生成。对于两侧正则模有限长度的环，若两侧对偶都正合，则有限生成模自反：取其有限自由表示，连续作两次对偶仍为正合表示，在自由模上的求值同构自然地诱导到余核。由习题 8 的 (i)，$B$ 自内射。

反过来若 $B$ 自内射，由 §1 习题 4 的自由扩张降阶及其右侧对偶，$A$ 左、右阿廷，故两侧正则模有限长度。给定左 $A$-子模 $N\subset M$ 和 $h:N\to A$，自由性使 $B\otimes_A N\subset B\otimes_A M$。先将 $b\otimes n\mapsto b\,h(n)$ 视为到 $B$ 的左 $B$-模同态，由 $B$ 的对偶正合性延拓到 $B\otimes_A M$（此处只须考虑有限生成 $M$）。再限制到 $1\otimes M$，并复合 $\theta$，即延拓 $h$。右模同理。所以 $A$ 的两侧对偶也正合，按前述论证 $A$ 自内射。特别地，$A=K$ 为交换域时自动满足这些条件，故 $K[G]$ 自内射。

---
