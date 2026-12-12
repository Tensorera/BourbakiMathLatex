## 题面

**第 7 题**

设 A 是整 Noether 整环（习题 6），$(t_i)_{1 \leq i \leq n}$ 是 A 的分式域的扩域中元素的一个有限序列，B 是环 $A[t_1, \ldots, t_n]$，$n$ 是 B 的一个极大理想，$p = A \cap n$，$A'$ 是 A 在 B 中的整闭包，$p' = n \cap A'$。那么，若局部环 $A_p'$ 与 $B_n$ 不同，则存在 B 的一个素理想，含于 $n$、异于 $n$ 且包含 $p$（“Zariski 主定理”）。（利用习题 6 (b)，化归为 $A' = A$ 的情形，再化归为 A 是以 $p$ 为极大理想的局部环的情形。证明此时 $B/n$ 是 $A/p$ 的有限代数扩张（参见第 4 节定理 3）；由此推出，对每个满足 $A \subset C \subset B$ 的环 C，$n \cap C$ 都是 C 的极大理想。然后对 $n$ 用归纳法，并用 $B_t$ 表示 $A[t_1, \ldots, t_i]$ 在 B 中的整闭包；按 $t_{i+1}$ 在 $B_t$ 的分式域上是超越的还是代数的区分两种情形；在前一情形用习题 4，在后一情形用习题 5 (c)。）

## 解答

证明逆否命题。假定 $B$ 中不存在严格包含于 $\mathfrak n$ 且包含 $\mathfrak p$ 的素理想。由习题 6 (b)，$A'$ 是有限 $A$-代数，故由该题 (a) 仍为整 Noether 整环。在 $B$ 中 $A'$ 相对整闭。用 $A'$ 代替 $A$，再倒置 $A'\setminus\mathfrak p'$；相对整闭性在局部化中保持，且归结后的基环正是 $A'_{\mathfrak p'}$，目标环仍是 $B_{\mathfrak n}$。局部化后若存在严格下方且含新极大理想的素理想，收缩所得素理想也含原 $\mathfrak p$。所以可假设 $A'=A$，$A$ 已在 $\mathfrak p$ 处局部化，且 $\mathfrak p$ 为其极大理想。

此时 $B/\mathfrak n$ 是由有限个元素生成于域 $k=A/\mathfrak p$ 上的域，故由 Zariski 引理为有限代数扩张。对任何中间环 $A\subset C\subset B$，$C/(\mathfrak n\cap C)$ 是该域中包含 $k$ 的子代数，故也为域。这证明 $\mathfrak n\cap C$ 极大。

令 $B_i$ 为 $A[t_1,\ldots,t_i]$ 在 $B$ 中的整闭包，$\mathfrak n_i=B_i\cap\mathfrak n$。则 $B_0=A$、$B_n=B$，各 $B_i$ 在 $B$ 中相对整闭，且由习题 6 (b) 有限于相应的 $A[t_1,\ldots,t_i]$，故 Noether。$B_{i+1}$ 是有限 $B_i[t_{i+1}]$-模。若 $t_{i+1}$ 超越于 $\operatorname{Frac}B_i$，习题 4 给出 $B_{i+1}$ 的一个素理想，严格在 $\mathfrak n_{i+1}$ 下且包含 $\mathfrak n_i$，故也包含 $\mathfrak p$。若 $t_{i+1}$ 代数，则 $B$ 中任何代数于 $\operatorname{Frac}B_i$ 的元可乘以 $B_i$ 的某个非零元素使它整于 $B_i$，于是由相对整闭性它属于 $\operatorname{Frac}B_i$。这适用于 $t_{i+1}$ 及 $B_{i+1}$ 的每个元素。因此可对 $B_i\subset B_{i+1}\subset\operatorname{Frac}B_i$ 用习题 5 (c)，得到：要么有上述素理想，要么 $(B_i)_{\mathfrak n_i}=(B_{i+1})_{\mathfrak n_{i+1}}$。

从 $i=n-1$ 开始向下做：在最后一层无所述严格下方素理想，故只能有局部环相等。若在 $B_{n-1}$ 中有严格下方且含 $\mathfrak p$ 的素理想，通过这一局部环等同会得到 $B$ 中的相应素理想，矛盾。逐层重复，得到直到 $B_0$ 的所有局部环相等。因此 $B_{\mathfrak n}=A$，回到原记号即 $B_{\mathfrak n}=A'_{\mathfrak p'}$。逆否命题成立。

---
