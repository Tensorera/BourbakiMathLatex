## 题面

设 $\boldsymbol{a}_i = (a_{ij})$ （ $1 \leqslant i \leqslant m$ ，$1 \leqslant j \leqslant n$ ）是 $m$ 个属于 $\mathbf{R}^n$ 的点，又设 $q$ 是一个 $>0$ 的整数。对每个形如 $\boldsymbol{k} = (k_i)$ （ $1 \leqslant i \leqslant m$ ）的点，它属于 $\mathbf{R}^m$ 、具有整数坐标（不全为零）且满足不等式 $0 \leqslant k_i \leqslant q$ ；对这样的点，考虑点 $x_k = (x_{j,k})$ （ $1 \leqslant j \leqslant n$ ），它属于 $\mathbf{R}^n$ ，其所有坐标都属于 [o, i[ ，并且它模 $Z^n$ 同余于 $\sum_{i=1}^{m} k_i a_i$ ，即坐标为

$$
x _ {j, k} = \sum_ {i = 1} ^ {m} k _ {i} a _ {i j} - \left[ \sum_ {i = 1} ^ {m} k _ {i} a _ {i j} \right].
$$

的点。若 $p$ 是使 $q + 1 \geqslant p^{n/m}$ 的最小整数，证明存在两个不同的点 $k, k'$ ，使得 $x_k$ 与 $x_{k'}$ 都属于同一个棱长为 $1/p$ 的立方体（方法与习题 10 相同）。由此推出：存在 $m$ 个不全为零的整数 $p_i$ 以及 $n$ 个整数 $r_j$ （ $1 \leqslant j \leqslant n$ ），使得 $0 \leqslant p_i \leqslant q$ 对 $1 \leqslant i \leqslant m$ 成立，并且

$$
\left| \sum_ {i = 1} ^ {m} p _ {i} a _ {i j} - r _ {j} \right| \leqslant \frac {\mathrm{I}}{p} \quad (\mathrm{I} \leqslant j \leqslant n).
$$

利用这一结果，给出第 1 号命题 2（“抽屉原理”）的另一个证明。

## 解答

分割 $[0,1)^n$ 为 $p^n$ 个边长 $1/p$ 的半开小立方体。正确使用鸽巢原理时，可把 $\boldsymbol 0$ 也作为指标，并选 $p$ 满足 $p^n<(q+1)^m$，例如取满足此不等式的最大正整数。共有 $(q+1)^m$ 个指标，故某两个不同指标 $k,k'$ 进同一格。令 $p_i=k_i-k_i'$、$r_j$ 为各对应坐标整数部分之差，便得
\[
|p_i|\le q,\qquad
\left|\sum_i p_i a_{ij}-r_j\right|<1/p,
\]
且 $(p_i)$ 不全零。若坚持不使用零指标，需改成 $p^n<(q+1)^m-1$ 才保证两点同格。

题面“最小正整数 $p$ 满足 $q+1\ge p^{n/m}$”只给 $p=1$，不能随 $q$ 提高精度；$m=q=1$ 又只有一个非零指标，字面上的同格两点不成立。另一方面，相减一般只给 $|p_i|\le q$，不能全部要求非负并保持改正后的精度。例如 $m=2,n=1,q=2$，取 $a_{11}=a_{21}=1/5$；$p=8$ 符合改正后的选法，但任意非零非负系数所成和是 $1/5,2/5,3/5,4/5$ 之一，离整数至少 $1/5>1/8$。

应用于第 1 小节命题 2 时取 $m=1$，随 $q\to\infty$ 使 $p\to\infty$。若某坐标 $\theta_j$ 无理，非零整数系数在该坐标的误差不可能为零，遂得任意精度的非平凡逼近。若全为有理数，用公共分母 $d$，任何非零坐标误差至少 $1/d$，所以不能获得任意精度的非平凡逼近。

---
