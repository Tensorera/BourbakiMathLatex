## 题面

**第 19 题**

**(a)** 设 $\phi: A \to B$ 是一个环同态。证明：设 $\mathfrak{b}$ 是 $B$ 的任意一个理想，则有 $\overline{^a\phi(V(b))} = V(\overline{\phi}^{-1}(b))$ 。

**(b)** 由 (a) 推出：为使 $^{a}\phi(\text{Spec}(B))$ 在 $\text{Spec}(A)$ 中稠密，必须且只需 $\text{Ker}(\phi)$ 是 A 的一个诣零理想。

**(c)** 证明：若每个 $b \in \mathbf{B}$ 都可写成 $b = h\phi(a)$ ，其中 $h$ 在 $\mathbf{B}$ 中可逆，而 $a \in \mathbf{A}$ ，则 $^a\phi$ 是 $\operatorname{Spec}(\mathbf{B})$ 到 $\operatorname{Spec}(\mathbf{A})$ 的一个子空间上的同胚。

## 解答

**(a)** 任意素理想子集的闭包，等于 $V$ 作用于这些素理想的交。对 $V(\mathfrak b)$ 的像，这个交为
$$
\bigcap_{\mathfrak q\supseteq\mathfrak b}\phi^{-1}(\mathfrak q)
=\phi^{-1}(\sqrt{\mathfrak b})
=\sqrt{\phi^{-1}(\mathfrak b)},
$$
故其 $V$ 就是题中所给闭包。

**(b)** 取 $\mathfrak b=0$，闭包为 $V(\ker\phi)$。它等于全谱恰当 $\ker\phi$ 包含于幂零根，也就是其中每个元素均幂零。

**(c)** 若两个 $\mathfrak q$ 收缩相同，则任意 $b=h\phi(a)$ 是否属于它们只取决于 $a$ 是否在共同收缩中，故两素理想相同。又 $D_B(b)=({}^a\phi)^{-1}(D_A(a))$，因此 $D_B(b)$ 在像中对应相对开集。因这些基本开集构成基，连续单射 $({}^a\phi)$ 对其像亦有连续逆。

---
