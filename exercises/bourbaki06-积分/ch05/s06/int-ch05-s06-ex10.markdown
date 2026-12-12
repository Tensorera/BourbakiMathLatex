## 题面

在区间 $\mathbf{I} = ]0,1[$（含于 $\mathbf{R}$）中定义函数 $g$ 为 $g(t) = -\sqrt{n}$（当 $\frac{1}{2}\left(\frac{1}{n} + \frac{1}{n+1}\right) < t \leqslant \frac{1}{n}$ 时）与 $g(t) = \sqrt{n}$（当 $\frac{1}{n+1} < t \leqslant \frac{1}{2}\left(\frac{1}{n} + \frac{1}{n+1}\right) (n = 1,2,\ldots)$ 时），并把 $g$ 延拓为在 $\mathbf{R} - \mathbf{I}$ 上取 0；$g$ 对 Lebesgue 测度可积。令

$$
\mathrm{G} (x) = \int_ {0} ^ {x} g (t) d t;
$$

证明：函数 $f$（等于 $1 / \sqrt{x}$（在 $[-1, +1]$ 上），在其外等于 0，且对 Lebesgue 测度可积）使得 $t \mapsto f(\mathrm{G}(t))g(t)$ 在 I 上不可积。

## 解答

题面在负 \(x\) 处的 \(1/\sqrt{x}\) 无实数意义，可取 \(f(x)=x^{-1/2}\) 于 \(0<x\le1\)，其余为零（或用 \(|x|^{-1/2}\) 作双侧版本，结论相同）。它 Lebesgue 可积。

第 \(n\) 个区间 \(J_n=(1/(n+1),1/n]\) 的长度为 \(\ell_n=1/[n(n+1)]\)，故
\(\int_0^1|g|=\sum_n\sqrt n\,\ell_n<\infty\)。每个 \(J_n\) 上先以 \(+\sqrt n\) 积分半段，再以 \(-\sqrt n\) 积分半段，总量零。因此 \(G\) 从该区间左端的零线性上升到 \(H_n=\sqrt n\,\ell_n/2\)，再线性下降到零。两半段分别作线性换元给出
\[
 \int_{J_n}|f(G(t))g(t)|\,dt
 =2\int_0^{H_n}x^{-1/2}\,dx
 =4\sqrt{H_n}.
\]
但 \(H_n=1/[2\sqrt n(n+1)]\)，故该系列与 \(\sum n^{-3/4}\) 同阶并发散。因而复合乘积不 Lebesgue 可积。

---
