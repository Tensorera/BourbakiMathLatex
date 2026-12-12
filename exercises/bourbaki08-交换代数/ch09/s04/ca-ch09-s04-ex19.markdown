## 题面

**第 19 题**

设 A 是一个诺特环，a 是 A 的非零理想。假设 A 关于 a-进拓扑是分离且完备的，且 A/a 是 Nagata 环。证明 A 是 Nagata 环。可以如下论证：

**a)** 假设 A 是一个整环，并且对于 A 的每个非零素理想 p，环 A/p 是日式的。设 $\overline{\mathbf{A}}$ 是 A 在其分式域的一个有限扩张中的整闭包。则对于 $\mathfrak{P}$（$\overline{\mathbf{A}}$ 的每个非零素理想），环 $\overline{\mathbf{A}}/\mathfrak{P}$ 是环 $A/(\mathfrak{P} \cap A)$ 上的有限代数。（使用第 80 页习题 11(a)。）

**b)** 在与 a) 中相同的假设和记号下，证明 $\overline{A}$ 是诺特的。（使用第 79 页习题 7 和第 81 页习题 14。）然后仿照前一个习题的推理，证明 $\overline{A}/a\overline{A}$ 是有限生成的 A-模，$\overline{A}$ 关于 $a\overline{A}$ 拓扑是分离的，并且 $\overline{A}$ 是有限生成的 A-模。

## 解答

**a)** 若 $P\ne0$ 是整闭包 $D$ 的素理想，则 $p=P\cap A\ne0$（在 $A\setminus0$ 上局部化得到域）。习题 11 给出 $\kappa(P)/\kappa(p)$ 有限。于是 $D/P$ 嵌入日式环 $A/p$ 在该扩张中的有限整闭包。它是 Noether 基环上的子模，故有限。

**b)** $D$ 由习题 14 为 Krull 环，且其所有高度 $1$ 素理想的商由 a) 有限于 Noether 环，故由习题 7，$D$ 是 Noether 环。$\mathfrak a$ 属于 $A$ 的 Jacobson 根基，因为对任意 $a\in\mathfrak a$，几何级数在完备的 $A$ 中给出 $(1-a)^{-1}$。整性故使 $\mathfrak aD$ 包含于 $D$ 的 Jacobson 根基，Krull 交定理给出分离性。$D/\mathfrak aD$ 的极小素理想来自 $D$ 的非零素理想；由 a) 它的约化环嵌入有限个有限 $A$-模的积，故有限。再按幂零根基的幂滤过：每层为该约化环上的有限模，因为 $D$ Noether。因此 $D/\mathfrak aD$ 有限于 $A$。选取有限个生成元的提升，在每一步把 $\mathfrak a^rD$ 中的剩余误差修正至 $\mathfrak a^{r+1}D$，系数修正属于 $\mathfrak a^r$。$A$ 完备使系数收敛，$D$ 分离使最终误差为零，故 $D$ 有限。

回到任意 $A$。若 $A$ 不是 Nagata，取在所有使 $A/\mathfrak p$ 不是日式环的素理想中极大的 $\mathfrak p$。它不包含 $\mathfrak a$，否则其商是 $A/\mathfrak a$ 的素商，必日式。按 Noether 完备环的商完备性，$A/\mathfrak p$ 对 $\mathfrak a$ 的像仍分离完备。它的每个非零素商都日式，故可应用 a), b)，推出 $A/\mathfrak p$ 日式，矛盾。

---
