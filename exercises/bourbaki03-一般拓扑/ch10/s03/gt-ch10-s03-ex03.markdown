## 题面

设 $\mathbf{X}$ 是度量空间，$d$ 是 $\mathbf{X}$ 上的度量。对每个 $x \in \mathbf{X}$ ，设 $d_x$ 是实值函数 $y \to d(x, y)$ ，它在 $\mathbf{X}$ 上连续。证明映射 $x \to d_x$ 是 $\mathbf{X}$ 到 $\mathcal{C}_u(\mathbf{X}; \mathbf{R})$ 的一个子空间上的等距映射[该子空间赋有伪度量 $\delta(u, v) = \sup_{x \in \mathbf{X}} |u(x) - v(x)|$ ]。

## 解答

三角不等式给出
\[
 |d(x,y)-d(x',y)|\le d(x,x')
\]
对所有 \(y\in X\) 成立，而在 \(y=x\) 时取到等号。所以 \(\delta(d_x,d_{x'})=d(x,x')\)。各 \(d_x\) 连续，公式又表明映射单射并保持距离，故是到其像的等距同构。整个函数空间上 \(\delta\) 可以取 \(+\infty\)，此处像内各距离均有限。

---
