## 题面

假设环 A 是交换的。

设 G 为一个群，K 为一个单纯复形（X，第 177 页，习题 19）。G 在 K 上的作用是从 G 到由 K 到自身的双射单纯映射组成的群的一个同态。a) G 在 K 上的作用定义了 G 在 A-模 S(K, A) 上的作用（同上）；证明该作用使 S(K, A) 成为 A $^{(G)}$ -模的一个复形。

b) 假设 G 在 K 的底集合上自由作用。证明 A $^{(G)}$ -模 S $_{n}$ (K, A) 是自由的。

c) 假设单纯复形 K 是锥形的。证明 $\mathbf{A}^{(\mathbf{G})}$ -复形 $\mathbf{S}(\mathbf{K},\mathbf{A})$ 定义了 A 的一个左分解，其中 A 配备了 $\mathbf{A}^{(\mathbf{G})}$ -模结构，使得 $e_g a = a$ 对所有 $g \in \mathbf{G}$ , $a \in \mathbf{A}$ 成立。

d) 设 $|\mathbf{G}|$ 为单纯复形 $(\mathbf{G},\mathcal{F})$ ，其中 $\mathcal{F}$ 是 G 的有限子集组成的集合。群 G 通过左平移作用在单纯复形 $|\mathbf{G}|$ 上；证明 $\mathbf{A}^{(\mathbf{G})}$ -复形 S(| G|, A) 是 $\mathbf{A}^{(\mathbf{G})}$ -模 A 的一个自由分解。

e) 设 $\mathbf{B}(\mathbf{A}^{(G)},\mathbf{A})$ 为 $\mathbf{A}^{(G)}$ -模 A 的标准分解；对 $n\geqslant 0$ ， $\mathbf{A}^{(G)}$ -模 $\mathbf{B}_n(\mathbf{A}^{(G)},\mathbf{A})$ 等同于 $(\mathbf{A}^{(G)})^{\otimes (n + 1)}$ 。证明 A-线性同态 $u:\mathrm{S}(|\mathrm{G}|,\mathrm{A})\to \mathrm{B}(\mathrm{A}^{(G)},\mathrm{A})$ （定义为

$$
u \left(g _ {0}, \dots , g _ {n}\right) = g _ {0} \otimes g _ {0} ^ {- 1} g _ {1} \otimes \dots \otimes g _ {n - 1} ^ {- 1} g _ {n} \quad \text { for } g _ {0}, \dots , g _ {n} \text { in } G,
$$

）是 $A^{(G)}$ -复形之间的一个同构。

## 解答

a) 对单形的各顶点同时左作用，和删去位置交换，故 $d$ 是群代数线性的。

b) 有顶点的有序单形如被 $g$ 固定，则第一顶点被固定，所以 $g=1$。每轨选一个代表，轨道的自由 $A$-模同构于 $A[G]$ 的左正则模，各轨直和给出自由性。

c) 系数和增广到平凡模 $A$ 是 $A[G]$-线性的。前插锥点给增广链复形一个 $A$-线性收缩，故其底层序列正合，随即作为 $A[G]$-序列正合。

d) $G$ 的平移自由，且所有有限子集都是面，故 b)、c) 适用。

e) 逆映射把 $(h_0,\ldots,h_n)$ 送到 $(h_0,h_0h_1,\ldots,h_0\cdots h_n)$，所以是逐次双射。平移只改变第一差分因子 $g_0$，故 $A[G]$-线性。删去 $g_i$ 对 $i<n$ 恰乘合第 $i,i+1$ 个差分因子；删去 $g_n$ 恰在最后一个因子应用增广。符号逐项等于标准分解的符号。

---
