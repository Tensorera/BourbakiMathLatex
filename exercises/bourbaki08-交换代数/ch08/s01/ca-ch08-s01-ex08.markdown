## 题面

**第 8 题**

令 X 为拓扑空间。证明映射 $x \mapsto \dim_x(X)$ 从 X 到 $\overline{\mathbf{R}}$ 是上半连续的。

## 解答

局部维数 $\dim_x X$ 是 $x$ 的开邻域的维数之下确界。若 $\dim_x X<a$，可以选择 $x$ 的开邻域 $U$ 使 $\dim U<a$。则 $U$ 本身也是其中每个 $y$ 的开邻域，所以 $\dim_y X\le\dim U<a$。因此集合 $\{x:\dim_x X<a\}$ 开，正是上半连续性。

---
