## 题面

设 $f$ 是集 $\mathbf{X}$ 到集 $\mathbf{X}'$ 中的一个映射。则 $f$ 是单射的充要条件是：对每个滤子基 $\mathfrak{B}$（$\mathbf{X}$ 上的），$(f\overline{f}^{1}(\mathfrak{B}))$ 是一个与 $\mathfrak{B}$ 等价的滤子基。

## 解答

式子按定义域理解为 $f^{-1}(f(\mathfrak B))$，即逐一取 $f^{-1}(f(B))$。若 $f$ 单射，每项恰等于 $B$。若不单射，取 $x\ne y$ 且 $f(x)=f(y)$，令 $\mathfrak B=\{\{x\}\}$。拉回的像含 $y$，所得的单元基不生成点 $x$ 的主滤子，故不等价。

---
