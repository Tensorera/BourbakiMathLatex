## 题面

在以下习题中，所考虑的代数均以 C 为基域。

设 A 为正则交换 Banach 代数，I 为 A 的一个闭理想。则 I 与 A/I 都是正则交换 Banach 代数。

## 解答

对商代数，$X(A/I)$ 经拉回同胚于 $V(I)\subset X(A)$。用 $A$ 的正则分离函数，再取商即可：若 $F$ 是 $V(I)$ 中闭集、$\chi\in V(I)\setminus F$，由于 $V(I)$ 闭，$F$ 也在 $X(A)$ 中闭，故可取 $a$ 在 $\chi$ 的 Gelfand 值为 $1$、在 $F$ 为零。$a+I$ 给出商的正则性。

对于 $I$，限制特征给出 $X(A)\setminus V(I)$ 与 $X(I)$ 的同胚。为见逆映射，若 $\eta\in X(I)$、$b\in I$ 且 $\eta(b)\ne0$，其唯一延拓为 $\widetilde\eta(a)=\eta(ab)/\eta(b)$；乘法性从 $I$ 的乘法性得出，且与 $b$ 的选取无关。该公式在分母非零的弱开集内也证明逆映射连续。给定 $X(I)$ 中的点 $\eta$ 及不含它的相对闭集 $F$，$\overline F^{\,X(A)}$ 不含 $\widetilde\eta$。由 $A$ 正则，可取 $a\in A$ 在 $\widetilde\eta$ 值为 $1$、在该闭包值为零。再选 $b\in I$ 使 $\eta(b)=1$，则 $ab\in I$ 在 $\eta$ 值为 $1$、在 $F$ 值为零，故 $I$ 正则。

---
