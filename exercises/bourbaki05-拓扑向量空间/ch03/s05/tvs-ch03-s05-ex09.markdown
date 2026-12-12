## 题面

设 H 是双线性映射的一个 $(\mathfrak{S}, \mathfrak{T})$ -等度亚连续集（从 $E \times F$ 到 G 中）（习题 7）；证明：对每一对集 $M \in S$ 、$N \in T$ ，H 在 $M \times N$ 上一致等度连续。

## 解答

给定 $G$ 的零邻域 $W$，取 $W_1+W_1\subset W$。由两个方向的等度亚连续性，取 $F$ 中零邻域 $V$ 和 $E$ 中零邻域 $U$，使 $u(M,V)\subset W_1$、$u(U,N)\subset W_1$ 对全族成立。若 $(x,y),(x',y')\in M\times N$ 满足 $x-x'\in U$、$y-y'\in V$，则
$$
u(x,y)-u(x',y')=u(x,y-y')+u(x-x',y')\in W_1+W_1\subset W.
$$
邻域只依赖 $M,N,W$，故这正是在所给乘积一致结构下的一致等度连续性。

---
