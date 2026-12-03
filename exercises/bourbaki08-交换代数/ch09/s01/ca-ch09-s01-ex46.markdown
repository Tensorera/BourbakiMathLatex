## 题面

**第 46 题**

**a)** 设 A 是一个预 λ -环，$a \in A$。a 的 λ -秩称为 $\overline{R}$ 中整数 $n \in N$（使得 $\lambda_{n}(a) \neq 0$）所成集合的上确界。设 P 是 A 的一个由 λ -秩 $\leqslant 1$ 的元素组成的乘法子集。设 $a = \sum_{i \in I} a_{i}$ 是 P 的元素的一个有限族之和。我们有 $\lambda(a) = \prod_{i \in I} (1 + a_i T)$，从而 $\lambda_n(a) = s_n((a_i)_{i \in I})$，其中 $s_n$ 表示初等对称多项式

其次数为 n（A, IV, 第 63 页）。

**b)** 设 A 是一个环，$a, b$ 是 A 的元素。则在 $\Lambda(A)$ 中，元素 $1 + aT$ 与 $(1 + aT)*(1 + bT) = 1 + abT$ 的 $\lambda$ -秩都 $\leqslant 1$。

**c)** 设 A 是一个预 λ -环。假设存在 A 的一个乘法子幺半群，由 λ -秩 ≤ 1 的元素组成，它生成 A 的加法群。证明这时 A 是一个 λ -环。更一般地，若存在一个从 A 到满足前述性质的预 λ -环中的单射 λ -态射，则 A 是 λ -环（“分裂原理”）。（问题在于证明 Z -双线性映射 $(a, b) \mapsto \lambda(a) * \lambda(b) * \lambda(ab)^{-1}$ 为零，并且证明 Z -线性映射 $a \mapsto \Lambda_{\mathrm{S}}(\lambda_{\mathrm{T}})[\lambda_{\mathrm{S}}(a)]$ 与 $a \mapsto \lambda_{\mathrm{S}}^{\mathrm{A}}(\lambda_{\mathrm{T}}(a))$（都是从 A 到 $\Lambda_{\mathrm{S}}(\Lambda_{\mathrm{T}}(\mathrm{A}))$ 中的映射）相重合。只需对 $a, b \in P$ 验证这些性质即可。）

**d)** 设 $A = \mathbf{Z}[(X_i)_{i\in I}, (X_{i'}')_{i'\in I'}]$ 是两个有限未定元族的多项式环。我们有

$$
\prod_ {i \in I} (1 + X _ {i} T) = \sum_ {n \geqslant 0} s _ {n} ((X _ {i}) _ {i \in I}) T ^ {n}
$$

其中

$$
s _ {n} \left(\left(X _ {i}\right) _ {i \in I}\right) = \sum_ {\mathrm{H} \in \binom {I} {n}} X _ {\mathrm{H}},
$$

其中 $\binom{I}{n}$ 表示 I 的具有 n 个元素的子集所成的集合，而 $X_{H} = \prod_{h \in H} X_{h}$。给 $X_{i}$（以及 $X_{i'}$）赋以权 1，则 $s_{n}$ 是权 n 的齐次多项式。$(X_{i})_{i \in I}$ 的每个对称多项式都可以唯一地表示为 $s_{n}$（$n \geqslant 1$）的多项式（A, IV, 第 58 页）。特别地，对每个 $m \geqslant 0$，有

$$
s _ {m} \left(\left(\mathrm{X} _ {\mathrm{H}}\right) _ {\mathrm{H} \in \binom {\mathrm{I}} {n}}\right) = \mathrm{Q} _ {n, m} \left(s _ {1}, \dots , s _ {n m}\right)
$$

其中 $Q_{n,m}$ 关于诸 $s_r = s_r((X_i)_{i \in I}) (r = 1, \ldots, nm)$ 是权 nm 的齐次多项式。它是 $T^m$ 在 $\prod (1 + X_H T)$ 中的系数，只要 $\text{Card}(I) \geqslant nm$，它就有良好的定义且与 I 无关。

$\mathbf{T}^n$ 在 $\prod (1 + X_iX_i'T)$ 中的系数是

$$
s _ {n} \left(\left(X _ {i} X _ {i ^ {\prime}} ^ {\prime}\right) _ {(i, i ^ {\prime}) \in I \times I ^ {\prime}}\right) = P _ {n} \left(s _ {1}, \dots , s _ {n}, s _ {1} ^ {\prime}, \dots , s _ {n} ^ {\prime}\right)
$$

其中 $s_r' = s_r((X_{i'}')_{i'\in I'})$，而 $P_n$ 是权 $n$ 的齐次多项式——关于变量族 $(s_r)$ 与 $(s_r')$ 的每一个。只要 I 与 I' 的基数都 $\geqslant n$，它就有良好的定义且与 I 和 I' 无关。

证明在 $\lambda$ -环 $\Lambda(A)$ 中，我们有

$$
\left(\sum_ {r \geqslant 0} s _ {r} \mathrm{T} ^ {r}\right) * \left(\sum_ {r \geqslant 0} s _ {r} ^ {\prime} \mathrm{T} ^ {r}\right) = \sum_ {n \geqslant 0} \mathrm{P} _ {n} (s _ {1},..., s _ {n}, s _ {1} ^ {\prime},..., s _ {n} ^ {\prime}) \mathrm{T} ^ {n}
$$

以及

$$
\lambda_ {n} ^ {\mathrm{A}} \left(\sum_ {r \geqslant 0} s _ {r} \mathrm{T} ^ {r}\right) = \sum_ {m \geqslant 0} \mathrm{Q} _ {n, m} \left(s _ {1}, \dots , s _ {n m}\right) \mathrm{T} ^ {m}.
$$

由 a) 与 b)，我们有

