## 题面

**第 18 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

**a)** 设 L 是一个（交换）域。设 G 是 L 的一个自同构群，K 是 G 的不变量域。则 G 的每个元素 g 都（经由 W(g)）作用在 W(L) 上，且对每个整数 $n \geqslant 1$，也作用在 $W_{n}(L)$ 上。W(L)（相应地，$W_{n}(L)$）中在 G 的作用下不变的元素所成的集合是 W(K)（相应地，$W_{n}(K)$）。

**b)** 假设 L 是 K 的有限伽罗瓦扩张，并以 $\mathbf{Z}[G]$ 表示（有限）群 G 在 $\mathbf{Z}$ 上的代数。对每个 $\mathbf{Z}$ -模 M，以 $M^{G}$ 表示 $\mathbf{Z}[G]$ -模 $\operatorname{Hom}_{\mathbf{Z}}(\mathbf{Z}[G], M)$（赋以其自然的左 $\mathbf{Z}[G]$ -模结构）。证明 $\mathbf{Z}[G]$ -模 W(L)（相应地，W $_{n}$ (L)）同构于 W(K) $^{G}$（相应地，W $_{n}$ (K) $^{G}$）。由此推出我们有

$$
\mathrm{H} ^ {i} (\mathrm{G}, \mathrm{W} (\mathrm{L})) = 0 \quad (\text { resp. } \mathrm{H} ^ {i} (\mathrm{G}, \mathrm{W} _ {n} (\mathrm{L})) = 0)
$$

对每个整数 $i > 0$。（利用正规基定理，见 A, V, 第 70 页，定理 6 以及 A, X, 第 111 至 113 页。）

## 解答

**a)** $W$ 的自然性给逐坐标的 $G$ 作用。一个向量不变当且仅当每个坐标在 $K=L^G$ 中，给出无限与截断两种等式。

**b)** 若 $\operatorname{char}K\ne p$，鬼映射给 $W(L)\simeq L^{\mathbf N}$ 和 $W_n(L)\simeq L^n$，与系数环及 $G$ 作用相容。普通正规基逐项使用，即给所需的同构。

若 $\operatorname{char}K=p$，取普通正规基 $\{g(\theta):g\in G\}$。对每个 $i\ge0$，$\{g(\theta)^{p^i}\}$ 仍为正规基：判定基的矩阵 $(h(g(\theta)))_{h,g\in G}$ 非奇异（由可分扩张的不同嵌入给出的张量分解），逐项取 $p^i$ 次幂只把行列式取同一幂。考虑
$$
W(K)^{(G)}\longrightarrow W(L),\qquad
(a_g)_g\longmapsto\sum_g a_g\,\tau(g(\theta))
$$
左边此处取置换基版本的直和模。它按坐标滤链相容；在第 $i$ 个过滤商上，乘 $\tau(g(\theta))$ 使坐标乘 $g(\theta)^{p^i}$，故该次映射为同构。有限截断按短正合列归纳即为同构，取相容逆极限得无限版。$G$ 有限，置换基的直和模可规范与余诱导模 $\operatorname{Hom}_{\mathbf Z}(\mathbf Z[G],W(K))$ 识别（把基向量对应到相应的指标函数）；截断亦然。余诱导模由 Shapiro 引理在正次数没有群上同调，得到消失。

---
