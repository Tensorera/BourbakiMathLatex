## 题面

在以下习题中，所考虑的代数均以 C 为基域。

设 A 为无根正则交换 Banach 代数，I 为 A 的理想，$\chi$ 为 V(I) 的元素，J 为由使 Gx 的支撑紧且与 $x \in A$ 不相交的 $\{\chi\}$ 所成的集合。则 I + J 是 A 的理想 R 中使 R ⊃ I 且 V(R) = $\{\chi\}$ 的最小者。

## 解答

令 $J=\{x:\operatorname{supp}\mathcal Gx\text{ 紧且不含 }\chi\}$。它是理想，因为和的支撑包含于有限并，乘积的支撑包含于原支撑。由 §5 的局部截断，任意 $\eta\ne\chi$ 都可在不含 $\chi$ 的紧邻域内找到 Gelfand 变换于 $\eta$ 取 $1$ 的元素，故 $V(J)=\{\chi\}$。因此 $V(I+J)=V(I)\cap V(J)=\{\chi\}$。

若 $R\supset I$ 且 $V(R)=\{\chi\}$，对任意 $x\in J$ 令 $K=\operatorname{supp}\mathcal Gx$。由 I 第 91 页命题 3，可取 $r\in R$ 使 $\mathcal Gr=1$ 于 $K$。于是 $\mathcal G(rx)=\mathcal Gx$，由无根性得 $rx=x$，所以 $x\in R$。故 $R$ 包含 $I+J$，得所求最小性。

---
