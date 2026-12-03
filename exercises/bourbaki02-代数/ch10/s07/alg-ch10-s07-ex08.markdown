## 题面

我们沿用习题 7 的记号；我们假设 $k$ -模 A 与 A' 是投射的。

a) 我们假设有 $\mathrm{Tor}_{i}^{k}(\mathbf{M},\mathbf{M}^{\prime}) = 0$ （其中 $i > 0$ ）。证明映射 $b\mapsto b\vee 1_{\mathbf{M}'}$ 定义了一个零次的分次 $k$ -同态，从 $\operatorname{Ext}_{\mathbf{A}}(\mathbf{M},\mathbf{N})$ 到 $\operatorname{Ext}_{\mathbf{B}}(\mathbf{M}\otimes_{k}\mathbf{M}',\mathbf{N}\otimes_{k}\mathbf{M}')$ ，它在零次诱导出典范同态 $b\mapsto b\otimes 1_{\mathbf{M}'}$ 。

b) 我们假设 k-模 M' 是平坦的。设

$$
0 \rightarrow \mathrm{N} \rightarrow \mathrm{R} _ {n} \rightarrow \dots \rightarrow \mathrm{R} _ {1} \rightarrow \mathrm{M} \rightarrow 0
$$

是 A-模的一个正合列，其类为 $b \in \operatorname{Ext}_{\mathbf{A}}^{n}(\mathbf{M}, \mathbf{N})$ 。证明 B-模的正合列

$$
0 \rightarrow \mathrm{N} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow \mathrm{R} _ {n} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow \dots \rightarrow \mathrm{R} _ {1} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow \mathrm{M} \otimes_ {k} \mathrm{M} ^ {\prime} \rightarrow 0
$$

具有类 $b \vee 1_{\mathbf{M}'}$ （在 $\operatorname{Ext}_{\mathbf{B}}^{n}(\mathbf{M} \otimes_{k} \mathbf{M}', \mathbf{N} \otimes_{k} \mathbf{N}')$ 中）。

c) 我们假设 k-模 M、M'、N、N' 都是平坦的。证明我们有：

$$
b \vee b ^ {\prime} = (b \vee 1 _ {N ^ {\prime}}) \circ (1 _ {M} \vee b ^ {\prime}) = (- 1) ^ {p q} (1 _ {N} \vee b ^ {\prime}) \circ (b \vee 1 _ {M ^ {\prime}})
$$

对于 $b \in \operatorname{Ext}_{\mathbf{A}}^{p}(\mathbf{M}, \mathbf{N})$ ， $b' \in \operatorname{Ext}_{\mathbf{A}'}^{q}(\mathbf{M}', \mathbf{N}')$ 。

## 解答

**a)** 这是上一题的外积令第二因子为恒等零度上链后的情形，保持次数且 $k$-线性。零度外积由两个普通模同态的张量给出，所以是 $b\otimes1_{M'}$。

**b)** 平坦性保证扩张列张量后仍正合。用一个 $M$ 的投射分解依次提升到该扩张的各项；在最后的核处得到代表 $b$ 的度 $n$ 上循环 $P_n\to N$。这些提升张量 $M'$ 后，仍计算张量后的扩张类。再从投射分解 $P\otimes P'$ 通过 $P'\to M'$ 比较到 $P\otimes M'$，所得上链恰是原上链与 $P'_0\to M'$ 的张量。因此该类是 $b\vee1_{M'}$。靶系数应为 $N\otimes M'$，与实际写出的扩张首项一致。

**c)** 可用投射分解间的分次链映射代表 Ext 类，复合计算 Yoneda 乘积。张量中先施第二因子、再施第一因子的复合正是外积；反过来这两个分别作用于一边的分次映射交换时产生 $(-1)^{pq}$，即分次张量的交错法则。更具体地，对次数为 $p,q$ 的 $f,g$，总复形上 $(f\otimes1)(1\otimes g)$ 与 $(1\otimes g)(f\otimes1)$ 之差就是在同一双次数交换这两映射所得的 $(-1)^{pq}$。当第一或第二变元需重取分解时，由比较映射的同伦唯一性可用同一计算。平坦性保证这些总复形均比较到正确的张量模。于是
$$
b\vee b'=(b\vee1_{N'})\circ(1_M\vee b')
=(-1)^{pq}(1_N\vee b')\circ(b\vee1_{M'}).
$$

---
