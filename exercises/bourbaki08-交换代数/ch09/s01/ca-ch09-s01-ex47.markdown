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

**a)** 由 $LE=\Phi$，将习题 36 中 $\Phi F_n=f_n\Phi$、$\Phi V_n=v_n\Phi$ 分别通过 $E$ 转移，得到两式。

**b)、c)** $E$ 为环同构，所以 $F_n$ 的端同态与复合律、$V_n$ 的加法性与复合律都从习题 36 直接转来。习题 38(b) 的模 $p$ 同余也转来；在级数端环加法为普通乘法，故 $p$ 个环单位之和就是通常的 $(1+T)^p$，从而所用理想正如题设。

**d)** 习题 36(c) 的整数倍在级数端变为普通整数次幂，给 $F_n(V_m(f))=V_{m/d}(F_{n/d}(f))^d$ 及两特例。再把习题 36(d) 的三式和两特例逐条转移：每个 Witt 积成为 $*$，每个正整数倍成为通常幂，正好得到题中各式。

**f)** $V_n$ 把第 $j$ 个 Witt 坐标挪到第 $nj$ 个。所以 $E(V_n(a))=\prod_j(1-a_j(-T)^{nj})=E(a)(-(-T)^n)$，得两式。

**g)** $F_n\tau(a)=\tau(a^n)$ 给第一式。在有限自由扩张 $A[[T^n]]\subset A[[T]]$，取基 $1,T,\ldots,T^{n-1}$。乘 $T$ 的矩阵为循环矩阵，只有从末基元回首基元的系数为 $T^n$，其余步为 $1$，故 $\mathrm N(1+aT)=1-(-aT)^n$。这与 $F_n(1+aT)(-(-T)^n)$ 相同。一般多项式 $f$ 可先用独立变量的线性因子乘积证明，因为范数与 $F_n$ 保普通乘法，再由初等对称多项式的代数独立下降到任意的系数（逐输出系数是有限整多项式）。任意级数由多项式截断逼近，$F_n$ 逐坐标连续；范数由有限矩阵行列式给出，对 $T$ 进收敛也连续，故对级数仍成立。最后用 f) 把 $1-a(-T)^m$ 写成 $V_m(1+aT)$，再用 d) 的 $F_nV_m$ 公式及首式，便得 $\bigl(1-a^{n/d}(-T)^{m/d}\bigr)^d$。

**h)** 将两个因子写成 $V_n(1+aT)$、$V_m(1+bT)$。d) 的第一条积公式把它们变为 $V_{nm/d}(1+a^{m/d}b^{n/d}T)^d$，再用 f) 即得。

---
