## 题面

**第 6 题** ¶

设 A 为 Noether 局部环，M 为一个具有有限投射维数的有限生成 A-模，N 为一个 A-模，使得 $\operatorname{Tor}_{i}^{\mathrm{A}}(\mathrm{M},\mathrm{N}) = 0$ （对 i > 0）。

**a)** 对每个整数 n 定义一个典范同构

$$
\operatorname{Ext} _ {\mathrm{A}} ^ {n} (\kappa_ {\mathrm{A}}, \mathrm{M} \otimes_ {\mathrm{A}} \mathrm{N}) \longrightarrow \bigoplus_ {p \geqslant n} \operatorname{Tor} _ {p - n} ^ {\mathrm{A}} (\kappa_ {\mathrm{A}}, \mathrm{M}) \otimes_ {k} \operatorname{Ext} _ {\mathrm{A}} ^ {p} (\kappa_ {\mathrm{A}}, \mathrm{N}),
$$

并证明有 $\mathrm{di}_{\mathrm{A}}(\mathrm{M}\otimes_{\mathrm{A}}\mathrm{N})\leqslant \mathrm{di}_{\mathrm{A}}(\mathrm{N})$。

（设 (P,p) 为 M 的一个有限自由分解，(I,e) 为 N 的一个内射分解，并设 C 为复形 $P \otimes_A I$ 。证明复形

$$
0 \to \mathrm{C} ^ {0} / \mathrm{B} ^ {0} (\mathrm{C}) \to \mathrm{C} ^ {1} \to \mathrm{C} ^ {2} \to \dots
$$

定义 $M \otimes_A N$ 的一个内射分解。）

**b)** 证明不等式 $\mathrm{prof}_{\mathrm{A}}(\mathrm{N}) = \mathrm{dp}_{\mathrm{A}}(\mathrm{M}) + \mathrm{prof}(\mathrm{M} \otimes_{\mathrm{A}} \mathrm{N})$ 。由此导出 Auslander-Buchsbaum 定理的另一个证明。

**c)** 进而假设 N 具有有限投射维数。证明等式 $\mathrm{dp}_{\mathrm{A}}(\mathrm{M}\otimes_{\mathrm{A}}\mathrm{N})=\mathrm{dp}_{\mathrm{A}}(\mathrm{M})+\mathrm{dp}_{\mathrm{A}}(\mathrm{N})$ 。

**d)** 假设 A 是 Gorenstein 环，并用 d 表示它的维数。设 n 为整数；证明 $\kappa_{A}$ -向量空间 $\operatorname{Ext}_{\mathrm{A}}^{n}(\mathbf{k}_{\mathrm{A}},\mathrm{M})$ 、$\operatorname{Tor}_{d-n}^{\mathrm{A}}(\mathbf{k}_{\mathrm{A}},\mathrm{M})$ 与 $\operatorname{Ext}_{\mathrm{A}}^{d-n}(\mathrm{M},\mathbf{k}_{\mathrm{A}})$ 具有相同的维数。

## 解答

**a)** 取有限秩自由分解 $P$ 和内射分解 $I$，以 $P_i$ 为上同调次数 $-i$。总复形 $C=P\otimes I$ 各项内射，且只在次数零有上同调，这是因为它计算导出张量而高次 Tor 消失。它有有限的负次段，该段逐步分裂：最左注入的内射模先分裂，再归纳其余负次。故 $C^0/B^0(C)$ 内射，截断即所求内射分解。若 $\operatorname{id}N$ 有限，取 $I$ 在该次数截止，得到题中内射维数上界。

$\operatorname{Hom}_A(k,C)$ 可自然识别为 $(k\otimes_A P)\otimes_k\operatorname{Hom}_A(k,I)$，因为 $P$ 各项有限自由。由分裂截断，它的上同调计算 $\operatorname{Ext}(k,M\otimes N)$；向量空间 Künneth 同构给题述直和。两边是分解同伦等价下的自然构造，故同构与分解选择无关。

**b)** 若 $p=\operatorname{pd}M$，则 $\operatorname{Tor}_p(k,M)\ne0$。所以 a) 中出现的最低总次数是 $\operatorname{prof}N-p$；这就是 $\operatorname{prof}(M\otimes N)$。若一边深度无穷，a) 使另一边也无穷。置 $N=A$，就得到 Auslander–Buchsbaum 公式。

**c)** 在 $N$ 也非零有限生成时，两个极小有限自由分解的张量在 Tor 消失的假设下就是极小自由分解，末项次数为两长度之和，得到等式。对任意 $N$ 的字面断言不成立。取 DVR $A=k[[t]]$，$M=A/(t)$，$N=A\oplus A[1/t]$。$N$ 平坦，且 $A[1/t]$ 作为沿乘 $t$ 的可数自由直极限有长一的望远镜分解。它非投射（若在局部环上自由，$t$ 不可能在非零自由模上满射），故 $N$ 投射维数一。实际 $M\otimes N=M$ 的投射维数仍为一。

**d)** 对 Gorenstein 局部环，$\operatorname{Ext}_A^j(k,A)$ 只在 $j=d$ 出现且等于 $k$。在 a) 取 $N=A$，只剩所求 Tor。再对 $k\otimes P$ 取向量空间对偶，得到最后一个 Ext，维数相同。

---
