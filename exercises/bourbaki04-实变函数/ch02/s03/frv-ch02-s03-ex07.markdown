## 题面

设 $f$ 是在区间 $]0, +\infty[$ 上定义且具有连续导数的实函数，并且使得

$$
\lim _ {x \to 0} f (x) = \lim _ {x \to + \infty} f (x) = 0.
$$

积分 $\int_0^{+\infty}f'(\alpha t)dt$ 在每个有界区间 $]0,a]$ 上都有定义且连续；试证积分 $\int_0^{+\infty}dt\int_0^a f'(\alpha t)d\alpha$ 可能不存在，也可能不同于

$$
\int_ {0} ^ {a} d \alpha \int_ {0} ^ {+ \infty} f ^ {\prime} (\alpha t) d t.
$$

## 解答

由换元，对每个 \(\alpha>0\) 有
\[
\int_0^\infty f'(\alpha t)\,dt
=\alpha^{-1}(f(\infty)-f(0+))=0 .
\]
这作为 \(\alpha\) 的函数恒为零，故第二个迭代积分为零。反过来，对每个 \(t>0\) 有 \(\int_0^a f'(\alpha t)d\alpha=f(at)/t\)，故第一个迭代积分正是 \(\int_0^\infty f(s)ds/s\)。

取 \(f(s)=e^{-s}-e^{-2s}\)，它满足两端条件，而 \(f(s)/s=\int_1^2 e^{-rs}\,dr\)，所以第一个积分等于 \(\int_1^2 dr/r=\log2\)。取 \(f(s)=s/((1+s)\log(e+s))\)，它同样满足条件且光滑；但 \(f(s)/s\sim 1/(s\log s)\) 于无穷处，故第一个积分发散。

---
