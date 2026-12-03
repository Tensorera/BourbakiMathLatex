## 题面

a) 设 M 是主理想整环 A 上秩为 n 的有限长度模，并设 $\mathbf{A}\alpha_{i}$ ( $1 \leqslant i \leqslant n$ ) 为其按递减顺序排列的不变因子。设 $(\beta_{i})$ ( $1 \leqslant i \leqslant n$ ) 是 A 中元素的一个序列，使得 $\beta_{i}$ 整除 $\alpha_{i}$ ，对 $1 \leqslant i \leqslant n$ ，且 $\alpha_{i}$ 整除 $\beta_{i+1}$ ，对 $1 \leqslant i \leqslant n-1$ 。设 $(\mathbf{M}_{i})_{1 \leqslant i \leqslant n}$ 是 M 的子模的一个序列，使得 M 是诸 $M_{i}$ 的直和，且每个 $M_{i}$ 同构于 $A/A\alpha_{i}$ ；设 $a_{i}$ 是 $M_{i}$ 的一个生成元，对 $1 \leqslant i \leqslant n$ 。令

$$
b = \beta_ {1} a _ {1} + \frac {\beta_ {1} \beta_ {2}}{\alpha_ {1}} a _ {2} + \frac {\beta_ {1} \beta_ {2} \beta_ {3}}{\alpha_ {1} \alpha_ {2}} a _ {3} + \dots + \frac {\beta_ {1} \beta_ {2} \dots \beta_ {n}}{\alpha_ {1} \alpha_ {2} \dots \alpha_ {n - 1}} a _ {n}.
$$

证明 M 关于循环子模 Ab 的商模同构于 n 个模 $A/A\beta_{i}$ ( $1 \leq i \leq n$ ) 的直和。

b) 设 M 和 N 是 A 上两个有限长度模；设 $A\alpha_{i}$ ( $1 \leqslant i \leqslant n$ ) 和 $A\beta_{k}$ ( $1 \leqslant k \leqslant p$ ) 分别是 M 和 N 的不变因子，按递减顺序排列；假设 $p \leqslant n$ ，$\beta_{k}$ 整除 $\alpha_{k+n-p}$ ，对 $1 \leqslant k \leqslant p$ ，且 $\alpha_{k}$ 整除 $\beta_{k+(p+q-n)}$ ，对 $1 \leqslant k \leqslant n-q$ ，其中 q 是一个整数，使得

$$
q \leqslant n \leqslant p + q.
$$

证明存在 M 的一个与 N 同构的子模 P，使得 M/P 的秩 $\leq q$ （把两个模 M 和 N 各自分解为 q 个模的直和，从而把问题归结为 q = 1 的情形；然后利用 a) 以及习题 13 的 g)）。

c) 对于 A 上的模 N，要使它与有限长度模 M 的一个直和因子同构，当且仅当 N 的每个初等因子都是 M 的初等因子，且其在 N 中的重数至多等于其在 M 中的重数。由此给出一个有限长度模 M 及其子模 N 的例子，使得 M 的秩等于 N 与 M/N 的秩之和，但 N 在 M 中没有补（利用 a)）。

## 解答

a) 这里的理想按包含递减排列，故 $\beta_i\mid\alpha_i\mid\beta_{i+1}$。记 $c_i=\prod_{j\le i}\beta_j/\prod_{j<i}\alpha_j$，则 $c_i\mid c_{i+1}$。给商模添加的关系列是 $(c_i)_i$，原关系列为 $\operatorname{diag}(\alpha_i)$。第 $k$ 个行列式因子是 $B_k=\beta_1\cdots\beta_k$：只选对角项时，非零子式显然被 $B_k$ 整除；选中附加列时，非零子式形如 $\pm c_i$ 乘另 $k-1$ 个不同下标的 $\alpha_j$。若 $i\ge k$，它被 $c_k\alpha_1\cdots\alpha_{k-1}=B_k$ 整除。若 $i<k$，所乘的对角项乘积是 $\prod_{j\le k,\ j\ne i}\alpha_j$ 的倍数，乘 $c_i$ 后得到 $B_i\alpha_{i+1}\cdots\alpha_k$ 的倍数，也被 $B_k$ 整除。选第 $k$ 行展开最后一列，并取对角列 $1,\ldots,k-1$，子式恰为 $B_k$。故各不变因子为 $\beta_k$。

b) 在 $(\beta_i)$ 前补 $n-p$ 个单位，记新列为 $\delta_1,\ldots,\delta_n$。假设等价于 $\delta_i\mid\alpha_i$ 以及 $\alpha_i\mid\delta_{i+q}$（$i+q\le n$）。若 $q=0$，直接得到 $M\simeq N$，取 $P=M$。否则将下标按模 $q$ 分组，每组满足 a) 的交错条件。应用 a) 并取直和，得到 $M$ 的一个至多 $q$ 元生成的子模 $C$，使 $M/C\simeq N$。再用习题 13(g) 的互反性，取 $P\simeq M/C$ 使 $M/P\simeq C$，于是所求秩至多 $q$。

c) 直和运算使每个初等因子的重数相加；若重数具所述上界，从 $M$ 的准素循环分解中逐项选取所需因子即可。例取 $M=\mathbf Z/p\oplus\mathbf Z/p^3$，$N$ 由 $(1,p)$ 生成。$N$ 阶为 $p^2$，而模去它后第一坐标可由第二坐标表示，商亦为阶 $p^2$ 的循环群。秩相加为 $1+1=2$，但 $N$ 的初等因子 $p^2$ 在 $M$ 中未出现，不能分裂。

---
