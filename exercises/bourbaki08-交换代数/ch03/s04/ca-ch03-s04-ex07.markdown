## 题面

**第 7 题** ¶

(a) 设 A 为交换环，m 为 A 的理想，且 A 关于 m-进拓扑是 Hausdorff 且完备的，$m/m^{2}$ 是有限生成 A-模。证明 $A' = A\{X_{1}, \ldots, X_{r}\}$ 上的拓扑是 $m'$-进拓扑，其中 $m' = mA'$，且 $m'/m'^{2}$ 是有限生成的 $(A'/m')$-模（使用第 2 节，第 11 节，命题 14）。特别地，若 A 是 Noether 环，则 $A'$ 也是 Noether 环。

**(b)** 设 A 为交换 Noether 环，m 为 A 的理想，且 A 关于 m-进拓扑是 Hausdorff 且完备的。令 $u: A \rightarrow B$ 为从 A 到 Hausdorff 交换拓扑环 B 的连续同态，使 B 成为 A-代数。证明下列条件等价：

(α) B 是 Noether 环，其拓扑是 mB-进拓扑，B 是完备的，且 B/mB 是 A/m 上的有限生成代数。

(β) B 作为拓扑 A-代数同构于 $\lim B_{n}$，其中 $(\mathrm{B}_{n})_{n\geqslant1}$ 是离散 A-代数的逆系统，满足当 $\phi_{nm}:B_{m}\to B_{n}$ 时映射 $m\geqslant n$ 是满射，$\phi_{nm}$ 的核为 $m^{n+1}B_{m}$，且 $B_{1}$ 是 A/m 上的有限生成代数。

($(\gamma)$) B 作为拓扑 A-代数同构于形如 $\mathbf{A}\{\mathbf{X}_1,\dots ,\mathbf{X}_r\}$ 的代数对一个闭理想的商。

（为证明 $(\beta)$ 蕴含 $(\gamma)$，使用第 2 节，第 11 节，命题 14 以及第 2 节，第 8 节，定理 1。）

## 解答

**(a)** 受限级数环 $A'$ 是 $(A/\mathfrak m^j)[X_1,\ldots,X_r]$ 的逆极限，因为每个开商中只有有限系数非零，而系数在 $A$ 中由完备性恢复。记 $U_j$ 为对应投影的核，$U_0=A'$。选 $\mathfrak m/\mathfrak m^2$ 的有限组提升 $a_1,\ldots,a_s$。伴随分次环为 $(\operatorname{gr}_{\mathfrak m}A)[X_1,\ldots,X_r]$，各变量在这个滤过下为零次，而一次部分由 $a_i$ 的类生成。对任一 $x\in U_j$，逐阶用固定的有限组 $a_i$ 的 $j$ 重乘积修正其所在层：第 $k$ 层的修正系数取在 $U_{k-j}$，因此可将每一系数的修正求和。由完备分离性得到 $U_j=(a_1,\ldots,a_s)^jA'$。特别 $U_1=\mathfrak m A'=\mathfrak m'$，且一次商有限生成，滤过就是 $\mathfrak m'$-进。若 $A$ Noether，则上述分次环也 Noether，再由 §2 命题 12 的推论得到 $A'$ Noether。

**(b)** 原英文本的 $(\beta)$ 同时把第一项写为 $B_1$、把核写为 $\mathfrak m^{n+1}B_m$。按字面它不等价：$B_1$ 被 $\mathfrak m$ 零化，所以对任一 $m>1$ 有 $\mathfrak m B_m\subseteq\ker\phi_{1m}=\mathfrak m^2B_m$，于是所有正幂相等。再用 $B_{m+1}\to B_m$ 的核公式可见 $\mathfrak m$ 零化每个 $B_m$，故也零化极限；而 $B=A=\mathbb Z_p$ 满足 $(\alpha)$ 和 $(\gamma)$，却不被 $(p)$ 零化。正确版本从 $n=0$ 编号且要求 $B_0$ 为有限生成 $A/\mathfrak m$ 代数；等价地可保留 $n=1$ 起始并把指数改为 $n$。以下用前一记号。

$(\alpha)$ 给出正确的 $(\beta)$，取 $B_n=B/\mathfrak m^{n+1}B$。反过来，在极限 $B$ 记 $U_j=\ker(B\to B_{j-1})$。各投影满射（逐层提升），且 $U_iU_j\subseteq U_{i+j}$，因为可逐层用题定核公式验证。次数 $j$ 的商 $U_j/U_{j+1}$ 是 $B_j\to B_{j-1}$ 的核，由 $\mathfrak m$ 的有限组生成元的 $j$ 重乘积生成，系数可从 $B_j$ 提升。因此如 (a) 逐层修正给 $U_j=\mathfrak m^jB$。从 $B_0$ 取有限组生成元并提升为 $b_i\in B$。代入 $X_i\mapsto b_i$ 给连续同态 $A\{X_1,\ldots,X_r\}\to B$。它在零次分次上满射，且高次分次的生成元为 $\mathfrak m$ 生成元的乘积，故在所有分次上满射。由逐层提升和源的完备性，每个 $U_j$ 元都有同阶原像，所以同态既满又开，核闭，得到 $(\gamma)$。

最后 $(\gamma)$ 中的受限级数环由 (a) 是完备 Noether 的 $\mathfrak m$-进环。闭理想商仍完备分离（亦为该环的有限模），其拓扑仍是扩张理想的进拓扑，且模 $\mathfrak m$ 是 $(A/\mathfrak m)[X]$ 的商。这正是 $(\alpha)$。

---
