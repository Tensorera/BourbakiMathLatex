## 题面

**第 3 题**

若对于 A 的每个素理想 p，环 $\mathbf{A}_{\mathfrak{p}}$ 是整闭的，则称环 A 是正规的。

**a)** 正规环 A 是约化的，并且每个素理想 p 恰好包含 A 的一个极小素理想。对于每个极小素理想 p，环 A/p 是整闭的。

**b)** 诺特正规环 A 同构于有限个整闭诺特环的直积。

**c)** 设 A 是诺特正规环，a 是 A 的一个元素。则 Ass $_{A}$ (A/aA) 不含嵌入素理想（IV，§ 2，第 3 号，注）。

## 解答

**a)** 所有 $A_{\mathfrak p}$ 都是整域，因而 $A$ 没有非零幂零元，而包含于 $\mathfrak p$ 的极小素理想恰对应 $A_{\mathfrak p}$ 的极小素理想，所以只有一个。对任一极小素理想 $\mathfrak q$，$(A/\mathfrak q)_{\mathfrak p/\mathfrak q}=A_{\mathfrak p}$（$\mathfrak p\supset\mathfrak q$ 时 $\mathfrak q A_{\mathfrak p}=0$）。故整环 $A/\mathfrak q$ 在各极大理想下局部整闭，从而整闭。

**b)** Noether 环仅有有限个极小素理想。任意两个都互素，因为没有共同包含它们的素理想；它们的交是零。中国剩余定理给出所求直积，各因子由 a) 整闭。

**c)** 可由 b) 假设 $A$ 是整环；若 $a=0$ 则结论显然。否则在 $A/aA$ 的一个相关素理想处局部化，使这个素理想成为 $\mathfrak m$。此时存在 $t\in\operatorname{Frac}(A)\setminus A$ 满足 $(A:t)=\mathfrak m$（取非零剩余类的代表除以 $a$）。若 $t\mathfrak m\subset\mathfrak m$，行列式技巧及整闭性强迫 $t\in A$。所以 $t\mathfrak m=A$，$\mathfrak m$ 为主理想，由主理想定理高度为 $1$。包含非零 $a$ 的所有高度 $1$ 素理想均是 $aA$ 的极小素理想，得结论。

---