$$
\left(\sum_ {r} s _ {r} \mathrm{T} ^ {r}\right) * \left(\sum_ {r} s _ {r} ^ {\prime} \mathrm{T} ^ {r}\right) = \left(\prod_ {i} \left(1 + \mathrm{X} _ {i} \mathrm{T}\right)\right) * \left(\prod_ {i ^ {\prime}} \left(1 + \mathrm{X} _ {i} ^ {\prime} \mathrm{T}\right)\right) = \prod_ {i, i ^ {\prime}} \left(1 + \mathrm{X} _ {i} \mathrm{X} _ {i ^ {\prime}} ^ {\prime} \mathrm{T}\right)
$$

以及

$$
\begin{array}{l} \lambda (\sum_ {r} s _ {r} \mathrm{T} ^ {r}) = \lambda (\prod _{i} (1 + X _ {i} \mathrm{T})) = \prod _{i} (1 + (1 + X _ {i} \mathrm{T}) \mathrm{S}) = \sum _{n} s _ {n} ((1 + X _ {i} \mathrm{T}) _ {i \in \mathrm{I}}) \mathrm{S} ^ {n} \\ \text{且}\quad s _ {n} ((1 + X _ {i} \mathrm{T}) _ {i \in \mathrm{I}}) = \prod _{\mathrm{H} \in \binom {\mathrm{I}} {n}} (1 + X _{\mathrm{H}} \mathrm{T}) . \end{array}
$$

**e)** 设 A 是一个预 λ -环。为使 A 是一个 λ -环，必要且充分的是下列条件对 A 中所有的 a, b 以及 N 中所有的 n, m 都成立。

**(i)** $\lambda(1) = 1 + T,$

**(ii)** $\lambda_{n}(ab) = \mathrm{P}_{n}(\lambda_{1}(a),\dots,\lambda_{n}(a),\lambda_{1}(b),\dots,\lambda_{n}(b)),$

**(iii)** $\lambda_{m}(\lambda_{n}(a)) = Q_{n,m}(\lambda_{1}(a),\dots,\lambda_{nm}(a)).$

**f)** 设 $\rho: A \to B$ 是预 $\lambda$ -环的一个 $\lambda$ -态射。若 A 是 $\lambda$ -环且 $\rho$ 是满射，则 B 是 $\lambda$ -环。若 B 是 $\lambda$ -环且 $\rho$ 是单射，则 A 是 $\lambda$ -环。

## 解答

---
