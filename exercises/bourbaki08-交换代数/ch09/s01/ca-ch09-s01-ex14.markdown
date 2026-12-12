## 题面

**第 14 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是一个环。假设 A 中乘以 $p.1_{\mathrm{A}}$ 的映射是单射。设 $\sigma$ 是 A 的一个自同态，满足 $\sigma(x) \equiv x^p \mod p\mathrm{A}$（对一切 $x \in \mathrm{A}$）。

**a)** 存在唯一的从 A 到 W(A) 的环同态 $s_{\sigma}$，它满足

$$
s _ {\sigma} \circ \sigma = F _ {A} \circ s _ {\sigma}
$$

以及

$$
\Phi_ {0} \circ s _ {\sigma} = \operatorname{Id} _ {\mathrm{A}}.
$$

它也是从 A 到 W(A) 的唯一同态 $s_{\sigma}$，满足对每个正整数 $n$ 有 $\Phi_{n} \circ s_{\sigma} = \sigma^{n}$。

**b)** 设 B 是一个环。假设 B 中乘以 $p \cdot 1_{\mathbf{B}}$ 的映射是单射。设 $\sigma'$ 是 B 的一个自同态，满足 $\sigma'(x) \equiv x^p \mod p\mathbf{B}$（对每个 $x \in \mathbf{B}$）。设 $u$ 是从 A 到 B 的同态，满足 $u \circ \sigma = \sigma' \circ u$。则有 $\mathbf{W}(u) \circ s_{\sigma} = s_{\sigma'} \circ u$。

**c)** 若以 $t_{\sigma}$ 表示 $s_{\sigma}$ 与 W(A) 到 W(A/pA) 上的典范投影的复合，证明 $t_{\sigma}$ 对每个整数 $n \geqslant 1$ 诱导一个同态 $t_{\sigma,n}$，它从 A/p $^{n}$ A 映到 W $_{n}$ (A/pA) 中。

d) 若 A/pA 是完满的，证明 $t_{\sigma,n}$ 是同构。（给 A 赋以理想 pA 的幂所成的滤链，并以 gr $_{p}$ (A) 表示相应的相伴分次环，试证从 gr $_{p}$ (A) 到 gr $_{V}$ (W(A/pA)) 的、由 $t_{\sigma}$ 诱导的同态（参见习题 13）是同构。）

**e)** 若 A/pA 是完满的，且 A 对 p 进拓扑是分离且完备的，则 $t_{\sigma}$ 是从 A 到 W(A/pA) 上的同构。

## 解答

**a)** 对 $a\in A$，把习题 2 的递推判据用于序列 $(a,\sigma(a),\sigma^2(a),\ldots)$，得到唯一的 $s_\sigma(a)$。由于鬼映射是单射的环同态，且每个 $\sigma^i$ 保持环运算，$s_\sigma$ 是环同态。Frobenius 在鬼分量上移位，故 $F s_\sigma=s_\sigma\sigma$；首分量为 $a$。反过来，这两条性质递推给每个 $i\ge0$ 的鬼分量为 $\sigma^i(a)$，故唯一。

末句的鬼分量条件须包含 $i=0$，或另保留 $\Phi_0s_\sigma=\operatorname{Id}$。若严格只规定 $i\ge1$，取 $A=\mathbf Z[X]$、$\sigma(X)=X^p$，及 $\eta(X)=X+p$。序列 $(\eta(a),\sigma(a),\sigma^2(a),\ldots)$ 也符合递推判据，因为 $\eta$ 与恒等映射模 $p$ 相同。这同样给环同态，却有不同的零次鬼分量。

**b)** 两个复合的第 $i$ 鬼分量分别是 $u\sigma^i$ 和 $(\sigma')^i u$，由假设相同，鬼映射单射即得等式。

**c)** 令 $k=A/pA$。在 $W(k)$ 中 $p^nW(k)\subseteq V^nW(k)$，故 $p^n$ 在 $W_n(k)$ 中为零。于是指明的复合经 $A/p^nA$ 因子分解，且在第零坐标是规范商映射。

**d)** 无 $p$-挠使 $p^iA/p^{i+1}A$ 由 $a\mapsto p^ia$ 识别为 $k$。根据习题 13，$t_\sigma(p^ia)=V^i F^i t_\sigma(a)$ 的第 $i$ 坐标为 $\bar a^{p^i}$。故其分次映射是 Frobenius 的 $i$ 次幂（标量结构在靶的第 $i$ 项相应扭转）。$k$ 完满则各次双射。对有限的截断滤链逐次用短正合列，得 $t_{\sigma,n}$ 双射。

**e)** $t_{\sigma,n}$ 与截断相容，按假设 $A=\varprojlim A/p^nA$，而 Witt 环由坐标截断定义为 $\varprojlim W_n(k)$。取极限即得 $t_\sigma$ 同构。

---
