## 题面

设 Y, Z 是拓扑空间 X 的两个子空间，使得 $X = Y \cup Z$，且使得 $\overline{A} \cap B = \overline{B} \cap A = \varnothing$，其中 $A = Y \cap CZ$，$B = Z \cap CY$。

a) 证明：若 M 是 X 的任一子集，则 M 在 X 中的闭包是 $M \cap Y$ 在 Y 中的闭包与 $M \cap Z$ 在 Z 中的闭包之并。由此推出，若 $M \cap Y$ 在 Y 中是闭的（相应地，开的）且 $M \cap Z$ 在 Z 中是闭的（相应地，开的），则 M 在 X 中是闭的（相应地，开的）。

b) 设 $f$ 是 $\mathbf{X}$ 到拓扑空间 $\mathbf{X}'$ 中的一个映射。证明：若 $f|_{\mathbf{Y}}$ 与 $f|_{\mathbf{Z}}$ 连续，则 $f$ 也连续。

## 解答

**(a)** 设 $x\in\overline M$。因为 $M=(M\cap Y)\cup(M\cap Z)$，有限并的闭包公式表明 $x$ 在其中至少一项的闭包内，不妨是 $\overline{M\cap Y}$。若 $x\in Y$，它就属于 $M\cap Y$ 在 $Y$ 内的闭包；否则 $x\in B$，且
$$
M\cap Y=(M\cap Y\cap Z)\cup(M\cap A).
$$
后一项闭包避开 $B$，故 $x\in\overline{M\cap Y\cap Z}$，从而属于 $M\cap Z$ 在 $Z$ 内的闭包。反方向交换 $Y,Z$ 同理。两个相对闭包均含于 $\overline M$，故等式成立。两截面闭时等式给 $M=\overline M$；两截面开时应用闭集结论于补集。

**(b)** 对目标的任意开集 $U$，$f^{-1}(U)$ 的两截面相对开，故由 (a) 开。

---
