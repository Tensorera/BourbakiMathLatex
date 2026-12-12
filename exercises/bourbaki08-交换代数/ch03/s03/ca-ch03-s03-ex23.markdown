## 题面

**第 23 题** ¶

(a) 设 A 为交换 Noether 环，m 为 A 的理想。令 P\{M\} 表示如下性质：M 是 A-模，且 M 的每个有限生成子模都被 m 的某个幂湮灭。

证明习题 22 的条件 $(\alpha)$、$(\beta)$ 和 $(\gamma)$ 得到满足。（为证明 $(\gamma)$，将其化约到 M 有限生成的情形；对于所有 $a \in \mathfrak{m}$，由假设存在 $k > 0$ 使 $a^k\mathrm{N} = 0$；使用如下事实：存在 $r > 0$ 使 $\operatorname{Ker}(a_{\mathbf{M}}^r) \cap \operatorname{Im}(a_{\mathbf{M}}^r) = 0$（代数，第 VIII 章，第 2 节，第 2 节，引理 2）。）

**(b)** 证明若 M 是有限生成 A-模，则拓扑 $\mathcal{T}_{P}(\mathbf{M})$ 与 m-进拓扑相同。给出一个 A-模 M 的例子，使 $\mathcal{T}_{P}(\mathbf{M})$ 严格细于 m-进拓扑（参见习题 11）。~

**(c)** 证明 (a) 的结论不能推广到 A 是非交换左 Noether 环且 m 是 A 的双边理想的情形（考察交换域上二阶下三角矩阵环）。

## 解答

**(a)** 子模与有限直和的封闭性直接由定义。设 $N\subseteq M$ 满足 $(\gamma)$ 的交条件且有性质 $P$。对任一有限生成子模 $L\subseteq M$，$N\cap L$ 是 $L$ 的本质子模（与其任一非零子模相交非零），且因 Noether 性有限生成，故被某个 $\mathfrak m$ 幂零化。对 $a\in\mathfrak m$，取足够大的 $r$ 使 $a^r$ 零化 $N\cap L$，并使 $\ker(a^r:L\to L)$ 已稳定。此时 $\ker a^r\cap\operatorname{Im}a^r=0$，因为 $a^{2r}x=0$ 蕴含 $a^r x=0$。本质性遂迫使 $\operatorname{Im}a^r=0$。对 $\mathfrak m$ 的有限个生成元分别这样做，再由交换性，一个足够大的 $\mathfrak m$ 幂零化 $L$，故 $M$ 有 $P$。

**(b)** 若 $M$ 有限生成，每个商也有限生成，故商有 $P$ 当且仅当被某个 $\mathfrak m^k$ 零化，亦即定义子模包含 $\mathfrak m^k M$。一般取 $A=\mathbb Z,\mathfrak m=(p)$、$M=\bigoplus_{n\ge1}\mathbb Ze_n$，及 $U=\bigoplus_{n\ge1}p^n\mathbb Ze_n$。$M/U$ 的每个有限生成子模仅涉及有限个坐标，故被某个 $p$ 幂零化。因此 $U$ 为 $T_P$-开；但它不包含任何 $p^k M$。每个 $p^kM$ 总是 $T_P$-开，于是严格较细。

**(c)** 取下三角矩阵环 $A$ 作用于自然左模 $M=k^2$。$N=ke_2$ 本质，因为含第一坐标非零的向量的任一子模乘以 $E_{21}$ 得到非零的 $e_2$ 倍数。取 $\mathfrak m=A E_{11} A$，即右下角为零的下三角矩阵理想。它零化 $N$，却有 $\mathfrak m^2=\mathfrak m$ 且 $\mathfrak m M=M$，由 $E_{11},E_{21}$ 可见。故 $N$ 有 $P$ 而 $M$ 无 $P$，违反 $(\gamma)$。

---
