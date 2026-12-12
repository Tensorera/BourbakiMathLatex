## 题面

设 $\mu$ 是 X 上的正测度。若 A 可测，证明对 X 的每个子集 B，

$$
\mu^ {*} (\mathrm{B}) = \mu^ {*} (\mathrm{B} \cap \mathrm{A}) + \mu^ {*} (\mathrm{B} \cap \mathbb {C} \mathrm{A})
$$

（若 $\mu^{*}(\mathrm{B}) < +\infty$，考察一个可积集 $\mathrm{B}_{1}$，使得 $\mathrm{B} \subset \mathrm{B}_{1}$ 且 $\mu^{*}(\mathrm{B}) = \mu(\mathrm{B}_{1})$（§4 习题 7 b)））。反之，证明若 A 满足此条件，则 A 可测（参见 §4 习题 6 e)）。

## 解答

若 $\mu^*(B)<\infty$，由 §4 习题 7 b) 取可积集 $B_1\supset B$，使 $\mu(B_1)=\mu^*(B)$。由于 $A$ 可测且 $B_1$ 有有限测度，$B_1\cap A$ 与 $B_1\setminus A$ 都可积，故
\[
\mu^*(B)=\mu(B_1\cap A)+\mu(B_1\setminus A)
\ge\mu^*(B\cap A)+\mu^*(B\setminus A).
\]
反方向由外测度次可加性。若 $\mu^*(B)=+\infty$，次可加性已迫使右边为无穷，仍相等。

反之，对任一紧集 $K$ 取 $B=K$。由 §4 习题 7 c)，$\mu(K)=\mu_*(K\cap A)+\mu^*(K\setminus A)$。与题给等式相减（各量有限），得到 $\mu_*(K\cap A)=\mu^*(K\cap A)$，所以 $K\cap A$ 可积。对各紧集应用局部化原理，即知 $A$ 可测。

---
