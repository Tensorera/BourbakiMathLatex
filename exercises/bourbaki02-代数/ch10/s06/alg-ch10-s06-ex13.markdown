## 题面

设 G 是一个群，H 是 G 的一个子群，M 是一个左 $\mathbf{Z}^{(H)}$ -模，且 N 是一个右 $\mathbf{Z}^{(H)}$ -模。我们赋予群 $\hat{\mathbf{M}} = \operatorname{Hom}_{\mathbf{Z}^{(H)}} (\mathbf{Z}^{(G)}, \mathbf{M})$ （相应地， $\check{\mathbf{N}} = \mathbf{N} \otimes_{\mathbf{Z}^{(H)}} \mathbf{Z}^{(G)})$ 一个左 $\mathbf{Z}^{(G)}$ -模（相应地，右 $\mathbf{Z}^{(G)}$ -模）结构，它是由 $\mathbf{Z}^{(G)}$ 的右模结构导出的。

设 $m:\hat{\mathbf{M}}\to \mathbf{M}$ 和 $n:\mathbf{N}\rightarrow \check{\mathbf{N}}$ 为 $\mathbf{Z}^{(\mathrm{H})}$ -同态，使得 $m(u) = u(1)$ （对 $u\in \hat{\mathbf{M}}$ ）以及

$$
n (x) = x \otimes 1 \quad \text { for } \quad x \in \mathbf {N}  ,
$$

并设 $i: H \to G$ 是典范嵌入。证明复合同态

$$
\hat {i} ^ {q}: \mathrm{H} ^ {q} (\mathrm{G}, \hat {\mathrm{M}}) \xrightarrow {i ^ {q}} \mathrm{H} ^ {q} (\mathrm{H}, \hat {\mathrm{M}}) \xrightarrow {\mathrm{H} ^ {q} (\mathrm{H} , m)} \mathrm{H} ^ {q} (\mathrm{H}, \mathrm{M})
$$

和

$$
\check {i} _ {q}: \mathrm{H} _ {q} (\mathrm{H}, \mathrm{N}) \xrightarrow {\mathrm{H} ^ {q} (\mathrm{H} , n)} \mathrm{H} _ {q} (\mathrm{H}, \check {\mathrm{N}}) \xrightarrow {i _ {q}} \mathrm{H} _ {q} (\mathrm{G}, \check {\mathrm{N}})
$$

对所有 $q \geqslant 0$ 都是同构。

## 解答

记 $A=\mathbb Z[G],B=\mathbb Z[H]$，取平凡左 $A$-模的投射分解 $L$。因 $A$ 是自由左 $B$-模，限制后的 $L$ 也是平凡左 $B$-模的投射分解。因此
$$
\operatorname{Hom}_A(L,\widehat M)\simeq\operatorname{Hom}_B(L,M),\qquad
(N\otimes_B A)\otimes_A L\simeq N\otimes_B L
$$
都是复形同构，分别由求值于 $1$ 及张量结合律给出。限制 $i^q$ 可用 $L$ 的限制复形计算，此时就是把 $A$-线性映射看成 $B$-线性映射，所以第一个同构在同调上正是 $\hat i^q$。对第二个同构取逆，公式是 $n\otimes l\mapsto(n\otimes1)\otimes l$；它就是先经系数映射 $n$ 再由 $H$ 到 $G$ 的链映射，故在同调上为 $\check i_q$。因此两者各次均同构。

---
