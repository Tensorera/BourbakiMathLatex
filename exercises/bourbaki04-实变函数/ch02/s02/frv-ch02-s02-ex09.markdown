## 题面

设 $\alpha$ 是一个数 $>0$，$f$ 是定义在区间 $[0, +\infty[, \geqslant 0$ 且递减的函数，使得积分 $\int_0^{+\infty} t^\alpha f(t) dt$ 收敛。证明：对所有 $x > 0$，有

$$
\int_ {x} ^ {+ \infty} f (t) d t \leqslant \left(\frac {\alpha}{(\alpha + 1) x}\right) ^ {\alpha} \int_ {0} ^ {+ \infty} t ^ {\alpha} f (t) d t.
$$

（先对 $f$ 在区间 $]0, a]$ 上取常值且对 $x > a$ 为零的情形证明，再对这种函数之和证明，一般情形通过取极限得到。）

{}

## 解答

对 \(A>0\)，函数 \(\mathbf1_{(0,A]}\) 的两个积分分别为 \((A-x)_+\) 与 \(A^{\alpha+1}/(\alpha+1)\)。当 \(A>x\) 时，其比
\[
(\alpha+1)\frac{A-x}{A^{\alpha+1}}
\]
在 \(A=(\alpha+1)x/\alpha\) 处达到最大值 \((\alpha/((\alpha+1)x))^\alpha\)，求导即可验证；\(A\le x\) 时比为零。故不等式对这些函数及其非负线性组合成立。

一般地，\(f(t)=\int_0^\infty\mathbf1_{\{f(t)>s\}}\,ds\)。因 \(f\) 递减，每个超水平集在 \((0,\infty)\) 上是这种初始区间，端点取舍不影响积分，且 \(s>0\) 时加权可积保证区间有界。用非负积分交换，逐个水平应用已证估计并积分，即得原式。

---
