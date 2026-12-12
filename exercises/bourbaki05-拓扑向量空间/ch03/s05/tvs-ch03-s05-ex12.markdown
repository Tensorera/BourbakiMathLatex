## 题面

设 E、F 是两个拓扑向量空间，f 是双线性映射 $(x, u) \mapsto u(x)$ （从 $E \times \mathcal{L}(E; F)$ 到 F 中）；设 T 是 $\mathcal{L}(E; F)$ 上与向量空间结构相容且比简单收敛拓扑更细的一个拓扑。设 S 是 E 的有界子集的一个族，U 是 $\mathcal{L}(E; F)$ 的（对拓扑 T 而言的）有界子集的一个族。证明：f 是 S-亚连续的，当且仅当 T 比 S-拓扑细；f 是 U-亚连续的，当且仅当 U 中诸集是 $\mathcal{L}(E; F)$ 的等度连续子集。

## 解答

题设 $T$ 比简单收敛拓扑细，故固定 $x$ 的求值 $u\mapsto u(x)$ 连续，固定 $u$ 的求值 $x\mapsto u(x)$ 也连续，故 $f$ 分别连续。

给定 $M\in\mathfrak S$ 及 $F$ 中零邻域 $W$，存在 $T$ 中零邻域 $V$ 使 $f(M,V)\subset W$，恰好等价于集合 $\{u:u(M)\subset W\}$ 是 $T$ 的零邻域。对所有 $M,W$ 要求这个性质，就是 $T$ 比 $\mathfrak S$ 拓扑细。

给定 $L\in\mathfrak U$ 及 $W$，存在 $E$ 的零邻域 $U$ 使 $f(U,L)\subset W$，等价于所有 $u\in L$ 同时满足 $u(U)\subset W$。这恰为 $L$ 的等度连续性。对各 $L$ 作此要求便得第二个等价。

---
