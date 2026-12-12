## 题面

给出两个凸集 $\mathbf{A} \subset \mathbf{R}$、$\mathbf{B} \subset \mathbf{R}^2$ 的例子，使得凸集 $\mathbf{A} \times \mathbf{B}$ 在双线性映射 $(\lambda, x) \mapsto \lambda x$（由 $\mathbf{R} \times \mathbf{R}^2$ 到 $\mathbf{R}^2$ 中）下的像不是凸的。

## 解答

取 $A=[-1,1]$，$B=\{(1,t):0\le t\le1\}$。像中有 $(1,1)$ 和 $(-1,0)$，而其任何第一坐标为 $0$ 的点都只能由 $\lambda=0$ 产生，因而是原点。两给定点的中点 $(0,1/2)$ 不在像中。

---
