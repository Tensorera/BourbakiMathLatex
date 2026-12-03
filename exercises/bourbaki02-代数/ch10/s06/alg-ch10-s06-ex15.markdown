## 题面

设G是一个群，k是一个交换域；我们赋予 k 由 G 的平凡作用导出的 $\mathbf{Z}^{(\mathbf{G})}$ -模结构以及 $k^{(\mathbf{G})}$ -模结构。

a) 证明群 $\mathrm{H}^q (\mathbf{G},k)$ 同构于 $\operatorname {Ext}_{k(\mathbf{G})}^{q}(k,k)$ （对所有 $q\geqslant 0$ ），因此具有 $k$ -向量空间的结构；我们用 $h^q (\mathbf{G},k)$ 表示它在 $k$ 上的维数

b) 假设群 G 具有由 d 个生成元和 r 个关系定义的一个表示（1，第 86 页）。证明以下不等式

$$
d \geqslant h ^ {1} (\mathbf {G}, k) \quad \text { and } \quad r \geqslant h ^ {2} (\mathbf {G}, k)
$$

（使用习题3，d），第179页）。

## 解答

**(a)** 取平凡 $\mathbb Z[G]$-模的标准自由分解。其增广复形作为阿贝尔群分裂正合（插入一个顶点给出收缩），故与 $k$ 张量仍正合，成为平凡 $k[G]$-模 $k$ 的自由分解。标量扩张的伴随把两个计算上同调的 Hom 复形识别，给出所需 $k$-线性结构。

**(b)** 平凡系数时，一上循环就是群同态 $G\to(k,+)$，一余边界为零。一个这样的同态由其在 $d$ 个生成元上的值决定，故 $h^1\le d$。取该表示给出的自由群 $F$ 与关系正规闭包 $R$，使 $G=F/R$。第 11 题的五项正合列给出
$$
\operatorname{Hom}(R,k)^G\longrightarrow H^2(G,k)\longrightarrow H^2(F,k)=0 ,
$$
最后为零用第 5 题。共轭不变的同态由它在 $r$ 个正规生成元上的值决定，因为任一元素是其共轭与逆元的乘积。故 $\dim_k H^2(G,k)\le r$。

---
