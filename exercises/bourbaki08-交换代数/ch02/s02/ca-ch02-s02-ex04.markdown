## 题面

**第 4 题**

设 $S = \mathbf{Z}^*$ ，$M$ 是具有无穷基的自由 $\mathbf{Z}$ -模。证明典范映射 $S^{-1}\operatorname{End}_{\mathbf{Z}}(M) \to \operatorname{End}_{S^{-1}\mathbf{Z}}(S^{-1}M)$ 不是满射的。由此并借助习题 3，给出一个 $\mathbf{Z}$ -模 $M$ 的例子，使典范映射 $S^{-1}\operatorname{End}_{\mathbf{Z}}(M) \to \operatorname{End}_{S^{-1}\mathbf{Z}}(S^{-1}M)$ 既非单射也非满射。

## 解答

令 $e_1,e_2,\ldots$ 是 $M$ 的基中选出的一列不同元素。定义 $\mathbb Q$-线性自同态 $v$，令 $v(e_n)=2^{-n}e_n$，其余基向量映为零。若它来自 $u/s$，其中 $u\in\operatorname{End}_{\mathbb Z}(M)$ 且 $s\ne0$，则每个 $s2^{-n}$ 都应为整数，矛盾。因此典范映射不满射。

把这个自由模记作 $F$，取练习 3 的模 $T$，并设 $M=F\oplus T$。投影至 $T$ 的自同态的类仍非零（无非零整数湮灭它），却在局部化后为零。因此不单射。又 $S^{-1}M=S^{-1}F$，对任一 $M$ 的自同态，先限制到 $F$ 再投影到 $F$，这个整数自同态在局部化后给出同一个作用。故前述 $v$ 仍不能由 $M$ 的自同态除以某个整数得到，映射也不满射。

---
