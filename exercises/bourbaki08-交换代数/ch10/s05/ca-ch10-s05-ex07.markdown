## 题面

**第 7 题**

设 A 为环，B 为一个 A-代数；假设 A-模 B 是有限型自由的。在以下习题中，用 B* 表示 A-模 Hom $_{A}$(B, A)，并赋予其自然的 B-模结构。

**a)** 设 $(e_i)_{i\in I}$ 为 A-模 B 的一个基，$(e_i^*)_{i\in I}$ 为 $\mathbf{B}^*$ 的对偶基。证明 $\mathrm{Tr}_{\mathrm{B / A}}$（$\mathbf{B}^*$ 的元素，A, III, 第~110 页）等于 $\sum_{j}e_{i}e_{i}^{*}$。

**b)** 假设 B-模 $B^{*}$ 是秩 1 自由的；设 $\ell$ 为构成该模的一个基的元素，$\delta$ 为 B 中使 $Tr_{B/A} = \delta\ell$ 的元素。B 的理想 $\delta B$ 不依赖于 $\ell$ 的选取；称之为 B 在 A 上的微差理想。证明 $N_{B/A}(\delta)$ 是 B 在 A 上的判别式理想的一个生成元（A, III, 第 115 页；计算 B 的基（$e_{i}$）在 $\Lambda$ 上的判别式，利用 $\delta$ 在此基下的乘法矩阵）。

## 解答

**a)** 左乘 $b$ 在基 $(e_i)$ 中的第 $i$ 个对角项为 $e_i^*(be_i)$，故 $\operatorname{Tr}(b)=\sum_i(e_i e_i^*)(b)$。

**b)** 换一个 $B$-基仅把 $\ell$ 乘一个单位，故 $\delta B$ 独立。$B\to B^*$ 的映射 $b\mapsto b\ell$ 是同构，故 Gram 矩阵 $(\ell(e_i e_j))$ 的行列式在 $A$ 中为单位。迹 Gram 矩阵对应于先乘 $\delta$ 再用此同构，其行列式为前述单位与 $\det(m_\delta)=N_{B/A}(\delta)$ 的乘积，故生成同一判别式理想。

---
