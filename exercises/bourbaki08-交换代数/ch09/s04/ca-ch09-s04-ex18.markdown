## 题面

**第 18 题**

设 A 是一个诺特整环，$x$ 是 A 的非零元素。我们假设 A 关于 $xA$-进拓扑是分离且完备的，并且对于每个素理想 $p \in \mathrm{Ass}_{\mathbf{A}}(\mathbf{A} / x\mathbf{A})$，环 $A/p$ 是日式的。证明 A 是日式的。（设 $\overline{\mathbf{A}}$ 是 A 在其分式域的一个有限扩张中的整闭包。

**a)** 由于 $\overline{\mathbf{A}}$ 是 Krull 环（第 81 页，习题 14），设 $\mathfrak{P}_1, \ldots, \mathfrak{P}_n$ 是 $\overline{\mathbf{A}}$ 中包含 $x$ 的高度为 1 的素理想。

**b)** 令 $\mathfrak{p}_i = \mathfrak{P}_i \cap \mathbf{A}$。则有 $\mathfrak{p}_i \in \operatorname{Ass}_{\mathbf{A}}(\mathbf{A} / x\mathbf{A})$，且 $\kappa(\mathfrak{P}_i)$ 是 $\kappa(\mathfrak{p}_i)$ 的有限扩张（使用第 80 页习题 11 和 13。）

**c)** $\overline{\mathbf{A}} / \mathfrak{P}_i$ 是有限生成的 $\mathbf{A} / \mathfrak{p}_i$-模。

**d)** $\overline{\mathbf{A}} / x\overline{\mathbf{A}}$ 是有限生成的 A/xA-模。

**e)** $\overline{\mathbf{A}}$ 关于 $x\overline{\mathbf{A}}$-进拓扑是分离的。

如 § 4 第 2 号定理 1 的证明那样作结。

## 解答

在给定有限域扩张 $E$ 中记整闭包为 $D$。

**a)–b)** 由习题 14，$D$ 为 Krull 环，所以包含 $x$ 的高度 $1$ 素理想 $P_i$ 有限。令 $D_0$ 是 $A$ 在其分式域 $K$ 中的整闭包。$P_i\cap D_0$ 为高度 $1$：它含非零 $x$，而整闭基环的下降定理给出其高度不大于 $P_i$ 的高度。故习题 13 适用于 $P_i\cap D_0$，得到 $p_i=P_i\cap A\in\operatorname{Ass}_A(A/xA)$。又习题 11 a) 给出 $\kappa(P_i)/\kappa(p_i)$ 有限。

**c)** 域扩张有限，且 $A/p_i$ 日式，所以 $D/P_i$ 嵌在 $A/p_i$ 在相应分式域扩张中的有限整闭包里。基环 Noether，子模 $D/P_i$ 也有限。

**d)** 将 $xD$ 写成各 $P_i^{(v_{P_i}(x))}$ 的交。对固定 $P_i$，如习题 7 选 $t\in E$，使 $v_{P_i}(t)=1$ 且其他高度 $1$ 赋值非正。该题给出 $D[t]/tD[t]\simeq D/P_i$ 与 $t^rD[t]\cap D=P_i^{(r)}$。因 $D/P_i$ 有限于 $A$，按 $t$ 的幂滤过，$D[t]/t^rD[t]$ 也有限于 $A$，其子模 $D/P_i^{(r)}$ 亦然。再将 $D/xD$ 嵌入有限个这样的商的积，得到所求。

**e)** $x$ 为非单位，因为 $A$ 非零且对 $x$-进拓扑分离。整性保证它在 $D$ 中非可逆；于是有一个 $P_i$ 使 $v_{P_i}(x)>0$，否则 Krull 交式会给出 $x^{-1}\in D$。任何非零元在此 $P_i$ 处赋值有限，故不可能属于所有 $x^rD$。

取模 $x$ 的有限个生成元。对任意 $u\in D$，逐层用这些生成元消去 $u$ 在 $x^rD/x^{r+1}D$ 中的余项，所得各系数在完备的 $A$ 中收敛。差属于所有 $x^rD$，由 e) 为零。因此 $D$ 有限于 $A$，证明 $A$ 日式。

---
