## 题面

设 $\mathbf{f}$ 是紧区间 $\mathrm{I} = [a, b]$ 上的规则函数。证明：对每个 $\varepsilon > 0$，存在一个连续函数 $\mathbf{g}$（在 $\mathrm{I}$ 上），使得 $\int_{a}^{b} \| \mathbf{f}(t) - \mathbf{g}(t) \| dt \leqslant \varepsilon$（化为 $\mathbf{f}$ 是阶梯函数的情形）。由此推出存在一个多项式 $\mathbf{h}$（系数在 E 中），使得 $\int_{a}^{b} \| \mathbf{f}(t) - \mathbf{h}(t) \| dt \leqslant \varepsilon$。

## 解答

给定 \(\eta>0\)，取阶梯函数 \(s\) 使 \(\|f-s\|_\infty<\eta\)。取围绕其有限个分点的互不相交的小区间，在各区间内用线性插值连接其左右常值，端点 \(a,b\) 处可用内侧常值。在其余部分保持 \(s\) 不变，得到连续的 \(g\)，且 \(\|g\|_\infty\le\|s\|_\infty\)。\(s\) 与 \(g\) 的差的积分至多为这些小区间总长乘 \(2\|s\|_\infty\)。先取 \(\eta\) 使 \((b-a)\eta<\varepsilon/2\)，再取足够短的区间，即得所求。

为得到多项式，先以积分误差小于 \(\varepsilon/2\) 完成这一步。所得 \(g\) 的值在有限维空间内，因为它是阶梯常值的分段线性组合。对它在该空间一组基底下的有限个实坐标应用魏尔斯特拉斯逼近，得到向量多项式 \(h\)，并可令 \((b-a)\|g-h\|_\infty<\varepsilon/2\)。三角不等式给出结论。退化区间的积分均为零。

---
