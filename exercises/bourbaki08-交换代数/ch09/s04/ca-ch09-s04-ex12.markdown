## 题面

**第 12 题**

设 A 是一个整环，$\overline{\mathbf{A}}$ 是其整闭包。设 $a_1, \ldots, a_r$ 是 $\overline{\mathbf{A}}$ 的非零元素，且 b 是 A 的分式理想 $\sum_{i=1}^{r} \mathbf{A}a_i$。

**a)** 存在 A 的一个分式理想 $\mathfrak{a}$，使得 $\mathfrak{a}a_{i} \subset \mathfrak{a}$ 对于 $1 \leqslant i \leqslant r$ 成立。我们还有 $\tilde{\mathfrak{a}}a_{i} \subset \tilde{\mathfrak{a}}$ 对于 $1 \leqslant i \leqslant r$ 成立；回忆（VII，§ 1，第 1 号），$\tilde{\mathfrak{a}}$ 是包含 $\mathfrak{a}$ 的分式主理想的交。

**b)** 设 y 是 $\tilde{\mathfrak{b}}$ 的一个非零元素。则

$$
\mathrm{A} y ^ {- 1} \supset \bigcap_ {i = 1} ^ {r} \mathrm{A} a _ {i} ^ {- 1} \quad \text { and } \quad \widetilde {\mathfrak {a}} \subset \widetilde {\mathfrak {a}} y ^ {- 1}.
$$

**c)** 有 $\tilde{\mathbf{b}}\subset \overline{\mathbf{A}}$

**d)** 设 z 是 $\overline{\mathbf{A}}:\overline{\mathbf{A}}\mathbf{b}$ 的一个元素。则 $\overline{\mathbf{A}}$ 包含 $\tilde{\mathbf{b}}z$。

**e)** 有 b ⊂ $\overline{A}:(\overline{A}:\overline{A}b)$。

**f)** 设 $\mathfrak{P}$ 是 $\overline{\mathbf{A}}$ 的一个除子理想，且 $\mathfrak{p} = \mathfrak{P} \cap \mathbf{A}$。则 $\mathfrak{p}$ 是 $\mathbf{A}$ 中的除子理想。（由 $e$），得到 $\tilde{\mathfrak{p}} \subset \mathfrak{P}$。但我们还有 $\tilde{\mathfrak{p}} \subset \mathbf{A}$。）

## 解答

**a)** 取 $\mathfrak a=A[a_1,\ldots,a_r]$。因每个 $a_i$ 整，它是有限生成 $A$-模，分母可统一清除，故为分式理想，且被各 $a_i$ 稳定。若 $\mathfrak a\subset cA$，则 $\mathfrak a\subset ca_i^{-1}A$，故 $\widetilde{\mathfrak a}\subset ca_i^{-1}A$。取交得到 $\widetilde{\mathfrak a}a_i\subset\widetilde{\mathfrak a}$。

**b)** $t\in\bigcap_i Aa_i^{-1}$ 等价于 $t\mathfrak b\subset A$，故 $y\in\widetilde{\mathfrak b}$ 意味着 $ty\in A$（用双冒号描述 $\widetilde{\mathfrak b}=A:(A:\mathfrak b)$）。再取 $u\in\widetilde{\mathfrak a}$。若主分式理想 $cA$ 包含 $\widetilde{\mathfrak a}$，a) 表明 $c^{-1}u a_i\in A$，所以 $c^{-1}uy\in A$。对所有 $cA$ 取交得 $y\widetilde{\mathfrak a}\subset\widetilde{\mathfrak a}$，即第二式。

**c)–e)** 若 $A$ 为 Noether 环，则 $\widetilde{\mathfrak a}$ 是一个主分式理想中的子模，故有限生成。b) 及行列式技巧推出 $y$ 在 $A$ 上整，从而得到 c)。对 $z\ne0$ 及 $za_i$ 再用 c)，由于 $(z\mathfrak b)^{\sim}=z\widetilde{\mathfrak b}$，得到 d)；$z=0$ 时显然。对所有 $z\in\overline A:\overline A\mathfrak b$ 取交，得到较强的 $\widetilde{\mathfrak b}\subset\overline A:(\overline A:\overline A\mathfrak b)$。题印 e) 左侧仅为 $\mathfrak b$，这一包含本身没有 Noether 限制，直接由冒号理想的定义可知。

一般整环中 c)、d) 不成立。取 $V=\mathbb F_{p^2}(u)[[t]]$、$M=tV$、$A=\mathbb F_p+M$，其中 $u$ 超越。$A$ 的分式域是 $\operatorname{Frac}(V)$，因为 $M\subset A$，任何 $v\in V$ 可表示为 $tv/t$。其整闭包为 $D=\mathbb F_{p^2}+M$：任何整元首先在整闭环 $V$ 中，其剩余类在 $\mathbb F_p$ 上代数，故属于 $\mathbb F_{p^2}$；反过来，$D$ 由在 $\mathbb F_p$ 上代数的常数和属于 $A$ 的元素组成。取 $\alpha\in\mathbb F_{p^2}\setminus\mathbb F_p$、$\mathfrak b=A+A\alpha$，则 $A:\mathfrak b=M$，因为可乘以 $\alpha$ 仍在 $A$ 的元素必须有零剩余。因此 $\widetilde{\mathfrak b}=A:M=V$：$V$ 稳定 $M$，而负 $t$-赋值的元不能将 $M$ 映入 $A$，因为可乘上适当 $t$ 幂及任意剩余系数。故 $u\in\widetilde{\mathfrak b}\setminus D$，取 $z=1$ 也反驳 d)。

**f)** 若 $A$ 为 Noether 环，设 $\mathfrak p=\mathfrak P\cap A$。零理想情形显然，否则可取 $\mathfrak p$ 的有限生成族。对每个 $z\in\overline A:\mathfrak P$ 用 d)，得 $z\widetilde{\mathfrak p}\subset\overline A$，所以 $\widetilde{\mathfrak p}\subset\mathfrak P^{\sim_{\overline A}}=\mathfrak P$。又 $\widetilde{\mathfrak p}\subset A$，故等于 $\mathfrak p$。一般情形同一例子即反驳 f)：取 $D$ 的主理想 $\mathfrak P=tD$，则 $\mathfrak P\subset A$，而 $A:\mathfrak P=t^{-1}(A:D)=t^{-1}M$，所以 $(\mathfrak P\cap A)^{\sim}=tV\supsetneq tD$。

---
