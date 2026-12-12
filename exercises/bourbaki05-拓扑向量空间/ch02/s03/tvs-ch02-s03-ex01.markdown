## 题面

设 P 是 E（R 上的向量空间）中以 0 为顶点的真尖凸锥，p 是 E 上的一个半范数，V 是点 $x \in E$（满足 $p(x) < 1$）所成之集。设 M 是 E 的一个向量子空间，f 是 M 上的一个线性型。存在 E 上的线性型 g，它延拓 f，在 P 中 $\geqslant 0$，且 $|g(x)| \leqslant p(x)$ 对所有 $x \in E$ 成立，其充要条件是：对所有 $x \in M \cap (V + P)$，有 $f(x) > -1$。（为看出条件是充分的，考虑一点 $x_0 \in M$（满足 $f(x_0) = 1$）、以 0 为顶点由 $x_0 + V$ 生成的锥 Q，并对赋以这样预序关系的空间 E 应用 prop. 1 的推论（II, 第 21 页）：在该预序下 $P + Q$ 是诸元素 $\geqslant 0$ 所成之锥。）

## 解答

若存在 $g$，则对 $x=v+u\in M\cap(V+P)$ 有 $f(x)=g(v)+g(u)\ge-p(v)>-1$。反之定义
$$
q(x)=\inf_{u\in P}p(x+u).
$$
由 $P$ 为含零凸锥，$q$ 为有限次线性函数，且 $0\le q\le p$。若有 $x\in M,u\in P$ 使 $f(x)>p(x+u)$，在两值间取 $t>0$。此时 $-x/t=-(x+u)/t+u/t\in M\cap(V+P)$，但 $f(-x/t)<-1$，矛盾。故 $f\le q$ 于 $M$。实 Hahn–Banach 定理将 $f$ 延至 $g\le q$。由 $g\le p$ 及 $-g(x)=g(-x)\le p(x)$ 得范数约束；若 $u\in P$，则 $g(-u)\le q(-u)=0$，故 $g$ 在 $P$ 上为正。

---
