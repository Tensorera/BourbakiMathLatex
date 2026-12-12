## 题面

**第 10 题**

设 A 为 Noether 环。设 I 为一个有界内射 A-复形，其同调为有限型的；对每个 A-复形 C，用 D(C) 表示复形 Homgr $_{A}$ (C,I)。

**a)** 证明下列条件等价：

**(i)** 对每个有限生成的 A-模 M，复形的典范态射 $\boldsymbol{\alpha}_{\mathrm{M}}:\mathrm{M}\to\mathbf{D}(\mathbf{D}(\mathrm{M}))$（第 5 节）是拟同构；

**(ii)** 对每个同调为有限型的有界 A-复形 C，态射 $\alpha_{\mathrm{C}}: \mathrm{C} \to \mathbf{D}(\mathbf{D}(\mathrm{C}))$（见该处）是拟同构；

**(iii)** 典范态射 $\alpha_{\mathrm{A}}:\mathrm{A}\to \mathrm{Homgr}_{\mathrm{A}}(\mathrm{I},\mathrm{I})$ 是拟同构。

（仿照定理 1 的证明。）

若复形 I 有界、内射，H(I) 有限生成，且满足上述等价条件，我们就说复形 I 是对偶化的。

**b)** 若 A 具有对偶化模 $\Omega$，则 $\Omega$ 的任一有限长度的内射分解 (I, δ) 都定义一个对偶化复形（见该处）。

**c)** 设 B 为一个作为有限生成 A-模的 A-代数，I 为一个 A-模的对偶化复形；证明 B-模复形 $\mathrm{Homgr}_{\mathrm{A}}(\mathrm{B},\mathrm{I})$ 是对偶化的。因此，有限维 Gorenstein 环的每个商环都具有对偶化复形。

**d)** 设 I 为有界内射 A-复形。为使 I 是对偶化的，必须且只需对 A 的每个极大理想 m，$A_{m}$-模复形 $I_{m}$ 都是对偶化的。

**e)** 设 I 为对偶化 A-复形，P 为秩 1 的投射 A-模，n 为整数。复形 $1 \otimes_{\mathrm{A}} \mathrm{P}(n)$ 是对偶化的。

**f)** 设 I, J 为同调有限型的有界内射 A-复形，$u: I \rightarrow J$ 为拟同构；为使 J 是对偶化的，必须且只需 I 是对偶化的。

## 解答

**a)** 记 $D=\operatorname{RHom}_A(-,I)$；有界内射表示使它可由题给逐项 Hom 计算。它保持有界有限同调范畴：先对单个有限模用有限秩自由分解和 $H(I)$ 有限性，再用逐同调截断。$(ii)\Rightarrow(i)\Rightarrow(iii)$ 直接。假设 (iii)，则双对偶映射对每个有限自由模为拟同构。因 $I$ 集中于一个固定区间，对任一模 $M$，$D(D(M))$ 的非零次数也属于一个与 $M$ 无关的固定区间。取有限秩自由模满射 $F\to M$，核 $N$ 仍有限。用 $0\to N\to F\to M\to0$ 的复形及其双对偶作映射锥，得
$$
\operatorname{Cone}(\alpha_M)\simeq \operatorname{Cone}(\alpha_N)[1].
$$
这也可用双对偶映射的两条短正合序列对 Hom 与同调取长列得到。反复取自由上合，锥的同调可移到统一界之外，故全为零。得 (i)。有限个同调截断短三角从 (i) 给 (ii)。

**b)** 对偶化模满足 $\operatorname{End}_A(\Omega)=A$、$\operatorname{Ext}^{>0}_A(\Omega,\Omega)=0$；其有限内射分解因而满足 (iii)。在非局部情形可在各极大理想处验证这些等式。

**c)** 令 $J=\operatorname{Hom}_A(B,I)$。余诱导把内射 $A$-模送到内射 $B$-模，所以 $J$ 是有界内射复形。它的同调有限，由 a) 关于 $D$ 的有限性结论可得。对每个有限 $B$-模 $M$ 及第二次对偶，余诱导伴随给 $\operatorname{Hom}_B(-,J)\simeq\operatorname{Hom}_A(-,I)$，同构保持规范双对偶映射，故 $J$ 满足 a)(i)。若 $A$ 是有限维 Gorenstein 环，则 $A$ 本身为对偶化模且有有限内射维数，应用 b) 和刚证结论即可。

**d)** 有 $H(I)$ 有限生成时该局部判据成立。确实，在 Noether 环上内射模局部化仍内射，对有界有限同调复形的导出 Hom 可用有限秩自由分解逐项局部化，故 a)(iii) 的映射可在所有极大理想处检验。若题文的「有界内射」未包含 $H(I)$ 有限这一要求，则仅由所有极大素处的条件不够。取 $A=\mathbf Z$，在 $\mathbf Q$ 中取由所有 $1/p$（$p$ 为素数）生成的群 $M$。对每个 $p$，$M_{(p)}=p^{-1}\mathbf Z_{(p)}$ 是秩一自由模，但 $M$ 不有限生成。$\mathbf Z$ 的全局维数为 $1$，故可取 $M$ 的有界内射分解为 $I$。每个 $I_{(p)}$ 都是对偶化复形，$I$ 却没有有限生成的零次同调。

**e)** 张量秩一投射模保持内射，因为它是有限自由模的直和因子。$H(I\otimes P(n))$ 有限。局部化后 $P$ 自由秩一，两边在 Hom 中的同一个移位抵消，故由 d) 得结论。

**f)** 拟同构在导出范畴中可逆，且规范倍乘 $A\to\operatorname{RHom}_A(I,I)$ 与该同构相容。用 (iii) 即得。

---
