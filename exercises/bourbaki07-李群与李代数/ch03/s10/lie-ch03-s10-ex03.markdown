## 题面

**第 3 题**

设 $G$ 为满足 $(x, y) \in \mathbf{Q}_p \times \mathbf{Q}_p$ 且 $|y| \leqslant 1$ 的点的集合。它是 $\mathbf{Q}_p \times \mathbf{Q}_p$ 的一个开子群。然后 $L(G) = \mathbf{Q}_p \times \mathbf{Q}_p$。设 $\alpha$ 为无穷小自同构 $(x, y) \mapsto (0, x)$。于是命题 3 的结论是错误的。

## 解答

在加法群 $G=\mathbb Q_p\times\mathbb Z_p$ 上平移平凡化切丛后，题给向量场 $\alpha(x,y)=(0,x)$ 是解析的，并满足 $\alpha(g+h)=\alpha(g)+\alpha(h)$，故是定义 1 的无穷小自同构。

任一解析群自同构 $f$ 在单位附近等于其微分的线性映射 $M$。例如，加性给出其微分在邻域处恒为 $M$，故其解析展开只有一次项。对任意 $g\in G$，取 $n$ 使 $p^ng$ 落在该邻域，则 $p^nf(g)=f(p^ng)=M(p^ng)$，所以 $f=M|_G$ 全局成立。$M$ 的左下角必为零，否则 $M(x,0)$ 的第二坐标取遍 $\mathbb Q_p$，无法始终落在 $\mathbb Z_p$。因此所有群自同构都保持直线 $\mathbb Q_p\times\{0\}$。任意以它们为值的解析参数作用所给向量场，在点 $(1,0)$ 的第二切坐标都为零，而 $\alpha(1,0)=(0,1)$。故不存在命题 3 所断言的开参数子群及解析自同构流；该命题的紧性假设不能去掉。

---
