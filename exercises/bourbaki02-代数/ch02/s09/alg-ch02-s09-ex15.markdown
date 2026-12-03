## 题面

在域 K（至少含三个元素）上的射影平面中，设 $s, a, b, c, a', b', c'$ 为七个不同的点，使得 $\{s, a, b, c\}$ 和 $\{s, a', b', c'\}$ 是射影基（习题 10），且直线 $\mathbf{D}_{sa}, \mathbf{D}_{sb}, \mathbf{D}_{sc}$ 分别过 $a', b', c'$ 。证明交点 $r$ （ $\mathbf{D}_{ab}$ 与 $\mathbf{D}_{a'b'}$ 的交点）、 $p$ （ $\mathbf{D}_{bc}$ 与 $\mathbf{D}_{b'c'}$ 的交点）、 $q$ （ $\mathbf{D}_{ca}$ 与 $\mathbf{D}_{c'a'}$ 的交点）位于同一条直线上（“德萨格定理”；方法类似于习题 14）。

## 解答

用左标量记法。以 $a,b,c$ 的三个代表 $e_1,e_2,e_3$ 为基，并可缩放它们使 $s$ 由 $s_0=e_1+e_2+e_3$ 代表。因 $a',b',c'$ 分别位于 $sa,sb,sc$ 且都不同于 $s$ 和相应顶点，它们可分别由 $w_i=s_0+\lambda_i e_i$ 代表，其中 $\lambda_i\ne0$。

$w_i-w_j=\lambda_i e_i-\lambda_j e_j$ 同时属于 $\operatorname{span}(w_i,w_j)$ 与 $\operatorname{span}(e_i,e_j)$，且非零，所以代表相应两边的交点。三个差向量 $w_1-w_2,w_2-w_3,w_3-w_1$ 的和为零，故这三个射影交点共线。

---
