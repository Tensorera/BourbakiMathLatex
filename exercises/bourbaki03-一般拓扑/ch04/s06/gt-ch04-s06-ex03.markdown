## 题面

a) 对每个区间 $\mathbf{I} \subset \mathbb{R}$ ，用 $\mathbf{G}(\mathbf{I})$ 表示 $\mathbf{I}$ 到其自身的所有同胚所成的群。试证：若 $\mathbf{I}$ 与 $\mathbf{J}$ 是 $\mathbb{R}$ 的任意两个区间，每个都含多于一个点，则 $\mathbf{G}(\mathbf{I})$ 与 $\mathbf{G}(\mathbf{J})$ 同构。在 $\mathbf{G}(\mathbf{I})$ 中，递增同胚所成的集 $\mathbf{F}(\mathbf{I})$ 是指数为 2 的正规子群。

b) 设 $\mathbf{G} = \mathbf{G}(\mathbf{R})$ ， $\mathbf{F} = \mathbf{F}(\mathbf{R})$ 。对每个 $f \in \mathbf{G}$ 与每个 $x \in \mathbf{R}$ ，用 $\sigma(x; f)$ 表示 $\operatorname{sgn}(f(x) - x)$ 。设 $\mathbf{T}^{+}$ （相应地 $\mathbf{T}^{-}$ ）是所有这样的 $f \in \mathbf{F}$ 所成之集：$\sigma(x; f)$ 等于 $\mathfrak{I}$ （相应地 $-\mathfrak{I}$ ）且在 $\mathbf{R}$ 上为常数。试证：$\mathbf{T}^{+}$ （相应地 $\mathbf{T}^{-}$ ）的每个元素在 $\mathbf{F}$ 中共轭于平移 $x \to x + \mathfrak{I}$ （相应地 $x \to x - \mathfrak{I}$ ）。[若 $f \in \mathbf{T}^{+}$ ，考察点列 $f^{n}(0), n \in \mathbf{Z}$ ]。

c) 设 $T = T^{+} \cup T^{-}$ 。试证：每个不属于 T 的 $f \in F$ 都是 $T_{*}$ 中两个元素在 F 中的乘积[在 F 中写 $f = f_{1}f_{2}$ ，其中 $f_{1}(x) = \sup (x, f(x))$ ， $f_{2}(x) = \inf (x, f(x))$ ；若 g 是平移 $x \to x + 1$ ，则 $f_{1}g$ 与 $g^{-1}f_{2}$ 属于 T]。

d) 两个元素 $f, g$ 在 $F$ 中共轭，当且仅当存在 $s \in F$ ，使得 $\sigma(x; f) = \sigma(s(x); g)$ 对一切 $x \in \mathbb{R}$ 成立。[考察连通分支 $I_n$ ——即所有 $x$ （满足 $\sigma(x; f) \neq 0$ ）所成的开集的连通分支；注意 $F(I_n)$ 与 $F$ 同构（由 $a$ ）并用 $b$ ]。特别地，若 $[a, b]$ 是 $R$ 的一个区间，使得 $\sigma(a; f) = \sigma(b; f) = 0$ 对某个 $f \in F$ 成立，则如下元素 $f'$ 属于 $F$ ：它与 $f$ 相重合（对 $x \leqslant a$ 或 $x \geqslant b$ ），且满足 $f'(x) = x + \varepsilon(f(x) - x)$ （对 $a < x < b$ ，其中 $0 < \varepsilon < 1$ ）——这个元素与 $f$ 在 $F$ 中共轭。

e) 设 $f \in F$ ，并设 $a, b, c, d$ 是四个实数，满足 $a < c < b < d$ ，且 $f(x) - x = 0$ 对 $x = a, x = b, x = c, x = d, \sigma(x; f) = 1$ 成立（于 $a < x < c$ 与 $b < x < d$ ）。设 $a', b'$ 是两个数，满足 $a \leqslant a' < c$ 与 $b < b' \leqslant d$ ；令 $J = [a, b], J' = [a', b']$ ，并用 $f_1$ 表示 $f$ 在 $J$ 上的限制；于是 $f_1 \in F(J)$ 。试证：存在一个递增同胚 $s$ （ $J$ 到 $J'$ 上的），使得元素 $f_2 = sf_1s^{-1}$ （ $F(J')$ 的）满足：$f_2(x) > f^{-1}(x)$ 每当 $a' < x < b'$ [用 $d$ ]。

$f)$ 设 $f \in \mathbf{F}$ ，并设 $[a, b]$ 是 $\mathbf{R}$ 的一个区间，使得 $f(x) - x = 0$ 对 $x = a$ 与 $x = b$ 成立，$\sigma(x; f) = -1$ 对 $x < a$ 成立，且 $\sigma(x; f) = +1$ 对 $x > b$ 成立。试证：存在 $g \in \mathbf{F}$ ，它共轭于 $f$ （在 $\mathbf{F}$ 中），使得 $g(x) > f(x)$ 对一切 $x \in \mathbf{R}$ 成立（同样的方法）。

$g$ ) 用 $\mathbf{H}^{+}$ （相应地 $\mathbf{H}^{-}$ ）表示 $\mathbf{F}$ 的由所有这样的 $f\in \mathbf{F}$ 组成的正规子群：$f(x) = x$ 在 $+\infty$ （相应地 $-\infty$ ）的一个邻域内成立。试证：$\mathbf{H}^{+},\mathbf{H}^{-}$ 与 $\mathbf{H} = \mathbf{H}^{+}\cap \mathbf{H}^{-}$ 是 $\mathbf{F}$ 的除 $\mathbf{F}$ 与 $\{e\}$ 外仅有的正规子群。[若 $\mathbf{N}$ 是 $\mathbf{F}$ 的一个正规子群，异于 $\mathbf{F}$ ，且 $f\in \mathbf{N}$ 不属于 $\mathbf{H}^{+}$ ，试证存在一个元素 $g\in \mathbf{N}$ ，使得所有 $x\in \mathbf{R}$ （对其有 $\sigma (x;g) = +1$ ）所成之集是一个区间 $[a, + \infty ]$ ，并且 $g(x) = x$ 对 $x\leqslant a$ 成立。为此，利用 $e)$ 与 $f)$ 的构造，以及 $b)$ 与 $c)$ 。要证明 $\mathbf{N}$ 不包含除 $\mathbf{H}$ 与 $\{e\}$ 外的在 $\mathbf{F}$ 中正规的子群，考察一个元素 $f\in \mathbf{H}$ ，它异于 $e$ ；设 $a$ 与 $b$ 是所有这样的 $x\in \mathbf{R}$ （$\sigma (x;f)\neq 0$ ）所成之集的下确界与上确界（由假设二者均有限）。然后注意 $\mathrm{F}([a,b])$ 同构于 $\mathbf{F}$ ，并用前面的结果]。

h) 试证：群 H 是单群。（与证明 H 不含在 F 中正规的非平凡子群的方法相同）。

## 解答

---
