## 题面

¶ 设 X 是一个紧度量空间，d 是它的度量。证明：若 f 是 X 到 X 中的映射，使得对 X 的每一对点 x、y 有 $d(f(x), f(y)) \geqslant d(x, y)$ ，则 f 是 X 到其自身上的一个等距映射。[设 a、b 是 X 的任意两点，令 $f^n = f^{n-1} \circ f$ ，$a_n = f^n(a)$ ，$b_n = f^n(b)$ ；证明对每个 $\varepsilon > 0$ ，存在指标 k 使得 $d(a, a_k) \leqslant \varepsilon$ 且 $d(b, b_k) \leqslant \varepsilon$ （选取 $(a_n)$ 与 $(b_n)$ 的适当子序列）；由此推出 $d(a_1, b_1) = d(a, b)$ ，且 $f(\mathbf{X})$ 在 X 中稠密。]

## 解答

固定 $a,b\in X$，令 $a_n=f^n(a),b_n=f^n(b)$。对任意 $\epsilon>0$，由 $X^2$ 全有界，有 $m>n\ge0$ 使 $d(a_n,a_m)<\epsilon$、$d(b_n,b_m)<\epsilon$。由扩距性迭代，$k=m-n$ 满足 $d(a,a_k)<\epsilon$、$d(b,b_k)<\epsilon$。所以
\[
d(a,b)\le d(f(a),f(b))\le d(a_k,b_k)\le d(a,b)+2\epsilon.
\]
令 $\epsilon\to0$ 即得保持距离，从而 $f$ 连续且单射。上述近回归也表明 $a$ 任意接近 $a_k\in f(X)$；故像稠密，且因连续像紧而闭，所以像为 $X$。

---
