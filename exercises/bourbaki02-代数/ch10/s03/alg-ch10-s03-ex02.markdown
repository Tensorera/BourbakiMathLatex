## 题面

我们假设环 A 是交换的。设 B 为一个 A-代数；对 $n \geqslant 0$ ，我们用 $\mathcal{A}^{n}(\mathbf{B})$ 表示 $(n + 1)$ 个都等于 B 的模在 A 上的张量积。我们设 $\mathcal{A}^{n}(\mathbf{B}) = 0$ （当 $n < 0$ ），并设 $\mathcal{A}(\mathbf{B}) = \bigoplus \mathcal{A}^{n}(\mathbf{B})$ 。我们通过如下设定，定义 $\mathcal{A}(\bar{\mathbf{B}})$ 的一个次数递增 +1 的分次 A-自同态：

$$
d (b _ {0} \otimes \dots \otimes b _ {n}) = \sum_ {i = 0} ^ {n + 1} (- 1) ^ {i} b _ {0} \otimes \dots \otimes b _ {i - 1} \otimes 1 _ {\mathbf {B}} \otimes b _ {i} \otimes \dots \otimes b _ {n} \quad \text { for } b _ {0}, \dots , b _ {n} \in \mathbf {B}.
$$

a) 证明 $d \circ d = 0$ ，使得 $(\mathcal{A}(\mathbf{B}), d)$ 是 A-模的一个复形。若 M 是 A-模，我们记 $\mathcal{A}(\mathbf{B}, \mathbf{M})$ 为满足 $\mathcal{A}^{n}(\mathbf{B}, \mathbf{M}) = \mathcal{A}^{n}(\mathbf{B}) \otimes_{\mathbf{A}} \mathbf{M}$ 的复形，其微分为 $d \otimes 1_{\mathbf{M}}$ 。 b) 假设代数 B 是忠实平坦的 A-模（X，第 169 页，习题 9）。证明复形 $\mathcal{A}(\mathbf{B}, \mathbf{M})$ 定义了 A-模 M 的一个右分解。（只需验证复形 $\mathbf{B} \otimes_{\mathbf{A}} \mathcal{A}(\mathbf{B}, \mathbf{M})$ 定义了 $\mathbf{B} \otimes_{\mathbf{A}} \mathbf{M}$ 的一个分解；构造这两个复形之间的一个 A-线性同伦等价。）

## 解答

a) 插入两个单位的同一张量出现两次，交换插入的先后时第二个位置的指标差一，故符号相反。于是 $d^2=0$。

b) 以 $m\mapsto1\otimes m$ 增广。张量 $B$ 后，从次数 $n$ 到 $n-1$ 的同伦将最左的额外 $B$ 因子和紧接着的第一个因子相乘，即
$$
h(b\otimes b_0\otimes\cdots\otimes b_n\otimes m)
=bb_0\otimes b_1\otimes\cdots\otimes b_n\otimes m.
$$
在 $hd$ 中，在 $b_0$ 前插单位的一项给出恒等，其他项与 $dh$ 成对抵消；在增广次数也有 $hd=1$。因此张量后的增广复形可缩，忠实平坦性反映正合性。

---
