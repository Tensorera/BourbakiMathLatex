## 题面

设 $u$ 与 $v$ 是两个 $n$ 次可导的实函数，定义在区间 $I \subset \mathbf{R}$ 上。若令 $D^n(u / v) = (-1)^n w_n / v^{n+1}$（在使 $v(x) \neq 0$ 的每一点处），证明

$$
w _ {n} = \left| \begin{array}{c c c c c c} u & v & 0 & 0 & \dots & 0 \\ u ^ {\prime} & v ^ {\prime} & v & 0 & \dots & 0 \\ u ^ {\prime \prime} & v ^ {\prime \prime} & 2 v ^ {\prime} & v & \dots & 0 \\ \dots & \dots & \dots & \dots & \dots & \dots \\ u ^ {(n - 1)} & v ^ {(n - 1)} & \binom {n - 1} {1} v ^ {(n - 2)} & \binom {n - 1} {2} v ^ {(n - 3)} & \dots & v \\ u ^ {(n)} & v ^ {(n)} & \binom {n} {1} v ^ {(n - 1)} & \binom {n} {2} v ^ {(n - 2)} & \dots & \binom {n} {n - 1} v ^ {\prime} \end{array} \right|
$$

（令 $w = u / v$ 并微分 $n$ 次关系 $u = wv$）。

## 解答

---
