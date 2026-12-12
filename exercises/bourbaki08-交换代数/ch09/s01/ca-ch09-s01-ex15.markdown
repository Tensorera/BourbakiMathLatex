## 题面

**第 15 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

**a)** 设 A 是一个环，使得 A 中乘以 $p.1_{\mathbf{A}}$ 的映射是单射。则存在唯一的从 W(A) 到 W(W(A)) 的环同态 $s_{\mathbf{A}}$，满足

$$
s _ {\mathbf {A}} \circ \mathrm{F} _ {\mathbf {A}} = \mathrm{F} _ {\mathbf {W} (\mathbf {A})} \circ s _ {\mathbf {A}}
$$

且有

$$
\Phi_ {0} \circ s _ {\mathrm{A}} = \operatorname{Id} _ {\mathrm{W(A)}}
$$

（$\Phi_0$ 是 $\mathbf{W}(\mathbf{W}(\mathbf{A}))$ 到 $\mathbf{W}(\mathbf{A})$ 上的投影。它也是唯一的环同态，满足 $\Phi_n\circ s_{\mathbf{A}} = \mathbf{F}_{\mathbf{A}}^{n}$（对每个整数 $n\in \mathbf{N}$）（其中 $\Phi_n:\mathbf{W}(\mathbf{W}(\mathbf{A}))\to \mathbf{W}(\mathbf{A})$ 是第 $n$ 个幽灵分量，取值于 $\mathbf{W}(\mathbf{W}(\mathbf{A}))$）。

**b)** 考虑环 $\mathcal{A} = \mathbf{Z}[(\mathrm{X}_n)_{n\in \mathbb{N}}]$，即关于未定元族 $(\mathrm{X}_n)_{n\in \mathbb{N}}$ 的多项式所成的环。设 X 为元素 $(\mathrm{X}_n)_{n\in \mathbb{N}}$（$\mathrm{W}(\mathcal{A})$ 中的元素）。令 $s_{\mathcal{A}}(\mathbf{X}) = (s_n(\mathbf{X}))_{n\in \mathbb{N}}$，其中 $s_n(\mathbf{X}) \in \mathrm{W}(\mathcal{A})$。对每个环 A，定义从 W(A) 到 W(W(A)) 中的映射 $s_{\mathbf{A}}$ 如下：$s_{\mathbf{A}}(\boldsymbol{a}) = (s_{n}(\boldsymbol{a}))_{n \in \mathbb{N}}$。证明 $s_{\mathbf{A}}$ 是环同态，且满足

$$
s _ {\mathbf {A}} \circ \mathbf {F} _ {\mathbf {A}} = \mathbf {F} _ {\mathbf {W} (\mathbf {A})} \circ s _ {\mathbf {A}}
$$

且有

$$
\Phi_ {0} \circ s _ {\mathrm{A}} = \operatorname{Id} _ {\mathrm{W(A)}}.
$$

**c)** 对每个环同态 $u: \mathbf{B} \to \mathbf{A}$，有

$$
s _ {\mathrm{A}} \circ \mathrm{W} (u) = \mathrm{W} (\mathrm{W} (u)) \circ s _ {\mathrm{B}}.
$$

**d)** 映射 $\mathbf{W}(s_{\mathbf{A}})\circ s_{\mathbf{A}}$ 与 $s_{\mathbf{W(A)}}\circ s_{\mathbf{A}}$（都是从 $\mathbf{W}(\mathbf{A})$ 到 $\mathbf{W}(\mathbf{W}(\mathbf{W}(\mathbf{A})))$ 中的映射）相等。

$$
x \in \mathrm{A},
$$

$$
s _ {\mathbf {A}} \left(\tau_ {\mathbf {A}} (x)\right) = \tau_ {\mathbf {W} (\mathbf {A})} \left(\tau_ {\mathbf {A}} (x)\right).
$$

**f)** 我们有 $s_{\mathrm{A}} \circ \mathrm{V}_{\mathrm{A}} = \mathrm{V}_{\mathrm{W(A)}} \circ s_{\mathrm{A}}$，且映射 $s_{\mathrm{A}}$ 当 W(A) 与 W(W(A)) 都赋以拓扑 $\mathcal{G}$ 时是连续的。

## 解答

**a)** 无 $p$-挠的 $A$ 使 $W(A)$ 无 $p$-挠（由内层鬼映射单射）。Frobenius $F_A$ 是 $W(A)$ 模 $pW(A)$ 的 Frobenius 提升。确实，分解 $a=\tau(a_0)+Va_+$ 后，$Fa=\tau(a_0)^p+pa_+$，而 $a^p$ 的各混合项被 $p$ 整除，最后一项 $(Va_+)^p=p^{p-1}V(a_+^p)$ 也被 $p$ 整除。此处适用于任意 $A$。所以习题 14(a) 用于 $(W(A),F_A)$ 即给 $s_A$ 和题称的外层鬼分量刻画。

**b)** $s_{\mathcal A}$ 的每个外层内层坐标是一个整系数多项式，只包含有限多个 $X_i$。给任何 $A$ 特化这些多项式，即得定义良好的映射。用两组变量作泛元，在该无挠环里运算守恒、首分量与 $F$ 的关系都由 a) 成立，再特化，得到所有断言。

**c)** 环同态 $u$ 与整系数多项式的逐坐标求值交换，所以有题给自然性。

**d)** 在泛环上比较目标的外层第 $i$ 鬼分量。左边给 $s_AF_A^i$，右边给 $F_{W(A)}^is_A$，由 b) 相等。因外层鬼映射单射，两个复合相同；再特化。

**e)** 两边外层的第 $i$ 鬼分量都为 $\tau_A(x^{p^i})$，所以在泛环相等，继而一般成立。

**f)** 所写的交换式不成立。对等式两边用外层 $\Phi_0$，左侧为 $V_A(a)$，右侧为零；任意非零 $A$ 取 $a=1$ 即矛盾。按 §1 定义，外层 $\mathcal G$ 拓扑把作为系数环的 $W(A)$ 赋以离散拓扑。若 $s_A$ 在两边的这种拓扑之间连续，由 $\Phi_0s_A=\operatorname{Id}$，$W(A)$ 的坐标拓扑就必须离散，对非零 $A$ 也不成立。若把靶改为把每个内层 $W(A)$ 赋以其坐标拓扑的乘积，即让所有内外双指标坐标分别连续，那么由 b) 的有限多项式求值，$s_A$ 在此拓扑下连续。

---
