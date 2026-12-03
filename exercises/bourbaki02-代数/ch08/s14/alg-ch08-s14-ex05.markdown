## 题面

设 K 是一个交换域，V 是 K 上一个维数为 n 的向量空间，W 是 V 的一个异于 $\{0\}$ 与 V 的子空间。用 a 表示代数 $A = \operatorname{End}_{K}(V)$ 中由满足 $\operatorname{Im} u \subset W \subset \operatorname{Ker} u$ 的自同态 u 组成的子集，用 B 表示 A 的子代数 $K + a$。证明 B 是 A 的一个极大交换子代数，它不是半单的，且它在 K 上的次数可以 > n。

## 解答

取补空间 $U$，使 $V=W\oplus U$，记 $p=\dim W>0$、$q=\dim U>0$。相对于此分解，
$$
\mathfrak a=\left\{\begin{pmatrix}0&H\\0&0\end{pmatrix}:H\in\operatorname{Hom}_K(U,W)\right\}.
$$
它非零且 $\mathfrak a^2=0$，所以 $B=K\cdot1+\mathfrak a$ 交换而非半单。

设块矩阵 $S=\left(\begin{smallmatrix}P&Q\\R&T\end{smallmatrix}\right)$ 与 $\mathfrak a$ 中所有元素交换。逐块比较给出 $HR=RH=0$、$PH=HT$ 对每个 $H$ 成立。取各矩阵单位为 $H$，第一组等式迫使 $R=0$，第二组迫使 $P,T$ 都是标量且标量相同：非对角坐标先分别消失，再比较对角坐标。$Q$ 无限制。故 $\mathfrak a$ 在 $A$ 中的交换子正是 $B$，$B$ 的交换子也就是 $B$，因而它是极大交换子代数。其维数为 $1+pq$，而 $n=p+q$。只要 $p,q\ge2$，就有 $1+pq-n=(p-1)(q-1)>0$。

---
