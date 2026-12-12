## 题面

**第 12 题**

设 A 为整闭 Noether 整环，M、N 为两个同秩 r 的无扭有限生成 A-模，且 $N \subset M$；设 $j: N \to M$ 为典范单射。

**(a)** 证明对所有 $k$，$\bigwedge^{k}j\colon\bigwedge^{k}\mathrm{N}\to\bigwedge^{k}\mathrm{M}$ 是伪单射的，$\operatorname{Coker}\left(\bigwedge^{k}j\right)$ 是扭 A-模，且：

$$
\chi \left(\operatorname{Coker} \left(\bigwedge^ {k} j\right)\right) = \binom {r - 1} {k - 1} \chi (\operatorname{Coker} j).
$$

**(b)** 利用 (a) 证明：若 M 是无扭有限生成 A-模，则 $\bigwedge^{k}\mathbf{M}$ 的扭子模对所有 $k$ 都是伪零的，且

$$
c \left(\bigwedge^ {k} \mathbf {M}\right) = \binom {r - 1} {k - 1} c (\mathbf {M}),
$$

其中 $\mathbf{M}$ 的秩为 $r$；特别地，$c\left(\bigwedge^{r}\mathbf{M}\right) = c(\mathbf{M})$。

## 解答

**(a)** 在泛域上 $j$ 是同构，因此其外幂的余核为挠模。每个高度一局部环是离散赋值环，两个局部格自由，可取基使 $j_{\mathfrak p}$ 对角，元素为 $\pi^{a_1},\ldots,\pi^{a_r}$，$a_i\ge0$。故局部外幂映射单射，其对角元为 $\pi^{\sum_{i\in I}a_i}$，$I$ 跑遍 $k$ 元子集。每个 $a_i$ 恰出现 $\binom{r-1}{k-1}$ 次，余核的局部长度为这个数乘 $j_{\mathfrak p}$ 余核的长度。故外幂核伪零，且得到所求除子等式。$k=0$ 或 $k>r$ 时直接得到零余核。

**(b)** $\bigwedge^k M$ 的挠子模在每个高度一局部环上为零，因为 $M_{\mathfrak p}$ 自由。取一个与 $M$ 同秩的自由子格 $L$。$\bigwedge^k L\to\bigwedge^k M$ 泛域上单射，且源无挠，所以单射；商为挠模。由除子类的定义 $c(M)=-[\chi(M/L)]$，对外幂用同一定义并应用 (a)，得到
$$
c(\bigwedge^k M)=\binom{r-1}{k-1}c(M).
$$
特别取 $k=r$，系数为一。零秩格为零模，$k=0$ 时外幂为 $A$，类为零。

---
