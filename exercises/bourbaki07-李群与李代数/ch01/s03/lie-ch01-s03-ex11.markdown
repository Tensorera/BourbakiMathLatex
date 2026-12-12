## 题面

**第 11 题**

令$\mathfrak{w}$为 § 1 习题 21 中定义的李 $p$-代数。证明$\mathfrak{w}$的 Killing 形式为零。

## 解答

由 §1 第 21 题，$\operatorname{ad}D_i\operatorname{ad}D_j$ 在基 $D_k$ 中只可能有次数偏移 $i+j-2$，故当 $i+j\ne2$ 时迹为零。$i=j=1$ 时，迹为 $\sum_{k\in\mathbb F_p}(k-1)^2$。$(i,j)=(0,2)$ 时迹为 $\sum_{k\in\mathbb F_p}(k-2)(k+1)$，因越过最高基指标的那项本来也乘以 $k+1=0$；$(2,0)$ 的迹由循环性相同。若 $p\ge5$，对 $\mathbb F_p$ 求和时，这些次数不超过 $2$ 的多项式的和皆为零（常数项乘以 $p$，而一次、二次和均为零）。故 Killing 形式在此特征范围内恒为零。

若按题面包含 $p=2,3$，结论不成立：$\beta(D_1,D_1)=\sum_k(k-1)^2$ 分别等于 $1\in\mathbb F_2$ 和 $2\in\mathbb F_3$。

---
