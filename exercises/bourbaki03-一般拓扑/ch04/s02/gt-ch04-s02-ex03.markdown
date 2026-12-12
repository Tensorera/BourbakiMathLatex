## 题面

设 $(\mathbf{I}_n)$ 是 $\mathbf{R}$ 中非空开区间的一个无穷序列，满足 $\overline{\mathbf{I}}_n \cap \overline{\mathbf{I}}_m = \emptyset$ （ $m \neq n$ ）。试证：诸 $\mathbf{I}_n$ 的并的余集是一个完备集（第一章，§ 2，第 6 节）；特别地，Cantor 三分集是完备集。

## 解答

记 $K=\mathbb R\setminus\bigcup_n I_n$，它闭。若 $x\in K$ 孤立，则某个 $(x-\varepsilon,x)$ 与 $(x,x+\varepsilon)$ 都落在该并中。各半区间连通，而 $I_n$ 两两不交，故每个半区间都包含在某一个 $I_n$ 内。若是同一 $I_n$，它作为区间还含 $x$，矛盾；若是不同的两个，它们的闭包均含 $x$，也矛盾。所以 $K$ 无孤立点，即完美。Cantor 三分集的补集分量（包括两个外侧射线）正是两两闭包不交的这类开区间，故亦完美。

---
