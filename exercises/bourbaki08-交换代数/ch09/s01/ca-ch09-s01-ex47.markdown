## 题面

**第 47 题**

设 A 是一个环。我们用下列公式定义映射 $F_{n}$、$V_{n}$（$n \in \mathbf{J}$），它们把 $\Lambda(\mathbf{A})$ 映到其自身

$$
\mathrm{F} _ {n} (\mathrm{E} (a)) = \mathrm{E} \left(\mathrm{F} _ {n} (a)\right), \quad \mathrm{V} _ {n} (\mathrm{E} (a)) = \mathrm{E} \left(\mathrm{V} _ {n} (a)\right)
$$

对所有 $\boldsymbol{a} \in \mathrm{U}(\mathbf{A})$。

**a)** 我们有 $\mathrm{L}(\mathrm{F}_n(f)) = f_n(\mathrm{L}(f))$ 与 $\mathrm{L}(\mathrm{V}_n(f)) = v_n(\mathrm{L}(f))$，对所有 $f \in \Lambda(\mathbf{A})$。

设 n, m 属于 J，并令 $d = \operatorname{pgcd}(n, m)$。

**b)** 证明 $F_{n}$ 是环 $\Lambda(\mathbf{A})$ 的一个自同态，并且我们有 $F_{n} \circ F_{m} = F_{nm}$。对每个素数 p 以及每个 $f \in \Lambda(\mathbf{A})$，有 $F_{p}(f) \equiv f^{*p} \mod p * \Lambda(\mathbf{A})$，其中 $f^{*p}$ 表示环 $\Lambda(\mathbf{A})$ 中 p 个都等于 f 的项之积，而 $p * \Lambda(\mathbf{A})$ 表示 $\Lambda(\mathbf{A})$ 的主理想，它由 $\Lambda(\mathbf{A})$ 中 p 个都等于中性元 1 + T 的项之和（换言之，由 $(1 + T)^{p}$）生成。

**c)** 证明 $V_{n}$ 是 $\Lambda(\mathbf{A})$ 的加法群的一个自同态，并且我们有 $V_{n} \circ V_{m} = V_{nm}$。d) 对每个 $f \in \Lambda(\mathbf{A})$，有 $F_{n}(V_{m}(f)) = V_{m/d}(F_{n/d}(f))^{d}$。特别地 $F_{n}(V_{n}(f)) = f^{n}$，且 $F_{n} \circ V_{m} = V_{m} \circ F_{n}$（当 $d = 1$ 时）。对任意 $f,g\in\Lambda(\mathbf{A})$，我们有

**d)** 设 $f, g$ 是 $\Lambda(A)$ 中的任意元素，则有

$$
\begin{array}{l} \mathrm{V} _ {n} (f) * \mathrm{V} _ {m} (g) = \mathrm{V} _ {n m / d} (\mathrm{F} _ {m / d} (f) * \mathrm{F} _ {n / d} (g)) ^ {d}, \\ \mathrm{V} _ {n} (f * \mathrm{F} _ {m} (g)) ^ {n / d} = \mathrm{V} _ {n} (f) * \mathrm{V} _ {n / d} (\mathrm{F} _ {m / d} (g)), \\ \mathrm{V} _ {n} (\mathrm{F} _ {m} (g)) ^ {n / d} = \mathrm{V} _ {n} (1 + \mathrm{T}) * \mathrm{V} _ {n / d} (\mathrm{F} _ {m / d} (g)). \end{array}
$$

特别地，我们有

以及

$$
\begin{array}{r l} & {\mathrm{V} _ {n} (f) * \mathrm{V} _ {n} (g) = \mathrm{V} _ {n} (f * g) ^ {n}} \\ & {\mathrm{V} _ {n} (f) * \mathrm{V} _ {m} (g) = \mathrm{V} _ {n m} (\mathrm{F} _ {m} (f) * \mathrm{F} _ {n} (g)) \quad \text {if} \quad d = 1.} \end{array}
$$

**f)** 我们有

$$
\mathrm{V} _ {n} (f) (\mathrm{T}) = f (- (- \mathrm{T}) ^ {n})
$$

对所有 $f \in \Lambda(\mathbf{A})$。特别地

$$
\mathrm{V} _ {n} (1 + a \mathrm{T}) = 1 - a (- \mathrm{T}) ^ {n}
$$

对每个 $a \in \mathbf{A}$。

**g)** 对每个 $a \in \mathbf{A}$，有

$$
\mathrm{F} _ {n} (1 + a \mathrm{T}) = 1 + a ^ {n} \mathrm{T}.
$$

对每个 $f \in \Lambda(\mathbf{A})$，有

$$
\mathrm{F} _ {n} (f) \left(- (- \mathrm{T}) ^ {n}\right) = \mathrm{N} (f (\mathrm{T}))
$$

其中 N 表示扩张 $A[[\mathrm{T}^{n}]] \subset A[[\mathrm{T}]]$ 中的范数。（只需处理 $f \in A[\mathrm{T}]$ 的情形，然后把 A 嵌入一个环 B，使 f 在其中分解成线性因子的乘积，再对之应用第一个公式即可。）

对每个 $a \in \mathbf{A}$，有

$$
\mathrm{F} _ {n} (1 - a (- \mathrm{T}) ^ {m}) = (1 - a ^ {n / d} (- \mathrm{T}) ^ {m / d}) ^ {d}.
$$

（注意 $1 - a(-T)^{m} = V_{m}(1 + aT)$，并利用 c) 与 f)。）h) 对任意 $a, b \in A$，有

$$
(1 - a (- \mathrm{T}) ^ {n}) * (1 - b (- \mathrm{T}) ^ {m}) = (1 - a ^ {m / d} b ^ {n / d} (- \mathrm{T}) ^ {m n / d}) ^ {d}.
$$

（利用 e) 的第一个公式。）

## 解答

---
