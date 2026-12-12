## 题面

**第 19 题** ¶

设 A 是一个环，B 与 C 是两个 A-代数，$\phi: B \to C$ 是一个 A-代数同态。假设 B 是一个 Azumaya 代数（习题 14）。设 $C'$ 是 C 的由与 $\phi(B)$ 的元素交换的元素组成的子 A-代数。证明 C 同构于代数 $B \otimes_A C'$ 。（把 C 视为 $B \otimes_A B^0$ -模，并应用习题 18，同时注意 $B \otimes_A B^0$ 同构于 $\operatorname{End}_A(B)$ 。）

## 解答

令 $B\otimes_A B^0$ 通过 $(b\otimes d)x=\phi(b)x\phi(d)$ 作用于 $C$。由于 $B$ 是 Azumaya，包络代数等于 $\operatorname{End}_A(B)$，且 $B$ 是忠实有限投射 $A$-模，故第 18 题给求值同构
$$
B\otimes_A\operatorname{Hom}_{B\otimes_A B^0}(B,C)\longrightarrow C.
$$
其中 Hom 由在 $1$ 处求值典范识别为 $C'$：若 $f$ 为双模映射，则 $f(b)=\phi(b)f(1)=f(1)\phi(b)$；反过来任意 $c'\in C'$ 给映射 $b\mapsto\phi(b)c'$。在此识别下，求值为 $b\otimes c'\mapsto\phi(b)c'$，由互相交换它保持乘法及单位，所以是 $A$-代数同构。

---
