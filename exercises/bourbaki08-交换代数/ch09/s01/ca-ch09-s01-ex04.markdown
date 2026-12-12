## 题面

**第 4 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是一个环，$\boldsymbol{a} = (a_n)_{n \in \mathbb{N}}$ 是 W(A) 的一个元素，$\boldsymbol{a}^{(p)}$ 是 W(A) 中的元素 $(a_n^p)_{n \in \mathbb{N}}$。令

$$
\boldsymbol {b} = (b _ {n}) _ {n \in \mathbb {N}} = p. \boldsymbol {a} - \mathrm{V} \boldsymbol {a} ^ {(p)}.
$$

证明我们有 $b_n - pa_n \in p^{p-1} \mathbf{A}$（对每个 $n \in \mathbf{N}$）。（化归为 $\mathbf{A} = \mathbf{Z}[(\mathbf{X}_n)_{n \in \mathbb{N}}]$ 且 $\boldsymbol{a} = (\mathbf{X}_n)_{n \in \mathbb{N}}$ 的情形，并利用 § 1, 第 1 目的命题 1。）

## 解答

只须在无 $p$-挠的泛环 $\mathbf Z[X_0,X_1,\ldots]$ 证明。逐项用鬼分量，位移项消掉 $p\,w_n(\mathbf a)$ 中除了末项之外的所有项：
$$
w_n(\mathbf b)=p\,w_n(\mathbf a)-p\,w_{n-1}(\mathbf a^{(p)})=p^{n+1}a_n
$$
（$n=0$ 时第二项取零）。因此 $b_0=pa_0$，且
$$
p^n(b_n-pa_n)=-\sum_{i<n}p^i b_i^{p^{n-i}}.
$$
归纳假设 $p$ 整除前面的 $b_i$。右端每项被 $p^{n+p-1}$ 整除，因为对 $j=n-i\ge1$ 有 $p^j-j\ge p-1$。除以 $p^n$ 即得所要求的同余，并因 $p-1\ge1$ 同时建立 $p\mid b_n$，可继续归纳。最后由泛多项式特化。

---
