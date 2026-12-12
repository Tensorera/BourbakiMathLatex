## 题面

正则空间 $\mathbf{X}$ 可度量化，当且仅当存在一个序列 $(\mathfrak{B}_n)$ （由 $\mathbf{X}$ 的开子集的局部有限族组成），使得 $\mathfrak{B} = \bigcup_{n} \mathfrak{B}_n$ 是 $\mathbf{X}$ 的拓扑的一个基。[为证条件是必要的，利用第 5 号的引理 3。为证它是充分的，先用引理 4、5、6 证明 X 是仿紧的。对每对整数 m, n 以及每个 $U \in \mathfrak{B}_{m}$ ，设 $U'$ 是诸集 $V \in \mathfrak{B}_{n}$ （其中 $\overline{V} \subset U$ ）的并。证明 $\overline{U}' \subset U$ 。设 $f_{U}: X \to [0, 1]$ 是一个连续映射，它在 X---U 上等于 0，在 $U'$ 上等于 1；并设 $d_{mn}(x, y) = \sum_{U \in \mathfrak{B}_{m}} |f_{U}(x) - f_{U}(y)|$ ；证明诸伪度量 $d_{mn}$ 定义 X 的拓扑。]（``长田–斯米尔诺夫定理''）。特别地，具有可数基的每个正则空间都是可度量化的。

## 解答

若 $X$ 可度量化，对每个 $n$ 将半径 $1/n$ 的开球覆盖取局部有限开加细；这些加细的并为基，因为每层元素的直径至多 $2/n$。这证明必要性。

反之，题给基可为任一开覆盖取出其中所有包含于某覆盖成员的基集，所得覆盖按层局部有限。由习题 20 a)，$X$ 仿紧，故正规。对固定 $(m,n)$ 与 $U\in\mathfrak B_m$，令 $U'$ 为所有满足 $\bar V\subset U$ 的 $V\in\mathfrak B_n$ 的并。由于该族局部有限，$\overline{U'}$ 是这些 $\bar V$ 的并，故包含于 $U$。取连续 $f_U:X\to[0,1]$ 在 $\overline{U'}$ 为一、在 $X\setminus U$ 为零。于是
\[
d_{mn}(x,y)=\sum_{U\in\mathfrak B_m}|f_U(x)-f_U(y)|
\]
是有限值的连续伪度量：在任一 $(x,y)$ 附近只有有限个 $U$ 与两坐标的邻域相交，故和局部有限。若 $x\in O$ 且 $O$ 开，取 $x\in U\in\mathfrak B_m$ 且 $U\subset O$，再由正则性取 $x\in V\in\mathfrak B_n$ 且 $\bar V\subset U$。相应的 $f_U(x)=1$，而 $y\notin U$ 时 $f_U(y)=0$，故 $d_{mn}$ 的半径 $1/2$ 球包含于 $U$。于是这族伪度量定义原拓扑并分离点。将其枚举为 $(d_k)$，用 $\sum_k 2^{-k}\min(1,d_k)$ 定义相容度量。若 $X$ 有可数基，将每个基集单列为一层，便应用此结论。

---
