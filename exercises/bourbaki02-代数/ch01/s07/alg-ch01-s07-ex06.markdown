## 题面

¶ 设 X 为一个集合。

(a) 设 N 为 M(X) 的子广群，且 Y = N - (N.N)。单射 Y → N 可延拓为一个同态 u: M(Y) → N。证明 u 是同构。（换言之，自由广群的每个子广群都是自由的。）

(b) 若 $x \in \mathbf{M}(\mathbf{X})$ ，设 $\mathbf{M}_x$ 表示 $\mathbf{M}(\mathbf{X})$ 中由 $x$ 生成的子广群；由 (a)， $\mathbf{M}_x$ 等同于在 $x$ 上构造的自由广群。证明，若 $x, y \in \mathbf{M}(\mathbf{X})$ ，则要么 $\mathbf{M}_x \subset \mathbf{M}_y$ ，要么 $\mathbf{M}_y \subset \mathbf{M}_x$ ，要么 $\mathbf{M}_x \cap \mathbf{M}_y = \varnothing$ 。（若 $\mathbf{M}_x \cap \mathbf{M}_y \neq \varnothing$ ，设 $z$ 为 $\mathbf{M}_x \cap \mathbf{M}_y$ 中长度最小的元素；证明 $z = x$ 或 $z = y$ 。）

## 解答

**(a)** 设 $N.N=\{uv:u,v\in N\}$。每个 $z\in N$ 或在 $Y$ 中，或有唯一分解 $z=uv$ 且 $u,v\in N$。后一情形的因子长度严格较小。于是可按长度递归定义 $v:N\to M(Y)$：在 $Y$ 上取同名生成元，在 $N.N$ 中取两段递归像的乘积。由于在 $M(X)$ 中最外层分解唯一，对任意 $u_1,u_2\in N$ 有 $v(u_1u_2)=v(u_1)v(u_2)$。由递归知题设的 $u$ 和 $v$ 互为逆映射。

**(b)** $M_x$ 的每个元素由若干个 $x$ 通过括号相乘得到。除 $x$ 以外，它的任何元素都可分解成两个 $M_x$ 中的元素，而 $x$ 不能如此分解，因为每个因子长度至少为 $|x|$。由 (a) 得该自由广群确以 $x$ 为生成元。

若交集非空，选其最短元素 $z$。假如 $z\ne x,y$，它在 $M_x$ 和 $M_y$ 内都可作最外层分解。$M(X)$ 中分解唯一，两个因子都在交集中，且长度较小，矛盾。因此 $z=x$ 或 $z=y$，相应地 $M_x\subseteq M_y$ 或 $M_y\subseteq M_x$。

---
