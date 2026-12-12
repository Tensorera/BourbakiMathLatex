## 题面

**第 12 题**

设 $(e_1, e_2, e_3)$ 是 $\mathbf{K}^3$ 的典范基. 考虑 $\mathbf{K}^3$ 上的幂零李代数结构, 使得 $[e_1, e_2] = e_3$, $[e_1, e_3] = [e_2, e_3] = 0$. 赋予 $\mathbf{K}^3$ 相应的群法则 (第 5 号),

$$
(x, y, z) (x ^ {\prime}, y ^ {\prime}, z ^ {\prime}) = (x + x ^ {\prime}, y + y ^ {\prime}, z + z ^ {\prime} + \frac {1}{2} (x y ^ {\prime} - y x ^ {\prime})).
$$

映射

$$
(\lambda , \mu , \nu) \mapsto (\exp \lambda e _ {1}) (\exp \mu e _ {2}) (\exp \nu (e _ {1} + e _ {3}))
$$

从 $K^{3}$ 到 G 的映射既不是满射 (证明 $(0,1,1)$ 不在其像中), 也不是单射 (证明 $(0,1,0)$ 与 $(1,1,-1)$ 的像相同).

## 解答

此 BCH 群的指数坐标是恒等。逐次应用题给乘法，得到
$$
(\lambda,\mu,\nu)\longmapsto
\left(\lambda+\nu,\ \mu,\ \nu+\tfrac12\lambda\mu-\tfrac12\mu\nu\right).
$$
当 $\mu=1$ 时第三坐标为 $(\lambda+\nu)/2$，正是第一坐标的一半，所以 $(0,1,1)$ 不在像中。同时 $(0,1,0)$ 与 $(1,1,-1)$ 均映为 $(0,1,0)$。故既不满射也不单射。

---
