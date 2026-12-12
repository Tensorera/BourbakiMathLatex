## 题面

**a)** 设 $a, b$ 是赋范空间 $\mathbf{E}$（在域 $\mathbf{R}$ 上）中的两点。用 $\delta(\mathbf{A})$ 表示有界集 $\mathbf{A}$（在 $\mathbf{E}$ 中）的直径（使用 $\mathbf{E}$ 上由范数导出的距离），并归纳地定义有界集的序列 $(\mathbf{B}_n)_{n \geqslant 1}$（在 $\mathbf{E}$ 中），使其满足下列条件：$\mathbf{B}_1$ 是诸 $x \in \mathbf{E}$（满足 $\|x - a\| = \|x - b\| = \frac{1}{2}\|a - b\|$）组成的集；当 $n > 1$ 时，$\mathbf{B}_n$ 是诸 $x \in \mathbf{B}_{n-1}$（满足 $\|x - y\| \leqslant \frac{1}{2}\delta(\mathbf{B}_{n-1})$，对所有 $y \in \mathbf{B}_{n-1}$）组成的集。证明诸 $\mathbf{B}_n$ 的交恰好是单点 $\frac{1}{2}(a + b)$（注意 $\delta(\mathbf{B}_n) \leqslant \frac{1}{2}\delta(\mathbf{B}_{n-1})$）。

**b)** 由 $a)$ 推出：若 $u$ 是实 Banach 空间 $E$ 到实 Banach 空间 $F$ 上的一个等距，则 $u$ 是 $E$ 到 $F$ 上的一个仿射线性映射。

## 解答

**a)** 记 $m=(a+b)/2$。$B_1$ 含 $m$，且在反射 $x\mapsto2m-x$ 下稳定。若 $B_{n-1}$ 如此，则每个 $y\in B_{n-1}$ 都满足 $\|m-y\|=\|y-(2m-y)\|/2\le\delta(B_{n-1})/2$，故 $m\in B_n$，反射亦保持其定义条件。对 $x,y\in B_n$，因 $y\in B_{n-1}$，有 $\|x-y\|\le\delta(B_{n-1})/2$。因此直径趋零，交恰为 $\{m\}$。

**b)** 满射等距串联地把每个 $B_n(a,b)$ 送到 $B_n(u(a),u(b))$，故保存中点。令 $v=u-u(0)$，它保存中点且固定 $0$，遂有 $v(2x)=2v(x)$ 及 $v(x+y)=v(x)+v(y)$。它保持有理倍乘，再用连续性得到实线性，故 $u$ 仿射。

---
