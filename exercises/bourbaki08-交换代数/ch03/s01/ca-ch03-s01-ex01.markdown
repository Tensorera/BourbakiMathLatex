## 题面

**第 1 题**

设 A 是 Z 型分次交换环，$(A_{n})$ 是其分次结构；置 $A^{\geq} = \bigoplus_{n \geq 0} A_{n}, A^{\leq} = \bigoplus_{n \leqslant 0} A_{n}$；它们是 A 的分次子环。

**(a)** 对于每个齐次元 $f$，它属于 $\mathbf{A}$，次数为 $d$，分式环 $\mathbf{A}_f$（对应于由 $f^n$（其中 $n \geqslant 0$）组成的乘性子集）具有典范的分次环结构（《代数》，第 II 章，§11）；记 $\mathbf{A}_{(f)}$ 为 $\mathbf{A}_f$ 中由次数 0 的元素组成的子环。证明：若 $d > 0$，则 $(\mathbf{A}^{\geq})_f = \mathbf{A}_f, \mathbf{A}_{(f)}$ 同构于 $\mathbf{A}^{(d)} / (f - 1)\mathbf{A}^{(d)}$，且 $((\mathbf{A}_f)^{\geq})_{f/1}$ 是与 $\mathbf{A}_f$ 同构的分次环。

**(b)** 令多项式环 $\mathbf{B} = \mathbf{A}[\mathbf{X}] = \mathbf{A} \otimes_{\mathbf{Z}} \mathbf{Z}[\mathbf{X}]$ 具有由 $\mathbf{A}$ 和 $\mathbf{Z}[\mathbf{X}]$ 上的分次结构的张量积给出的分次；这个分次与 $\mathbf{B}$ 的环结构相容。证明：若 $d > 0$，则 $\mathrm{B}_{(f)}$ 同构于 $(\mathrm{A}_f)^{\leqslant}$，而 $(\mathrm{A}^{(d)})_f$ 是与 $\mathrm{A}_{(f)} \otimes_{\mathbf{Z}} \mathbf{Z}[\mathbf{X}, \mathbf{X}^{-1}]$ 同构的分次环。

**(c)** 令 $g$ 是 $A$ 的另一个次数为 $e$ 的齐次元。证明：若 $d > 0$ 且 $e > 0$，则 $A_{(fg)}$ 同构于 $(A_{(f)})_{g^d / f^e}$。\\

**\* (d)** 假设 $d > 0$ 且 $A_n = \{0\}$ 对 $n < 0$ 成立。证明：若 $A$ 是 Noether 环，则 $A_{(f)}$ 也是 Noether 环（使用 §2，第 10 节，定理 2 的推论 4）。*

## 解答

**(a)** 对任一齐次分式 $a/f^n$，分子分母同乘足够多次 $f$ 可使分子次数非负。加上齐次分解，得到 $(A^{\geq})_f=A_f$；对已分次的 $A_f$ 作同样操作，也给出 $((A_f)^{\geq})_{f/1}\simeq A_f$。写 $A^{(d)}=\bigoplus_{k\in\mathbb Z}A_{kd}$。映射
$$
\theta:\sum_k a_{kd}\longmapsto\sum_k a_{kd}(f/1)^{-k}
$$
是到 $A_{(f)}$ 的满环同态，且 $\theta(f)=1$。若 $\theta(a)=0$，取 $N\ge0$ 且 $N\ge k$ 对所有出现的 $k$ 成立，则 $\sum_k a_{kd}f^{N-k}$ 被某个 $f^m$ 零化。在模 $(f-1)$ 的商中，$f=1$，故 $a$ 的类为零。这证明核恰为 $(f-1)A^{(d)}$。

**(b)** 令 $X$ 次数为 $1$。在 $B_f=A_f[X]$ 中，次数零部分由有限和 $\sum_{j\ge0}a_jX^j$ 组成，其中 $a_j\in (A_f)_{-j}$。令 $X=1$ 给出到 $(A_f)^{\leqslant}$ 的环同构，逆由齐次分解决定。另因 $f$ 是次数 $d$ 的单位 $(A_f)^*$，每个 $(A_f)_{kd}=f^k A_{(f)}$，且乘法与 $k$ 相加相容。故以次数 $d$ 赋予 Laurent 变量 $Z$，有同构
$$
A_{(f)}[Z,Z^{-1}]\simeq (A^{(d)})_f,\qquad Z\mapsto f/1 .
$$
若把 Veronese 的次数除以 $d$，则相应令 $Z$ 次数为 $1$。

**(c)** 在 $A_f$ 中，$g^d/f^e$ 的次数为零。使它可逆等价于使 $g^d$、也即 $g$ 可逆，故 $(A_f)_{g^d/f^e}\simeq A_{fg}$。次数零元素的局部化与取次数零部分交换（分母次数为零），即得结论。

**(d)** $A_0$ 是 $A$ 关于正次数理想的商，因而 Noether。该理想有有限个齐次正次数生成元 $x_i$；按次数归纳，可见 $x_i$ 也生成 $A$ 为 $A_0$ 代数。对次数整除 $d$ 的单项式，将每个指数除以 $d$ 取余，可用各 $x_i^d$ 及指数都小于 $d$ 且总次数整除 $d$ 的有限个单项式生成 $A^{(d)}$。因此它是有限生成 $A_0$ 代数，由 Hilbert 基定理 Noether，再由 (a) 得到商 $A_{(f)}$ Noether。

---
