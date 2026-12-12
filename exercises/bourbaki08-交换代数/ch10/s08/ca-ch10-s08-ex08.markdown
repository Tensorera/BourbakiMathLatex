## 题面

**第 8 题** ¶

设 A 为 Noether 局部环。

**a)** 设 M 与 N 为满足 $\mathrm{dpl}_{\mathrm{A}}(\mathrm{M}) < +\infty$ 与 $\operatorname{Tor}_{i}^{\mathrm{A}}(\mathrm{M}, \mathrm{N}) = 0$（对 i > 0）的 A-模。对每个整数 n 定义一个典范同构

$$
\operatorname{Ext} _ {\mathrm{A}} ^ {n} \left(\kappa_ {\mathrm{A}}, \mathrm{M} \otimes_ {\mathrm{A}} \mathrm{N}\right) \longrightarrow \bigoplus_ {p \geqslant n} \left(\operatorname{Tor} _ {p - n} ^ {\mathrm{A}} \left(\kappa_ {\Lambda}, \mathrm{M}\right) \otimes_ {k} \operatorname{Ext} _ {\mathrm{A}} ^ {p} \left(\kappa_ {\mathrm{A}}, \mathrm{N}\right)\right),
$$

并证明有 $\mathrm{di}_{\mathrm{A}}(\mathrm{M}\otimes_{\mathrm{A}}\mathrm{N})\leqslant \mathrm{di}_{\mathrm{A}}(\mathrm{N})$（借助习题 7 仿照 § 3 习题 6 的证明）。

**b)** 设 N, P 为满足 $\mathrm{di}_{\mathrm{A}}(\mathrm{P}) < +\infty$ 与 $\mathrm{Ext}_{\mathrm{A}}^{i}(\mathrm{N},\mathrm{P}) = 0$（对 i > 0）的 A-模。对每个整数 n 定义一个典范同构

$$
\operatorname{Tor} _ {n} ^ {\mathrm{A}} \left(\kappa_ {\mathrm{A}}, \operatorname{Hom} _ {\mathrm{A}} (\mathrm{N}, \mathrm{P})\right) \longrightarrow \bigoplus_ {p \geqslant n} \operatorname{Hom} _ {\kappa_ {\mathrm{A}}} \left(\operatorname{Ext} _ {\mathrm{A}} ^ {p - n} \left(\kappa_ {\mathrm{A}}, \mathrm{P}\right), \operatorname{Ext} _ {\mathrm{A}} ^ {p} \left(\kappa_ {\mathrm{A}}, \mathrm{N}\right)\right)
$$

（应用 Matlis 对偶）。

**c)** 证明：若存在一个内射维数与平坦维数都有限的 A-模 M，则 A 是 Gorenstein 环（在 a) 中取 N = A）。

**d)** 反之，若 A 是 Gorenstein 环，证明内射维数有限的模与平坦维数有限的模是一致的（借助 a) 证明平坦维数有限的模其内射维数有限，并由 Matlis 对偶得到其逆）。

**e)** 由 d) 推出下列条件等价：

**(i)** A 是 Gorenstein 环；

**(ii)** 内射维数有限的有限生成 A-模与投射维数有限的有限生成 A-模相一致；

**(iii)** 存在一个内射维数与投射维数都有限的有限生成 A-模。

## 解答

**a)** 取 $M$ 的有限平坦分解 $F$ 和 $N$ 的内射分解 $I$。总复形 $F\otimes I$ 的项由习题 7 内射，且按 Tor 假设只在总次零有上同调。负次段有限且正合，从最左的内射项逐次分裂，故零次项模掉边界仍内射。截去负次得到 $M\otimes N$ 的内射分解。若 $I$ 截止在次数 $d$，这个分解也不超过 $d$，给内射维数界。因 $F_i$ 平坦而 $k$ 有限表示，有
$\operatorname{Hom}_A(k,F_i\otimes I^j)\simeq (k\otimes_A F_i)\otimes_k\operatorname{Hom}_A(k,I^j)$；
可以用 $k$ 的有限自由表示以及平坦换基保持共同核证明。对截断前总复形求 $\operatorname{Hom}(k,-)$ 与截断后同调相同，按向量空间 Künneth 公式得题式，构造与分解选择相容。

**b)** 题中 $\operatorname{Hom}_k$ 的两个参数应交换。即第 $n$ 项为
$$
\bigoplus_{p\ge n}
\operatorname{Hom}_k\big(\operatorname{Ext}^p_A(k,N),\operatorname{Ext}^{p-n}_A(k,P)\big).
$$
原式已在 $A=k$ 为有限域、$P=k$、$N=k^{(\mathbf N)}$、$n=0$ 时失败，左侧是 $N$ 的全对偶，右侧是 $N$，两者基数不同。

取 $N$ 的内射分解 $J$ 及 $P$ 的有限内射分解 $I$。$\operatorname{Hom}^{\bullet}(J,I)$ 计算导出 Hom（$I$ 有界内射），由假设只有零次同调，且各项由习题 6 平坦。其有限正次段从右向左取核，平坦模向平坦模的满射之核平坦，故可用零次循环截断得到平坦分解。模 $k$ 后这段截断也保持同调。由命题 6(b) 的零次情形，
$$
k\otimes_A\operatorname{Hom}_A(J^p,I^q)
\simeq\operatorname{Hom}_k(\operatorname{Hom}_A(k,J^p),\operatorname{Hom}_A(k,I^q)).
$$
这个识别由取限制到 socle 给出，且与微分相容。域上 Hom 复形的同调由两边同调的同次 Hom 组成（每条总对角线有限，因为 $I$ 有界）。在总次 $-n$ 取同调，正好得到修正后的规范式。

**c)** 一般模的说法需要再假定某个 $\operatorname{Tor}_i^A(k,M)\ne0$，例如 $M$ 非零有限生成即足够。此时 a) 取 $N=A$；由 $\operatorname{id}M<\infty$，同构迫使 $\operatorname{Ext}^j_A(k,A)$ 在所有充分高次消失。局部 Noether 环的内射维数判据（也可用 §1 的 Ext 沿素链传播）给 $\operatorname{id}A<\infty$，故 Gorenstein。若无此附加条件，任意 Noether 局部整环的分式域都是平坦且内射（从非零理想到分式域的线性映射必为某分式的乘法，由 Baer 判据内射），但整环未必 Gorenstein。例如 $k[[t^3,t^4,t^5]]/(t^3)$ 的 socle 在 $t^4,t^5$ 两类上为二维，故这个一维原环非 Gorenstein。

**d)** Gorenstein 时 $A$ 的内射维数有限。对任何有限平坦维数的 $M$ 在 a) 取 $N=A$，得 $\operatorname{id}M<\infty$。反向，若 $\operatorname{id}M<\infty$，习题 5 给 $D(M)$ 平坦维数有限，继而由已证方向其内射维数有限，再用习题 5 得 $M$ 平坦维数有限。

**e)** 有限生成模在 Noether 局部环上有限平坦维数等于有限投射维数（用极小自由分解）。于是 d) 给 (i) 蕴涵 (ii)，而 (ii) 取 $A$ 给 (iii)。在 (iii) 要求模非零，此时用 c) 的有限生成版本得到 (i)。

---
