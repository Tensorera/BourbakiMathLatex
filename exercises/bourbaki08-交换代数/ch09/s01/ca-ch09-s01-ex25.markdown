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

**a)** 以 $\varphi$ 表示它诱导的 Witt 映射。令 $W_n(B)$ 的系数映射为 $a\mapsto W_n(\varphi)(F^{1-n}a)$。$F$ 与系数扭转相容，$V$ 的公式 $bV(x)=V(F(b)x)$ 及 $FV=VF=p$ 在特征 $p$ 的截断环上也保持，故习题 22 的定义关系都成立。尤其
$$
V\big(W_n(\varphi)(F^{1-n}a)x\big)
=W_{n+1}(\varphi)(F^{-n}a)V(x),
$$
因为右侧用 $bV(x)=V(F(b)x)$ 正成左式。截断的移位嵌入也与 $F$、$V$ 各自的作用交换，故是 $D_A$-线性的，归纳极限给 $CW^u(B)$ 的作用。

**b)** 指数解释为 $p^{-m}$、$p^{-(m+1)}$，即 $A$ 上相应的逆 Frobenius。两多项式的差在令 $X_{-m-1}=0$ 后消失：这是 $bV(x)=V(F(b)x)$，其中乘子在右侧从 $F^{-(m+1)}a$ 变为 $F^{-m}a$。乘法多项式 $P_{m+1}$ 在第二组变量中权为 $p^{m+1}$，$P_m$ 在将其尾变量权各乘 $p$ 后也有同样权。故差的每个单项式含 $X_{-m-1}$ 且具有习题 24(b) 的权。把那里计数应用到第二组变量，就得到相同的界及所需 $\mathfrak b_r^s$ 同余。

**c)** 对第 $-n$ 坐标，把 b) 用于 $F^{-n}a$，再对 $b$ 的窗口求值。若其尾在幂零理想 $\mathfrak n$，且 $\mathfrak n^s=0$，从充分大的 $m$ 起差均为零，给所述极限。若 $-n$ 本就在尾部，乘法多项式对第二组变量无常数项，故结果仍在 $\mathfrak n$。对于有限支撑向量，该极限等于在足够长的截断中依 a) 施扭转再求乘积，故扩充的是 $CW^u(B)$ 的作用。

固定一个输出坐标与有限个运算，用 b) 及习题 24 的有限窗口可同时把所有输入尾截去；输出不变。于是有限阶段的分配律、结合律和 $D_A$ 关系同时传给全体 $CW(B)$。对 Teichmüller 元，$P_m$ 的简单乘法给第 $-n$ 项为 $\varphi(a^{p^{-n}})b_{-n}$；对整数 $p$，截断 Witt 中的 $p=VF$ 给第 $i$ 项为 $b_{i-1}^p$。$F$ 与 $V$ 的坐标公式也来自各有限阶段，且分别只读取一个坐标、保持各阶段，故对于题设的归纳极限拓扑均连续。有限支撑显然被这些操作保持，故为 $D_A$-子模。

---
