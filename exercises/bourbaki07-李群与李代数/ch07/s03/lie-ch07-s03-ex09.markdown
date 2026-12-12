## 题面

**第 9 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是李代数，h 是 g 的嘉当子代数，x 是 h 的元素。设 $g = h \oplus g^{+}$ 是 g 关于 h 的 Fitting 分解（§1 第 1 节）。

**a)** 设 $\mathfrak{n}$ 是最大的半单 $\mathfrak{h}$ -子模，它含于 $\mathfrak{g}^0 (x)\cap \mathfrak{g}^+$ 。证明 $\mathfrak{n} = 0$ 当且仅当 $\mathfrak{g}^0 (x) = \mathfrak{h}$ ，即 $x$ 在 $\mathfrak{g}$ 中正则。

**b)** 证明 $\mathfrak{h} \oplus \mathfrak{n}$ 是 $\mathfrak{g}$ 的子代数。若 $\mathfrak{h}'$ 是 $\mathfrak{h}$ 与 $\mathfrak{n}$ 的交换子之交，证明 $\mathfrak{h}'$ 是 $\mathfrak{h} \oplus \mathfrak{n}$ 的理想，它包含 $\mathcal{D}\mathfrak{h}$ 与 $x$ 。由此得出（习题 8）$\mathfrak{h}' \subset \mathcal{C}_{\infty}(\mathfrak{h} \oplus \mathfrak{n})$ ，从而 $x \in \mathcal{C}_{\infty}(\mathfrak{h} \oplus \mathfrak{n})$ ，且 $x$ 属于 $\mathfrak{h} \oplus \mathfrak{n}$ 的每个嘉当子代数。

**c)** 若 $n \neq 0$ ，则 $h \oplus n$ 不幂零且有无穷多个嘉当子代数（§2 习题 10）。由此得出 x 属于 g 的无穷多个嘉当子代数。

$d$ ) $\mathfrak{g}$ 的元素是正则元，当且仅当它属于唯一的嘉当子代数。

## 解答

**(a)** $M=\mathfrak g^0(x)\cap\mathfrak g^+$ 是 $\mathfrak h$-子模。事实上 $\mathfrak g^+$ 稳定，而 $x\in\mathfrak h$ 且 $\mathfrak h$ 幂零，故 $(\operatorname{ad}\operatorname{ad}x)^m(\operatorname{ad}y)=0$ 对 $y\in\mathfrak h$ 和充分大的 $m$ 成立，从 §1 引理 1 得 $\operatorname{ad}y$ 保持 $\mathfrak g^0(x)$。非零有限维模总含简单子模，所以其最大的半单子模 $\mathfrak n$ 为零当且仅当 $M=0$。因为 $\mathfrak g=\mathfrak h\oplus\mathfrak g^+$ 且 $\operatorname{ad}x$ 在 $\mathfrak h$ 上幂零，这恰是 $\mathfrak g^0(x)=\mathfrak h$，也等价于正则性。

**(b)** 幂零李代数的半单有限维模在代数闭包上分解为若干一维特征模（扩域保持半单性，再用 Lie 定理）。因此 $\mathcal D\mathfrak h$ 消去 $\mathfrak n$，而 $x$ 在 $\mathfrak n$ 上既半单又幂零，也消去它。半单 $\mathfrak h$-模的张量积仍半单，同样可在代数闭包上由一维特征验证，再下降。因此括号 $[\mathfrak n,\mathfrak n]$ 是 $\mathfrak h$-半单子模，且被 $x$ 消去。沿 $\mathfrak h\oplus\mathfrak g^+$ 投影到 $\mathfrak g^+$，其像仍为半单子模且在 $M$ 中，故在 $\mathfrak n$ 中。所以 $L=\mathfrak h\oplus\mathfrak n$ 是子代数。

令 $\mathfrak h'$ 为 $\mathfrak h$ 在 $\mathfrak n$ 上作用的核。它是 $\mathfrak h$ 的理想，且与 $\mathfrak n$ 交换，故为 $L$ 的理想。上面已证它包含 $\mathcal D\mathfrak h$ 和 $x$。又 $\mathfrak h$ 是 $L$ 的 Cartan 子代数（幂零且在更大代数中已自正规化），故由第 8 题，$\mathfrak h'\subseteq\mathcal C_\infty L$。特别地，$x$ 在上中心列并中，故属于 $L$ 的每个 Cartan 子代数。

**(c)** $\mathfrak n\ne0$ 时，某个 $\mathfrak h$ 元素在其上作用非零，因为 $\mathfrak n\subseteq\mathfrak g^+$ 没有广义零权。该作用半单，故非幂零，$L$ 不幂零。由 §2 第 10 题，它有无穷多个 Cartan 子代数。又因为 $L$ 包含 $\mathfrak g$ 的 Cartan 子代数 $\mathfrak h$，由本节命题 3，$L$ 的这些 Cartan 子代数全是 $\mathfrak g$ 的 Cartan 子代数，且按（b）全含 $x$。

**(d)** 正则元 $x$ 的广义零空间是 Cartan 子代数；若任一 Cartan 子代数含 $x$，其幂零性使它包含于 $\mathfrak g^0(x)$，而二者维数同为秩，故相同。反过来，若 $x$ 属于唯一 Cartan 子代数 $\mathfrak h$ 却不正则，则（a）给 $\mathfrak n\ne0$，（c）给无穷多个，矛盾。

---
