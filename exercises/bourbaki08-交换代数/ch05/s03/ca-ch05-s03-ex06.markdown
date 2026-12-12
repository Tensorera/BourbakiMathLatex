## 题面

**第 6 题**

若整环 A 是 Noether 的，且对 A 的分式域的扩域中元素的每个有限序列 $(t_{i})_{1\leq i\leq n}$，$A[t_{1},\ldots,t_{n}]$ 的整闭包都是有限生成 $A[t_{1},\ldots,t_{n}]$ -模，则称 A 为整 Noether 整环。域上的每个有限生成整代数都是整 Noether 整环（第 2 节定理 2）。

**(a)** 整 Noether 整环上的每个有限生成整代数都是整 Noether 整环。不约化为 0 的整 Noether 整环的每个分式环都是整 Noether 整环。

**(b)** 设 A 是整 Noether 整环，$(t_{i})_{1\leq i\leq n}$ 是 A 的分式域 K 的扩域中元素的一个有限序列，B 是 $\mathbf{K}(t_{1},\ldots,t_{n})$ 的子环，包含 A 且在 A 上整。则 B 是有限生成 A-模。（利用《代数》第五章 § 5 第 7 节，注意 B 的分式域是 K 的有限代数扩张。）

## 解答

**(a)** 若 $C$ 是有限型整 $A$-代数，则 $C$ Noether，而每个 $C$ 上有限型整代数也是 $A$ 上有限型整代数，由定义其整闭包为有限模，故 $C$ 仍满足定义。若 $A_1=S^{-1}A\ne0$，任一 $A_1$ 上有限型整代数可写成 $S^{-1}(A[t_1,\ldots,t_m])$，其中在给定域中取同样的生成元（$\operatorname{Frac}A_1=\operatorname{Frac}A$）。整闭包与局部化交换，其有限性由原来的整闭包有限性得到，而 $A_1$ 仍 Noether。

**(b)** 设 $E=\operatorname{Frac}B$。由于 $B$ 整于 $A$，$E$ 代数于 $K$。取 $K(t_1,\ldots,t_n)/K$ 的超越基 $\boldsymbol z$，则全扩张在 $K(\boldsymbol z)$ 上有限，而任一 $E$ 的有限子扩张 $E_0/K$ 满足
$$
[E_0:K]=[E_0(\boldsymbol z):K(\boldsymbol z)]
\le [K(t_1,\ldots,t_n):K(\boldsymbol z)] .
$$
第一个等式因为纯超越延拓不改变代数域的次数。故 $E/K$ 本身有限。选 $E/K$ 的有限生成元，逐个乘以 $A$ 的非零元素使它们整于 $A$，并记所得生成代数为 $C$。$C$ 有限于 $A$ 且分式域为 $E$。$C$ 的整闭包由定义有限于 $C$，因而有限于 $A$；其中包含 $B$，因为 $B$ 整于 $A$。由 $A$ Noether，$B$ 作为子模也有限。

---
