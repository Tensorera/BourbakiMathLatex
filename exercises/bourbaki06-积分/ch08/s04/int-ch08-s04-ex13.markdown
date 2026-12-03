## 题面

设 G 为局部紧群，连续地从左边作用在一个波兰局部紧空间 T 中。设 β 是 G 上的一个左 Haar 测度，ν 是 T 上一个拟不变正测度，χ(s,x) 是 G × T 上一个 >0 的函数，满足 Ch. VII, §1 的 Exer. 13 的条件。

对 $f \in \mathrm{L}^p(\mathrm{T}, \nu)$ （ $1 \leqslant p < +\infty$ ），令

$$
\left(\gamma_ {\chi , p} (s) f\right) (x) = \chi (s ^ {- 1}, x) ^ {1 / p} f (s ^ {- 1} x).
$$

**a)** 证明对每个 $s \in G$ ，$\pmb{\gamma}_{\chi,p}(s)$ 是 $L^p(T, \nu)$ 的一个等距自同态。证明映射 $s \mapsto \pmb{\gamma}_{\chi,p}(s)$ 是 $G$ 在 $L^p(T, \nu)$ 中的一个线性表示（按 §2, No. 5 的方式论证）。

**b)** 设 $f \in \mathcal{L}^p(\mathbf{T}, \nu)$ ，并设 $h \in \mathcal{K}(\mathbf{G})$ 。证明函数

$$
(x, s) \mapsto f (s ^ {- 1} x) h (s) \chi (s ^ {- 1}, x) ^ {1 / p}
$$

是 $p$ 次方可积的（对 $\beta \otimes \nu$ ）（先从 $p = 1$ 的情形开始，并利用 §4, No. 1 的引理 1）。证明：若 $q$ 是与 $p$ 共轭的指数，且 $g \in \mathcal{L}^q(\mathrm{T}, \nu)$ ，则 $f(s^{-1}x)h(s)g(x)\chi(s^{-1},x)^{1/p}$ 对 $\beta\otimes\nu$ 可积（把 $h$ 写成 $h_1h_2$ 的形式，其中 $h_1,h_2$ 属于 $\mathcal{K}(\mathrm{G})$ ）。然后由 Lebesgue-Fubini 定理推出：对 $f\in\mathrm{L}^{p}(\mathrm{T},\nu)$ 与 $g\in\mathrm{L}^{q}(\mathrm{T},\nu)$ ，函数

$$
s \mapsto \int g (x) (\gamma_ {\chi , p} (s) f) (x) d \nu (x)
$$

是 $\beta$ -可测的。

**c)** 试利用 §4, No. 6 的 Prop. 18 的推论 2 以及 Ch. VI, §3, No. 1 的引理 1 证明：表示 $s \mapsto \gamma_{\chi,p}(s)$ （G 在 $L^p(T, \nu)$ 中的）对 $1 \leqslant p < +\infty$ 是连续的。

**d)** 此外假设对每个 $s \in G$ ，函数 $x \mapsto \chi(s^{-1}, x)$ 有界。对 $f \in L^{p}(T, \nu)$ ，令

$$
\left(\gamma_ {\chi} (s) f\right) (x) = \chi (s ^ {- 1}, x) f (s ^ {- 1} x).
$$

证明 $s \mapsto \gamma_{\chi}(s)$ 是 $G$ 在 $L^p(T, \nu)$ 中的一个连续表示（$1 \leqslant p < +\infty$ ）。（如同 §2, No. 5 的命题 9 的证明中那样，先证明 $s \mapsto \gamma_{\chi}(s)$ 是 $G$ 的一个表示，以 $L^p(T, \nu)$ 的自同态为值。然后注意：若 $f \in L^p(T, \nu)$ 且 $h \in \mathcal{K}(G)$ ，则 §4, No. 1 的引理 1 表明 $h(s)f(s^{-1}x)\chi(s^{-1}, x)$ 是 $p$ 次方可积的（对 $\beta \otimes \nu$ ）。证明的结尾与 c) 相同。）

## 解答

---
