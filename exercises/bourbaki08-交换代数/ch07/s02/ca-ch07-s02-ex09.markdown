## 题面

**第 9 题**

设 A 为整环。

**(a)** 设 $(\mathfrak{p}_i)_{1\leqslant i\leqslant m},(\mathfrak{p}_j')_{1\leqslant j\leqslant n}$ 为两个有限的可逆素理想族，且 $\mathfrak{p}_1\mathfrak{p}_2\dots \mathfrak{p}_m = \mathfrak{p}_1'\mathfrak{p}_2'\dots \mathfrak{p}_n'$。证明 $m = n$，并证明存在一个置换 $\pi$，它是 $[1,n]$ 上的置换，使得 $\mathfrak{p}_i' = \mathfrak{p}_{\pi (i)}$ 对所有 $i$（满足 $1\leqslant i\leqslant n$）成立。

**(b)** 设 $\mathfrak{p}$ 为 $\mathbf{A}$ 的素理想，且 $a$ 属于 $\mathbf{A} - \mathfrak{p}$；若 $\mathfrak{p} \subset \mathbf{A}a + \mathfrak{p}^2$，证明 $\mathfrak{p} = \mathfrak{p}(\mathbf{A}a + \mathfrak{p})$；推出若 $\mathfrak{p}$ 可逆，则 $\mathbf{A}a + \mathfrak{p} = \mathbf{A}$。

**(c)** 证明若 A 的每个理想都是 A 的素理想之积（事先不要求唯一），则 A 是 Dedekind 整环。（先证明每个可逆素理想 p 都是极大理想：考虑 $a \in A - p$，将 $Aa + p$ 和 $Aa^{2} + p$ 分解为素理想之积，并应用 (a)

在环 A/p 中证明 $Aa^{2} + p = (Aa + p)^{2}$；然后使用 (b)。再证明每个 $p \neq 0$ 的素理想都是可逆的：将含有 $b \in p$ 的主理想 Ab 分解为素理想之积，注意该积的因子都是可逆的，并应用上述结论证明 p 必等于这些因子中的一个。借助习题 8 得出结论。）

## 解答

**(a)** 互异的可逆素理想彼此不可比：若 $\mathfrak q\subsetneq\mathfrak p$，则由素性 $\mathfrak q:\mathfrak p=\mathfrak q$；而可逆性给 $\mathfrak q:\mathfrak p=\mathfrak q\mathfrak p^{-1}$，消去 $\mathfrak q$ 矛盾。现若两个非空积相等，右侧至少有一个因子包含于 $\mathfrak p_1$（因为整个积包含于素理想 $\mathfrak p_1$），故等于 $\mathfrak p_1$。消去该可逆因子，归纳即可。若某一侧为空，等于单位理想，则另一侧也必须为空。

**(b)** 对 $u\in\mathfrak p$，写 $u=ax+v$、$v\in\mathfrak p^2$。则 $ax\in\mathfrak p$ 而 $a\notin\mathfrak p$，故 $x\in\mathfrak p$。于是 $\mathfrak p\subseteq a\mathfrak p+\mathfrak p^2$，反向显然，得所需式。若 $\mathfrak p$ 可逆，消去它即得 $Aa+\mathfrak p=A$。

**(c)** 先设 $\mathfrak p$ 可逆，任取 $a\notin\mathfrak p$，记 $I=(a)+\mathfrak p$、$J=(a^2)+\mathfrak p$。将 $I,J$ 分解为素理想的积。每个因子均包含 $\mathfrak p$；其在 $A/\mathfrak p$ 中的像都是非零素理想，因为其中包含相应的非零主理想。两个积归约后都是非零主理想，因此它们的各个因子可逆（若一积可逆，每个因子可乘其余因子和该积的逆得到逆）。在 $A/\mathfrak p$ 内应用 (a) 于 $J$ 的分解和 $I^2$ 的分解，因为二者归约均为 $(\bar a^2)$，可知两边的因子逐个一致。各因子包含 $\mathfrak p$，故在 $A$ 中也一致，即 $J=I^2$。于是 $\mathfrak p\subseteq I^2\subseteq (a)+\mathfrak p^2$，由 (b) 得 $I=A$。所以任一可逆素理想均极大。

对任一非零素理想 $\mathfrak q$，取 $0\ne b\in\mathfrak q$。非零主理想 $(b)$ 分解为可逆的素理想之积，因此各因子都极大。素性使其中一个因子包含于 $\mathfrak q$，由极大性便等于 $\mathfrak q$。故所有非零素理想均可逆，习题 8 给出 Dedekind 性。

---
