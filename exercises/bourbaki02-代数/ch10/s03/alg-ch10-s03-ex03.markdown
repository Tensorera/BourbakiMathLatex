## 题面

设 B 是一个环，a 是 B 的一个双边理想，b 是 B 的一个包含 a 的左理想。记 A 为环 B/a，用 $p: \mathbf{B} \to \mathbf{A}$ 表示商同态，用 $b'$ 表示理想 $p(\mathbf{b}) \subset \mathbf{A}$ 。a) 考虑典范嵌入的如下序列：

$$
\dots \rightarrow a ^ {n} b \rightarrow a ^ {n} \rightarrow a ^ {n - 1} b \rightarrow a ^ {n - 1} \rightarrow \dots \rightarrow a \rightarrow b \rightarrow B.
$$

证明通过与B/a作张量积得到的序列

$$
\dots \rightarrow \mathfrak {a} ^ {n} \mathfrak {b} / \mathfrak {a} ^ {n + 1} \mathfrak {b} \rightarrow \mathfrak {a} ^ {n} / \mathfrak {a} ^ {n + 1} \rightarrow \dots \rightarrow \mathfrak {a} / \mathfrak {a} ^ {2} \rightarrow \mathfrak {b} / \mathfrak {a b} \rightarrow \mathbf {A}
$$

定义了A-模A/b'的一个左分解。

b) 假设理想 a 和 b 是自由左 A-模。证明前述分解是 A-模 A/b' 的一个自由分解。

c) 设 G 为一个群，k 为一个交换环， $A = \dot{k}^{(G)}$ 为 G 在 k 上的代数， $\varepsilon : A \to k$ 为 k-代数的同态，使得 $\varepsilon(e_g) = 1$ 对所有 $g \in G$ 成立。我们赋予 k 与同态 $\varepsilon$ 相伴的 A-模结构（左模结构）。设 $(g_i)_{i \in I}$ 为 G 的一个生成族，F 为在 I 上构造的自由群， $B = k^{(F)}$ , $\pi : F \to G$ 为满足 $\pi(i) = g_i$ （当 $i \in I$ ）的同态， $p : B \to A$ 为由 $\pi$ 导出的 k-代数同态。证明理想 a = Ker(p) 与 b = Ker ( $\varepsilon \circ p$ ) 是自由左 B-模；由此推导出 $k^{(G)}$ -模 k 的一个自由分解。

（根据 I，第 147 页，习题 20，群 Ker (π) 具有一个基本族 (rα)α∈J；证明元素 (eᵣα - 1)，其中 α ∈ J（相应地 (eᵢ - 1)，其中 i ∈ I）构成左 B-模 a（相应地 b）的一组基。）

d) 采用 c) 中的记号，我们设 $\mathbf{R} = \operatorname{Ker}(\pi)$ ；令 $\varphi: \mathbf{R} \to \mathbf{R}/(\mathbf{R}, \mathbf{R})$ 为商映射。我们赋予 $k$ -模 $k \otimes_{\mathbf{Z}} \mathbf{R}/(\mathbf{R}, \mathbf{R})$ 一个 A-模结构，使得

$$
e _ {\pi (f)} \left(1 \otimes \varphi (r)\right) = 1 \otimes \varphi (f r f ^ {- 1})
$$

对所有 $r \in \mathbb{R}$ , $f \in \mathbb{F}$ 成立。证明存在 A-模的一个正合列：

$$
0 \rightarrow k \otimes_ {\mathbf {Z}} \mathrm{R} / (\mathrm{R}, \mathrm{R}) \rightarrow \mathrm{A} ^ {(I)} \rightarrow \mathrm{A} \rightarrow k \rightarrow 0.
$$

## 解答

a) 因 $\mathfrak a\subset\mathfrak b\subset B$，有 $\mathfrak a^{n+1}\subset\mathfrak a^n\mathfrak b\subset\mathfrak a^n$。商上的两个连续包含映射，在 $\mathfrak a^n/\mathfrak a^{n+1}$ 处的像与核同为 $\mathfrak a^n\mathfrak b/\mathfrak a^{n+1}$，在 $\mathfrak a^n\mathfrak b/\mathfrak a^{n+1}\mathfrak b$ 处同为 $\mathfrak a^{n+1}/\mathfrak a^{n+1}\mathfrak b$。在 $A$ 处的余核是 $A/\mathfrak b'$。

b) 这里应取 $\mathfrak a,\mathfrak b$ 为自由左 $B$-模，与下一问所验证的条件相符。若左理想 $U$ 有 $B$-基 $(u_i)$，则对任一双边理想 $J$，在 $B$ 的直和坐标下 $JU=\bigoplus_i J u_i$。反复取 $U=\mathfrak a,\mathfrak b$，从 $B$ 开始，可知所有 $\mathfrak a^n,\mathfrak a^n\mathfrak b$ 均为自由左 $B$-模。它们与 $A$ 张量后为自由左 $A$-模。若将题面按字面理解为通过 $B\to A$ 赋予 $\mathfrak a,\mathfrak b$ 自由左 $A$-模结构，则 $\mathfrak a\mathfrak b=0$，各项只剩给定的 $\mathfrak a,\mathfrak b$ 与 $A$，也得到自由分解。

c) 对一个具有自由基 $(s_j)$ 的自由群 $H$，其 Cayley 图是树。定向边 $(h,hs_j)$ 的边界为 $h(s_j-1)$。在树上有限支撑的边链有零边界时为零（可去掉有限支撑森林的叶子），顶点的系数和为零时可沿路径写成边界。故 $k[H]$ 的增广理想以 $s_j-1$ 为左基。用在 $F$ 上得 $\mathfrak b$ 的基；用在 $R$ 上并按左陪集分解 $k[F]$，得 $\mathfrak a=k[F]\otimes_{k[R]}I_R$，其中 $I_R$ 是 $R$ 的增广理想。于是 $r_\alpha-1$ 是左 $B$-基。用 a)、b) 即得自由分解。

d) 由 a) 的前几项，核是 $(\mathfrak a+\mathfrak a\mathfrak b)/\mathfrak a\mathfrak b=\mathfrak a/\mathfrak a\mathfrak b$，且 $\mathfrak b/\mathfrak a\mathfrak b\simeq A^{(I)}$。映射 $[r]\mapsto r-1$ 模 $\mathfrak a\mathfrak b$ 延拓成 $k$-线性映射，因为 $(r-1)(s-1)\in\mathfrak a\mathfrak b$。它亦交换共轭作用，因 $(frf^{-1}-1)f\equiv frf^{-1}-1$。其逆可在陪集分解 $\mathfrak a=\bigoplus_t tI_R$ 上定义为 $t(r-1)\mapsto1\otimes[trt^{-1}]$。$I_R/I_R^2\simeq k\otimes_\mathbb Z R_{\mathrm{ab}}$，这是由 $rs-1\equiv(r-1)+(s-1)$ 及逆映射 $r-1\mapsto1\otimes[r]$ 直接得到的。上述逆映射在右乘任意 $f\in F$ 后不变：写 $tf=t'r'$，则 $t(r-1)f=t'r'(f^{-1}rf-1)$，左因子 $r'$ 在模 $I_R^2$ 后可去掉，且共轭 $r'$ 在交换化上平凡。故逆映射杀掉 $\mathfrak a\mathfrak b$。这给出所列正合列。

---
