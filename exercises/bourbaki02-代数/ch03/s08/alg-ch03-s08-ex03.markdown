## 题面

证明恒等式

$$
\left| \begin{array}{cccccc} x _ {1} & y _ {1} & \alpha_ {1 3} & \alpha_ {1 4} & \ldots & \alpha_ {1 n} \\ \lambda_ {1} x _ {2} & x _ {2} & y _ {2} & \alpha_ {2 4} & \ldots & \alpha_ {2 n} \\ \lambda_ {1} \lambda_ {2} x _ {3} & \lambda_ {2} x _ {3} & x _ {3} & y _ {3} & \ldots & \alpha_ {3 n} \\ \cdot & \cdot & \cdot & \cdot & \cdot & \cdot \\ \lambda_ {1} \lambda_ {2} \ldots \lambda_ {n - 1} x _ {n} & \lambda_ {2} \ldots \lambda_ {n - 1} x _ {n} & \lambda_ {3} \ldots \lambda_ {n - 1} x _ {n} & \lambda_ {4} \ldots \lambda_ {n - 1} x _ {n} & \ldots & x _ {n} \\ \end{array} \right| = (x _ {1} - \lambda_ {1} y _ {1}) (x _ {2} - \lambda_ {2} y _ {2}) \ldots (x _ {n - 1} - \lambda_ {n - 1} y _ {n - 1}) x _ {n}.
$$

推导出以下恒等式：

$$
\left| \begin{array}{c c c c c} 1 & 1 & 1 & \dots & 1 \\ b _ {1} & a _ {1} & a _ {1} & \dots & a _ {1} \\ b _ {1} & b _ {2} & a _ {2} & \dots & a _ {2} \\ \cdot & \cdot & \cdot & \cdot & \cdot \\ b _ {1} & b _ {2} & b _ {3} & \dots & a _ {n} \end{array} \right| = (a _ {1} - b _ {1}) (a _ {2} - b _ {2}) \dots (a _ {n} - b _ {n})
$$

$$
\left| \begin{array}{c c c c c} a _ {1} b _ {1} & a _ {1} b _ {2} & a _ {1} b _ {3} & \ldots & a _ {1} b _ {n} \\ a _ {1} b _ {2} & a _ {2} b _ {2} & a _ {2} b _ {3} & \ldots & a _ {2} b _ {n} \\ a _ {1} b _ {3} & a _ {2} b _ {3} & a _ {3} b _ {3} & \ldots & a _ {3} b _ {n} \\ \cdot \cdot & \cdot \cdot & \cdot \cdot & \cdot \cdot & \cdot \cdot \\ a _ {1} b _ {n} & a _ {2} b _ {n} & a _ {3} b _ {n} & \ldots & a _ {n} b _ {n} \end{array} \right| = a _ {1} b _ {n} (a _ {2} b _ {1} - a _ {1} b _ {2}) \ldots (a _ {n} b _ {n - 1} - a _ {n - 1} b _ {n})
$$

$$
\left| \begin{array}{cccccc} a _ {2} a _ {3} \ldots a _ {n} & a _ {3} a _ {4} \ldots a _ {n} b _ {1} & a _ {4} \ldots a _ {n} b _ {1} b _ {2} & \ldots & b _ {1} b _ {2} b _ {3} \ldots b _ {n - 1} \\ b _ {2} b _ {3} \ldots b _ {n} & a _ {3} a _ {4} \ldots a _ {n} a _ {1} & a _ {4} \ldots a _ {n} a _ {1} b _ {2} & \ldots & a _ {1} b _ {2} b _ {3} \ldots b _ {n - 1} \\ a _ {2} b _ {3} \ldots b _ {n} & b _ {3} b _ {4} \ldots b _ {n} b _ {1} & a _ {4} \ldots a _ {n} a _ {1} a _ {2} & \ldots & a _ {1} a _ {2} b _ {3} \ldots b _ {n - 1} \\ \cdot & \cdot & \cdot & \cdot & \cdot \\ a _ {2} a _ {3} \ldots b _ {n} & a _ {3} a _ {4} \ldots b _ {n} b _ {1} & a _ {4} \ldots b _ {n} b _ {1} b _ {2} & \ldots & a _ {1} a _ {2} a _ {3} \ldots a _ {n - 1} \\ \end{array} \right| = (a _ {1} a _ {2} \ldots a _ {n} - b _ {1} b _ {2} \ldots b _ {n}) ^ {n - 1}.
$$

