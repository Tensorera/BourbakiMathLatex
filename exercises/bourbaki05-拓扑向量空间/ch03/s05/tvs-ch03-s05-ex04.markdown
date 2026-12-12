## 题面

设 E 是一个局部凸空间，F 是一个次桶型空间（III, 第 44 页, 习题 7），T 是 F 的所有有界子集组成的集。证明：若从 $E \times F$ 到一个局部凸空间 G 中的双线性映射是 T-亚连续的，则对 E 的有界子集的每个集 S，它都是 $(\mathfrak{S}, \mathfrak{T})$ -亚连续的（cf. III, 第 44 页, 习题 11）。

## 解答

固定 $E$ 的有界集 $M$，考虑 $H_M=\{y\mapsto u(x,y):x\in M\}\subset\mathcal L(F;G)$。对 $F$ 的任一有界集 $N$ 和 $G$ 的零邻域 $W$，$\mathfrak T$ 亚连续性给出 $E$ 的零邻域 $U$ 使 $u(U,N)\subset W$。由 $M$ 有界，某个非零倍数 $\lambda M\subset U$，故 $\lambda u(M,N)\subset W$。于是 $H_M$ 对有界收敛拓扑有界。由 $F$ 次桶型和 §4 练习 11，$H_M$ 等度连续。这正是对 $M$ 的亚连续条件。对任一 $\mathfrak S$ 中的 $M$ 都成立，与已知 $\mathfrak T$ 亚连续性合并即得。

---
