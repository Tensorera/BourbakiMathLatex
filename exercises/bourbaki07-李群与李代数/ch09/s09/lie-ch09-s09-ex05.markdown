## 题面

**第 5 题**

设 G 是一个李群，H 是 G 的一个紧子群。假定存在 G 在一个有限维实向量空间上的一个忠实线性表示 $\rho: G \to \mathbf{GL}(V)$。

**a)** 证明存在表示 $\sigma$（$\mathbf{GL}(\mathrm{V})$ 在一个有限维实向量空间 W 上的）、V 上一个分离的正二次型 q 以及 W 中的一个向量 w，使得 $\rho(\mathrm{H}) = \mathbf{O}(q) \cap \mathrm{F}_{w}$，其中 $F_{w}$ 是 w 在 $\mathbf{GL}(\mathrm{V})$ 中的稳定子群（选取一个在 H 下不变的二次型 q 以及 $\mathbf{O}(q)$ 的一个使 $\rho(\mathrm{H})$ 为一点的稳定子群的表示（节 2 的推论 2），然后应用习题 3 c)）。

**b)** 由 a) 推出，存在一个有限维实向量空间 E、G 在 E 上的一个表示以及一个以 H 为稳定子群的向量 $e \in E$（取 $E = W \oplus Q$，其中 Q 是 V 上二次型组成的空间，且 $e = (w, q)$）。

## 解答

**(a)** 对 $V$ 上任一正定二次型按 $H$ 平均，得到 $\rho(H)$ 不变的正定二次型 $q$。在紧 Lie 群 $O(q)$ 中，$\rho(H)$ 为闭子群。由第 2 号推论 2，存在 $O(q)$ 的有限维表示和一点 $w_0$，其固定子恰为 $\rho(H)$。对 $O(q)\subset\operatorname{GL}(V)$ 应用第 3 题 (c)，把该表示等变地嵌入 $\operatorname{GL}(V)$ 的有限维表示 $(W,\sigma)$。令 $w$ 为 $w_0$ 的像，则 $O(q)\cap F_w=\rho(H)$。

**(b)** 在二次型空间 $Q$ 上取作用 $(a\cdot q')(v)=q'(a^{-1}v)$，其点 $q$ 的固定子为 $O(q)$。令 $G$ 通过 $\rho$ 作用在 $E=W\oplus Q$ 上，取 $e=(w,q)$。由 (a)，固定 $e$ 的元素恰满足 $\rho(g)\in\rho(H)$；忠实性给出 $G_e=H$。

---
