## 题面

设 $\mu$ 是 X 上的一个正测度。对每个子集 $A \subset X$，特征函数 $\varphi_A$ 的下积分（习题 5）称为 A 的内测度，记作 $\mu_*(A)$。

**a)** 试证：$\mu_{*}(\mathrm{A})$ 是含于 A 的紧集的测度之上确界（按定理 4 的方式论证）。

**b)** 对 X 的每个外测度有限的子集 A，试证：存在两个可积集 $A_{1}, A_{2}$，使得 $A_{1} \subset A \subset A_{2}$ 且 $\mu_{*}(A) = \mu(A_{1})$、$\mu^{*}(A) = \mu(A_{2})$。要使 A 可积，必须且只须 $\mu^{*}(A)$ 与 $\mu_{*}(A)$ 有限且相等。用同样的记号，试证

$$
\mu_ {*} (\mathrm{A} \cap \mathbb {C} \mathrm{A} _ {1}) = \mu_ {*} (\mathrm{A} _ {2} \cap \mathbb {C} \mathrm{A}) = 0
$$

以及

$$
\mu^ {*} (\mathrm{A} \cap \mathbb {C} \mathrm{A} _ {1}) = \mu^ {*} (\mathrm{A} _ {2} \cap \mathbb {C} \mathrm{A}) = \mu^ {*} (\mathrm{A}) - \mu_ {*} (\mathrm{A}).
$$

**c)** 设 A 是一个可积集；试证：对每个集 $\mathbf{B} \subset \mathbf{A}$，有 $\mu(\mathbf{A}) = \mu^{*}(\mathbf{B}) + \mu_{*}(\mathbf{A} \cap \mathbb{C}\mathbf{B})$。

**d)** 设 A 与 B 是两个不相交的外测度有限的集。试证：若 $\mathbf{C} = \mathbf{A} \cup \mathbf{B}$，则

$$
\mu_ {*} (\mathrm{A}) + \mu_ {*} (\mathrm{B}) \leqslant \mu_ {*} (\mathrm{C}) \leqslant \mu_ {*} (\mathrm{A}) + \mu^ {*} (\mathrm{B}) \leqslant \mu^ {*} (\mathrm{C}) \leqslant \mu^ {*} (\mathrm{A}) + \mu^ {*} (\mathrm{B})
$$

以及

$$
\mu_ {*} (\mathrm{C}) - \mu_ {*} (\mathrm{A}) - \mu_ {*} (\mathrm{B}) \leqslant \mu^ {*} (\mathrm{A}) + \mu^ {*} (\mathrm{B}) - \mu^ {*} (\mathrm{C})
$$

（对后一不等式，化归为 $\mu_{*}(\mathrm{A}) = \mu_{*}(\mathrm{B}) = 0$ 的情形，借助 $b$ )）；若 $\mathrm{A}_2$ 与 $\mathrm{B}_2$ 是可积集，满足 $\mathrm{A} \subset \mathrm{A}_2$、$\mathrm{B} \subset \mathrm{B}_2$、$\mu^{*}(\mathrm{A}) = \mu(\mathrm{A}_2)$、$\mu^{*}(\mathrm{B}) = \mu(\mathrm{B}_2)$，试证 $\mu_{*}(\mathrm{C}) \leqslant \mu(\mathrm{A}_2 \cap \mathrm{B}_2)$。

## 解答

**a)** 紧集 $K\subset A$ 的指示函数是 $\mathbf 1_A$ 的可积下界，故 $\mu(K)\le\mu_*(A)$。反过来，对任一可积下界 $u\le\mathbf 1_A$，可换成其非负部而积分只增不减。由本节定理 3 取非负、有界且紧支集的上半连续函数 $v\le u^+$，使积分差任意小。对 $\delta>0$，$K_\delta=\{v\ge\delta\}$ 紧且包含于 $A$，且
\[
\mu(v)\le\mu(K_\delta)+\delta\,\mu(\operatorname{supp}v)
\]
（因为 $v\le1$）。令 $\delta\downarrow0$，再使逼近误差趋零，得到每个可积下界的积分不超过紧集测度的上确界。取下界积分的上确界即得公式。

**b)** 选紧集 $K_n\subset A$ 使其测度趋于 $\mu_*(A)$，再选开集 $U_n\supset A$ 使 $\mu(U_n)$ 有限且趋于 $\mu^*(A)$（外测度的开逼近）。以累积有限并、交替换可令前者递增、后者递减。于是 $A_1=\bigcup_nK_n$、$A_2=\bigcap_n U_n$ 都可积，由单调收敛及首个 $U_n$ 测度有限，具有所述测度。可积判据及对两侧差集的上下积分公式分别是习题 6 b)、c) 应用于 $g=\mathbf 1_{A_1}, f=\mathbf 1_A,h=\mathbf 1_{A_2}$。

**c)** 由 $\mathbf 1_B=\mathbf 1_A-\mathbf 1_{A\setminus B}$ 和习题 6 的可积函数平移公式，$\mu^*(B)=\mu(A)-\mu_*(A\setminus B)$，即得。

**d)** 对 $\mathbf 1_C=\mathbf 1_A+\mathbf 1_B$ 用下积分超可加性、习题 6 d) 的两个混合不等式及上积分次可加性，便得到题给不等式链。再取题给的最优上包络 $A_2,B_2$。对紧 $K\subset C$，它可不交分为 $K\setminus B_2$、$K\setminus A_2$、$K\cap A_2\cap B_2$，因为 $K\subset A_2\cup B_2$。前两部分可积且分别包含于 $A,B$，按定义其测度至多为 $\mu_*(A),\mu_*(B)$。故对 $K$ 取上确界得到
\[
\mu_*(C)-\mu_*(A)-\mu_*(B)\le\mu(A_2\cap B_2).
\]
又 $\mu(A_2\cap B_2)=\mu^*(A)+\mu^*(B)-\mu(A_2\cup B_2)\le\mu^*(A)+\mu^*(B)-\mu^*(C)$，便给出所求第二式。

题面最后的 $\mu_*(C)\le\mu(A_2\cap B_2)$ 只有在两内测度为零等情形下才由此得到，不能对一般 $A,B$ 成立。反例取两个不交的正测度紧区间，令 $A_2=A,B_2=B$，则右边为零，左边为正。对一般情形，正确的估计为上式，左边须减去两内测度。

---
