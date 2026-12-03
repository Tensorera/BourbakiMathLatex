## 题面

给出一个无限序列 $(\mathbf{F}_n)$ 的例子，该序列由某个向量空间 $\mathbf{E}$ 的向量子空间组成，使得 $\operatorname{codim}\left(\bigcap_{n} \mathbf{F}_n\right) > \sum_{n} \operatorname{codim}(\mathbf{F}_n)$ 。（取 $\operatorname{codim}(\mathbf{F}_n) = 1$ 对所有 $n$ 成立，并利用习题 3 $(d)$ 。）

## 解答

取 $E=\mathbf F_2^{\mathbf N}$ 为所有序列的空间，令 $F_n$ 为第 $n$ 坐标为零的子空间。每个 $F_n$ 是余维 $1$ 的超平面，交为 $0$。故右边的基数和为 $\aleph_0$，左边由习题 3(d) 等于 $\dim E=2^{\aleph_0}>\aleph_0$。

---
