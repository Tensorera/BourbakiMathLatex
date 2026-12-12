## 题面

设 s 是固定的实数；证明：当 t 趋于 $+\infty$ 或 $-\infty$ 时，有

$$
| \Gamma (s + i t) | \sim \sqrt {2 \pi} | t | ^ {s - 1 / 2} e ^ {- (\pi / 2) | t |}
$$

以及

$$
\frac {\Gamma^ {\prime} (s + i t)}{\Gamma (s + i t)} \sim \log | t |.
$$

## 解答

令 \(z=s+it\)。Stirling 展开在任何固定的闭子扇形 \(|\arg z|\le\pi-\varepsilon\) 内给出
\[
\log\Gamma(z)=(z-\tfrac12)\log z-z+\tfrac12\log(2\pi)+O(|z|^{-1}).
\]
主支 \(\log z\) 上，取实部并指数化，得
\[
|\Gamma(z)|=\sqrt{2\pi}|z|^{s-1/2}
  \exp(-s-t\arg z)(1+O(|z|^{-1})).
\]
固定 \(s\) 时，\(\arg z=\operatorname{sgn}(t)\pi/2-s/t+O(|t|^{-3})\)。所以 \(-s-t\arg z=-(\pi/2)|t|+o(1)\)，且 \(|z|\sim|t|\)，即得第一式。

沿此直线的大 \(z\) 附近，可在稍大扇形内取半径 \(c|z|\) 的圆盘。对上式解析余项用 Cauchy 估计，其导数为 \(O(|z|^{-2})\)。因此
\[
\Gamma'(z)/\Gamma(z)=\log z-\frac1{2z}+O(|z|^{-2}).
\]
因 \(\operatorname{Re}\log z\sim\log|t|\)，虚部有界，商与 \(\log|t|\) 的比趋于 \(1\)。

---
