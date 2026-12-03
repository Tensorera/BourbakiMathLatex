## 题面

设 A 是一个环，a 是 A 的一个（左）理想。假设对 a 的元素的每个序列 $(a_{n})_{n\geqslant1}$，存在一个整数 m 使得 $a_{1}\cdots a_{m}=0$。证明对每个非零 A-模 M，我们有 $aM\neq M$（否则，用归纳法构造 a 中的序列 $(a_{n})_{n\geqslant1}$ 与 M 中的序列 $(x_{n})_{n\geqslant1}$，使得对每个 p 都有 $a_{1}\cdots a_{p}x_{p}\neq0$）。

## 解答

假设 $0\ne M=\mathfrak aM$。先取某个 $a_1\in\mathfrak a,x_1\in M$ 使 $a_1x_1\ne0$，因为任一个非零元素是这类乘积的有限和。若已使 $a_1\cdots a_p x_p\ne0$，把 $x_p$ 写成有限和 $\sum_i b_i y_i$，其中 $b_i\in\mathfrak a$。乘以 $a_1\cdots a_p$ 后的和非零，所以某一项非零。将相应 $b_i,y_i$ 取为 $a_{p+1},x_{p+1}$。归纳得每个初始积 $a_1\cdots a_p$ 都非零，与假设矛盾。

---
