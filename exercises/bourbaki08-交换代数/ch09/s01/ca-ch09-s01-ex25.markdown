## 题面

**第 25 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是特征为 p 的完满环。

**a)** 设 B 是一个 A -代数，$\varphi: A \to B$ 是其结构同态。对每个整数 $n \geqslant 1$，给群 $\mathrm{W}_{n}(\mathrm{B})$ 赋以 $\mathrm{W}(\mathrm{A})$ -模结构，定义如下：

$$
(a, b) \mapsto \varphi (\mathrm{F} ^ {1 - n} a). b \quad \text { for } \quad (a, b) \in \mathrm{W} (\mathrm{A}) \times \mathrm{W} _ {n} (\mathrm{B}).
$$

让 F 经由弗罗贝尼乌斯同态 F、V 经由位移同态 V 作用，$\mathrm{W}_{n}(\mathrm{B})$ 于是成为一个 $\mathfrak{D}_{\mathrm{A}}$ -模。由位移诱导的映射 $\mathrm{V}_{n}:\mathrm{W}_{n}(\mathrm{B})\to\mathrm{W}_{n+1}(\mathrm{B})$ 是 $\mathfrak{D}_{A}$ -模的同态。

通过结构的转移，我们给群 $\mathbf{CW}^u (\mathbf{B})$ 赋以 $\mathfrak{D}_{\mathbf{A}}$ -模结构。b) 设 $\mathcal{A}$ 是多项式环 $\mathrm{A}[\mathbf{X}]$，其未定元族为 $\mathbf{X} = (X_i)_{i\in I}$。对每个整数 $r\geqslant 0$，令 $\mathfrak{b}_r$ 表示 $\mathcal{A}$ 的由诸 $\mathrm{X}_{-n}$（$n\geqslant r$）生成的理想。设 $r$ 与 $s$ 是 $\geqslant 1$ 的整数。则对每个元素 $\boldsymbol {a} = (a_n)_{n\in \mathbf{N}}$（$\mathrm{W(A)}$ 中的元素），有

$$
\mathrm{P} _ {m} \left(a _ {0} ^ {p - m}, \dots , a _ {m} ^ {p - m}; \mathrm{X} _ {- m}, \dots , \mathrm{X} _ {0}\right) \equiv \mathrm{P} _ {m + 1} \left(a _ {0} ^ {p - m - 1}, \dots , a _ {m + 1} ^ {p - m - 1}; \mathrm{X} _ {- m - 1}, \dots , \mathrm{X} _ {0}\right) \text {mod.} \mathfrak {b} _ {r} ^ {s},
$$

对每个整数 $m \geqslant r - 1$（若 $s < p$）以及对每个整数 $m \geqslant r - 1 + (s - p) / (p - 1)$（若 $s \geqslant p$）上式成立。

**c)** 设 B 是一个 A -代数，$\varphi: A \to B$ 是其结构同态。设 $a = (a_n)_{n \in \mathbb{N}}$ 是 W(A) 的元素，$b = (b_i)_{i \in I}$ 是 CW(B) 的元素。对每个整数 $n \geqslant 0$，元素的序列 $\mathrm{P}_m(\varphi(a_0^{p^{-n-m}}), \ldots, \varphi(a_m^{p^{-n-m}}); b_{-m-n}, \ldots, b_{-n})$ 是平稳的。

记 $c_{-n}$ 为这一序列的极限，则元素 $c = (c_i)_{i\in I}$ 属于 CW(B)。令 $c = a.b$。从 W(A) × CW(B) 到 CW(B) 的、把 $(a,b)$ 映为 $c$ 的映射给 CW(B) 赋以 W(A) -模结构，它是 CW $^u$ (A) 的 W(A) -模结构的扩充。

对每个 $a \in \mathbf{A}$ 与每个 $\pmb{b} \in \mathrm{CW}(\mathbf{B})$，有

$$
\tau (a). \boldsymbol {b} = \left(c _ {i}\right) _ {i \in I} \quad \text { where } \quad c _ {i} = a ^ {p ^ {i}} b _ {i} \quad \text { for all } \quad i \in I
$$

以及

$$
p. \boldsymbol {b} = (b _ {i - 1} ^ {p}) _ {i \in \mathbf {I}}.
$$

若对每个 $\pmb{b}\in \mathrm{CW(B)}$，令

$$
\begin{array}{l} \mathbf {F b} = (b _ {i} ^ {p}) _ {i \in \mathbf {I}} \\ \mathbf {V b} = (b _ {i - 1}) _ {i \in \mathbf {I}},. \end{array}
$$

则 F 与 V 是 CW(B) 的连续自同态，并使我们能够给 CW(B) 赋以 $\mathcal{D}_{\mathrm{A}}$ -模结构。$\mathcal{D}_{\mathrm{A}}$ -模 CW $^u$ (B) 是 CW(B) 的 $\mathcal{D}_{\mathrm{A}}$ -子模。

## 解答

---