$$
\left| \begin{array}{c c c c c c} x & a _ {1} & a _ {2} & \ldots & a _ {n - 1} & 1 \\ a _ {1} & x & a _ {2} & \ldots & a _ {n - 1} & 1 \\ a _ {1} & a _ {2} & x & \ldots & a _ {n - 1} & 1 \\ . & . & . & . & . & . \\ a _ {1} & a _ {2} & a _ {3} & \ldots & x & 1 \\ a _ {1} & a _ {2} & a _ {3} & \ldots & a _ {n} & 1 \end{array} \right| = (x - a _ {1}) (x - a _ {2}) \ldots (x - a _ {n})
$$

$$
\begin{array}{r l} & {\left| \begin{array}{l l l l l} x & a _ {1} & a _ {2} & \ldots & a _ {n} \\ a _ {1} & x & a _ {2} & \ldots & a _ {n} \\ a _ {1} & a _ {2} & x & \ldots & a _ {n} \\ \cdot & \cdot & \cdot & \cdot & \cdot \\ a _ {1} & a _ {2} & a _ {3} & \ldots & x \end{array} \right|} \\ & {\qquad = (x + a _ {1} + a _ {2} + \dots + a _ {n}) (x - a _ {1}) (x - a _ {2}) \ldots (x - a _ {n})} \end{array}
$$

（将最后一个行列式化简为前一个行列式）。

## 解答

**总公式。** 从 $j=1$ 到 $n-1$ 依次做 $C_j\gets C_j-\lambda_j C_{j+1}$，每次所用的第 $j+1$ 列还未修改。在第 $j$ 列的严格对角线以下，两项完全抵消；其对角元变为 $x_j-\lambda_j y_j$。最后一列的对角元仍为 $x_n$。新矩阵上三角，得到所给乘积。

**首行全为 $1$ 的式子。** 从右到左做 $C_{j+1}\gets C_{j+1}-C_j$。得到下三角矩阵，对角元为 $1,a_1-b_1,\ldots,a_n-b_n$，因原矩阵在第 $i+1$ 行从第 $i+1$ 列到末尾都是 $a_i$。

**对称的 $a_{\min(i,j)}b_{\max(i,j)}$ 矩阵。** 先在诸参数的有理函数域工作，取总公式中的 $\lambda_j=a_j/a_{j+1}$。对角元为 $a_jb_j$，上邻元为 $a_jb_{j+1}$，故第 $j$ 个因子变为 $(a_j/a_{j+1})(a_{j+1}b_j-a_jb_{j+1})$。连乘再乘 $a_nb_n$ 即得所示结果。两边是多项式，因此可在任意交换环特化。

**循环乘积矩阵。** 令 $A_0=\prod_i a_i,\ B_0=\prod_i b_i$。仍先在有理函数域内，按第 $j$ 列提出 $d_j=(\prod_{k>j}a_k)(\prod_{k<j}b_k)$，按第 $i$ 行提出 $r_i=\prod_{k<i}(a_k/b_k)$。逐项比较可见剩余矩阵在 $i\le j$ 时为 $1$，在 $i>j$ 时为 $B_0/A_0$。自底向上将每行减去上一行，除第一行外仅在第 $i-1$ 列有非零项 $B_0/A_0-1$。展开可得行列式 $(1-B_0/A_0)^{n-1}$。又 $\prod_j d_j\prod_i r_i=A_0^{n-1}$，所以原行列式为 $(A_0-B_0)^{n-1}$。这同样是可特化的多项式恒等式。

**加末列 $1$ 的式子。** 自上而下对第 $i$ 行减去原第 $i+1$ 行，$1\le i\le n$。前 $n$ 行的末列变零，且在前 $n$ 列中构成以 $x-a_i$ 为对角元的上三角矩阵。沿末列展开得 $\prod_{i=1}^n(x-a_i)$。

**最后一式。** 把末列换成全部列之和，行列式不变。各行的和均为 $x+\sum_i a_i$，提出此公因子，便得到上一种末列为 $1$ 的矩阵。

---
