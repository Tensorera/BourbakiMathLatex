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

---
