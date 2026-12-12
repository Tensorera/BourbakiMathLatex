## 题面

设 $\mathbf{f}$ 是区间 $]a, +\infty[$ 上的规则函数；假设存在实递减函数 $g$（在 $]a, +\infty[$ 上），使得 $\| \mathbf{f}(x)\| \leqslant g(x)$（在这个区间上），且积分 $\int_{a}^{+\infty}g(t)dt$ 收敛。证明：级数 $\sum_{n=1}^{\infty}\mathbf{f}(a + nh)$ 对每个 $h > 0$ 绝对收敛，且

$$
\lim _ {h \rightarrow + \infty} h \sum_ {n = 1} ^ {\infty} \mathbf {f} (a + n h) = \int_ {a} ^ {+ \infty} \mathbf {f} (t) d t.
$$

## 解答

由 \(g\) 递减且非负，
\[
h\sum_{n\ge1}\|f(a+nh)\|
\le \sum_{n\ge1}\int_{a+(n-1)h}^{a+nh}g(t)\,dt
=\int_a^\infty g<\infty.
\]
故级数绝对收敛。题写的 \(h\to+\infty\) 时，实际极限总为零。利用每个网格区间的后半段可估计
\[
h\sum_{n\ge1}\|f(a+nh)\|
\le2\sum_{n\ge1}\int_{a+(n-1/2)h}^{a+nh}g(t)\,dt
\le2\int_{a+h/2}^\infty g\longrightarrow0.
\]
例如 \(f(t)=g(t)=e^{a-t}\) 的积分为 \(1\)，即反例。

等于积分的黎曼和极限应取 \(h\downarrow0\)。固定 \(a<r<R<\infty\)，落在 \([r,R]\) 内的和趋于该段积分。落在 \(r\) 以前的总范数至多 \(\int_a^r g\)，落在 \(R\) 以后的总范数至多 \(\int_{R-h}^\infty g\)，均由第一式逐项比较。依次令 \(h\downarrow0,r\downarrow a,R\to\infty\) 即得修正结论。

---
