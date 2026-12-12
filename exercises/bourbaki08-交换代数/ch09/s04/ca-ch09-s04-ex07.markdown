## 题面

**第 7 题**

设 A 是一个 Krull 环，P 是其高度 1 素理想的集合。假设对于每个素理想 $p \in P$，环 A/p 是诺特的，并记 K 为 A 的分式域。证明 A 是诺特的。

(设 $\mathfrak{p} \in \mathrm{P}$，且 $x \in \mathbf{K}$ 满足 $v_{\mathfrak{p}}(x) = 1$ 及 $v_{\mathfrak{q}}(x) \leqslant 0$，其中 $\mathfrak{q} \in \mathrm{P} - \{\mathfrak{p}\}$。置 $\mathbf{B} = \mathbf{A}[x]$。则有以下性质：

**(i)** $\mathfrak{p} = x\mathbf{B}\cap \mathbf{A};$

**(ii)** A 到 B 的包含映射通过取商诱导出从 A/p 到 B/xB 的同构；

**(iii)** 对于每个整数 $n \geqslant 0$，环 $\mathbf{B}/x^{n}\mathbf{B}$ 是诺特的；

**(iv)** 对于每个整数 $n \geqslant 0$，环 $\mathbf{A}/(x^n\mathbf{B} \cap \mathbf{A})$ 是诺特的（使用习题 6）；

**(v)** 对于每个整数 $n \geqslant 0$，A-模 $\mathbf{A}/\mathfrak{p}^{(n)}$ 是诺特的。回忆我们定义 $\mathfrak{p}^{(n)} = \mathbf{A} \cap \mathfrak{p}^n\mathbf{A}_{\mathfrak{p}}$（参见 IV，§ 2，习题 18。）

## 解答

Krull 赋值的逼近定理允许选出题述的 $x$（可先对 $x^{-1}$ 指定 $\mathfrak p$ 处为 $-1$、其他处非负）。在 $\mathfrak p$ 处 $A[x]$ 的赋值非负，故对于 $a\in x^nB\cap A$，$v_{\mathfrak p}(a)\ge n$。反之若该不等式成立，则 $a/x^n$ 在 $\mathfrak p$ 处非负，在其他高度 $1$ 处也非负（因为 $x$ 在那里赋值非正）。因此 $a/x^n\in A$。这同时给出 (i) 及
$$
x^nB\cap A=\mathfrak p^{(n)}.
$$
$B/xB$ 由 $A$ 的像生成，核为 $\mathfrak p$，得到 (ii)。$B/x^nB$ 有由 $x^jB$ 所给的有限滤过，每个分次层是 $B/xB$ 的循环商模，故为 Noether 环，得到 (iii)。它是 $A/(x^nB\cap A)$ 上有限的（由 $1,x,\ldots,x^{n-1}$ 生成），习题 6 c) 给出 (iv)；上述交式给出 (v)。

最后，每一非零 $a\in A$ 只在有限多个 $\mathfrak p$ 处有正赋值 $v_{\mathfrak p}(a)$，且
$$
aA=\bigcap_{v_{\mathfrak p}(a)>0}\mathfrak p^{(v_{\mathfrak p}(a))}.
$$
因此 $A/aA$ 嵌入有限个 Noether $A$-模 $A/\mathfrak p^{(v_{\mathfrak p}(a))}$ 的积，自己也是 Noether 模。任意非零理想含某个这样的 $a$，其模 $aA$ 有限生成，所以自身也有限生成。

---
