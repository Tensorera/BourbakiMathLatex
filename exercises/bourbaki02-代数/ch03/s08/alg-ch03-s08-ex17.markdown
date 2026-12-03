## 题面

设

$$
\sum_ {j = 1} ^ {n} \alpha_ {i j} \xi_ {j} = \beta_ {i} \quad (1 \leqslant i \leqslant m)\tag{*}
$$

是交换环 A 上含 n 个未知数的 m 个线性方程组成的方程组。令 $x_{j}$ ( $1 \leqslant j \leqslant n$ ）为该方程组的矩阵 $X = (\alpha_{ij})$ 的列，而 $y = (\beta_{i})$ ；假设在 X 中所有阶数 > p 的子式均为零，但 $x_{1} \wedge x_{2} \wedge \cdots \wedge x_{p} \neq 0$ 。为使方程组 (\*) 有解，必须 $x_{1} \wedge x_{2} \wedge \cdots \wedge x_{p} \wedge y = 0$ 。反之，若此条件成立，则存在 $n + 1$ 个属于 A 的元素 $\xi_{j}$ ( $1 \leqslant j \leqslant n + 1$ )，使得 $\xi_{n+1} \neq 0$ 且

$$
\sum_ {j = 1} ^ {n} \alpha_ {i j} \xi_ {j} = \beta_ {i} \xi_ {n + 1} \quad (1 \leqslant i \leqslant m).
$$

## 解答

若 $y=\sum_j \xi_j x_j$，则 $x_1\wedge\cdots\wedge x_p\wedge y=0$，因为每个相应的 $p+1$ 阶子式均为零。反过来，由 $p$ 次楔积非零，选 $p$ 行，使前 $p$ 列在这些行上的方阵 $D$ 的行列式 $d\ne0$。令 $(\xi_1,\ldots,\xi_p)^t=\operatorname{adj}(D)y_0$，其中 $y_0$ 为 $y$ 在这些行的分量，并令其余 $\xi_j=0$、$\xi_{n+1}=d$。选中的行已经满足方程。对其他任一行，前 $p$ 列加 $y$ 的增广子式为零。按习题 13 的边框公式，该子式（略去行重排的符号）正是 $d\,y_i-\sum_{j\le p}\alpha_{ij}\xi_j$，所以这行也满足。若 $p=0$，楔积条件就是 $y=0$，令 $\xi_{n+1}=1$ 即可。

---
