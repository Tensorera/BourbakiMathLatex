## 题面

**第 25 题**

设 $G$ 是有限维实或复李群. 令 $S \subset L(G)$. 假设 L(G) 是由 S 生成的李代数, 且 S 在伸缩变换下不变.$L(G)$$S$$S$

**(a)** 令 H 为由 exp S 生成的 G 的子群. 证明 H 在 G 中是开的. (令 A 为满足  的 $x \in L(G)$ 的集合, B 为由 A 生成的 L(G) 的向量子空间. 证明 $\exp(Kx) \subset H$$L(G)$[A, S] $\subset A$, 从而 [A, A] $\subset B$. 推出 B 是 L(G) 的子代数, 然后使用 § 4 的命题 3.)$L(G)$

**(b)** 再假设

$$
(x \in S \text {   and   } y \in S) \Rightarrow ((\operatorname{Ad} \exp x) (y) \in S).
$$

则由  生成的  的向量子空间 $\mathbf{V}$ 等于 $\mathbf{L}(\mathbf{G})$$\mathbf{S}$$\mathbf{L}(\mathbf{G})$. (利用 $(a)$, 证明 $[\mathbf{L}(\mathbf{G}), \mathbf{V}] \subset \mathbf{V}$.)

## 解答

**(a)** 令
$$
W=\operatorname{span}_K\{\operatorname{Ad}(h)s:h\in H,\ s\in S\}.
$$
它在 $\operatorname{Ad}(H)$ 下稳定，且含 $S$。若 $s\in S$，由于 $S$ 在伸缩下稳定，$\exp(ts)\in H$ 对所有 $t\in K$。对 $\operatorname{Ad}(\exp(ts))W\subset W$ 在 $t=0$ 微分，因 $W$ 有限维且闭，得 $[s,W]\subset W$。故 $W$ 含所有由 $S$ 的右嵌套括号张成的元素；这些元素由 Jacobi 恒等式张成 $S$ 生成的李代数，故 $W=L(G)$。从上列向量选一组基 $v_i=\operatorname{Ad}(h_i)s_i$。对应一参数子群 $\exp(tv_i)=h_i\exp(ts_i)h_i^{-1}$ 全在 $H$。有限乘积映射 $(t_i)\mapsto\prod_i\exp(t_i v_i)$ 在零点的导数将标准基送到 $v_i$，故可逆。其像含单位邻域且包含于 $H$，所以 $H$ 开。

**(b)** 题设与 $-s\in S$ 表明 $\operatorname{Ad}(\exp s)$ 及其逆均保持 $V=\operatorname{span}S$，故 $\operatorname{Ad}(H)$ 保持 $V$。由 (a)，$H$ 含全体足够小的指数元，对任意 $x\in L(G)$ 沿 $\exp(tx)$ 微分给出 $[x,V]\subset V$。于是 $V$ 是含 $S$ 的李子代数，只能等于 $L(G)$。

---
