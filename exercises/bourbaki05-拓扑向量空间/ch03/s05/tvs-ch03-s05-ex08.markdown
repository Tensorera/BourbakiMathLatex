## 题面

设 H 是从 $E \times F$ 到 G 中的双线性映射的一个 S-等度亚连续集（习题 7）。对每个子集 $M \in S$ ，证明 H 在 $M \times F$ 上等度连续；此外，对 F 的每个有界子集 Q，诸集 $u(\mathbf{M} \times \mathbf{Q})$ （其中 u 取遍 H）的并在 G 中有界。

## 解答

关于有界性，给定 $G$ 的任一零邻域 $W$，由等度亚连续性取 $F$ 的零邻域 $V$，使 $u(M,V)\subset W$ 对全族成立。由于 $Q$ 有界，取 $\lambda\ne0$ 使 $\lambda Q\subset V$。于是 $\lambda\bigcup_{u\in H}u(M,Q)\subset W$，这正是该并集有界。

等度连续的断言按原假设不成立。取 $E=\mathbf R^{(\mathbf N)}$ 赋诱导的积拓扑，$F=G=\mathbf R$，$M=\{0,e_0,e_1,\ldots\}$，$\mathfrak S=\{M\}$，定义 $u_n(x,t)=x_n t$。对 $x\in M$，各 $|x_n|\le1$，所以该族确为 $\mathfrak S$ 等度亚连续。可是 $e_n\to0$，且 $u_n(e_n,1)=1$，而 $u_n(0,1)=0$，所以它在 $(0,1)\in M\times F$ 不等度连续。

若 $H$ 还满足对每个固定 $y_0$ 的族 $u(\cdot,y_0)$ 等度连续，则第一结论成立，因为
$$
u(x,y)-u(x_0,y_0)=u(x,y-y_0)+u(x-x_0,y_0).
$$
第一项由 $x\in M$ 的等度亚连续性统一控制，第二项由增加的切片条件统一控制。对单个分别连续的 $u$，这项附加条件自动成立。

---
