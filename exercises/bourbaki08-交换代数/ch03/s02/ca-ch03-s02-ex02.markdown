## 题面

**第 2 题**

设 K 为特征 $\neq2$ 的交换域，A 为二元不定元的形式幂级数环 K[[X, Y]]。

**(a)** 证明在 A 中主理想 $\mathfrak{p} = (\mathrm{X}^2 -\mathrm{Y}^3)$ 是素理想。（若两个形式幂级数的乘积 $f(\mathbf{X},\mathbf{Y})g(\mathbf{X},\mathbf{Y})$ 被 $\mathbf{X}^2 -\mathbf{Y}^3$ 整除，先注意到 $f(\mathrm{T}^3,\mathrm{T}^2) = 0$ 或 $g(\mathrm{T}^3,\mathrm{T}^2) = 0$ 在形式幂级数环 $\mathbf{K}[[\mathrm{T}]]$ 中成立；例如假设 $f(\mathrm{T}^3,\mathrm{T}^2) = 0$，先证明 $f(\mathbf{X},\mathbf{Y}^2)$ 被 $\mathbf{X} - \mathbf{Y}^3$ 以及 $\mathbf{X} + \mathbf{Y}^3$ 整除，再考察 $f(-\mathbf{Y}^3 +\mathbf{X},\mathbf{Y}^2)$，最后证明 $f(\mathbf{X},\mathbf{Y}^2)$ 被 $\mathbf{X}^2 -\mathbf{Y}^6$ 整除。)

**(b)** 设 $m$ 为 $AX + AY$ 这一 $A$ 的极大理想。证明 $p$ 关于 $m$-进拓扑在 $A$ 上是闭的（关于此拓扑 $A$ 是 Hausdorff 且完备的），但在环 $\text{gr}(A)$ 中，$\text{gr}(p)$ 不是素理想（$p$ 赋予由 $A$ 上滤过诱导的滤过）。

## 解答

**(a)** 考虑连续代入同态 $A\to K[[T]]$，$X\mapsto T^3,\ Y\mapsto T^2$。模 $X^2-Y^3$ 每个级数都可化为 $a(Y)+Xb(Y)$：逐单项式将 $X^{2k}$ 换成 $Y^{3k}$，差用等比式除以 $X^2-Y^3$。所得商的各差项的最低总次数随原单项式总次数趋于无穷大，所以这个逐项过程在 $(X,Y)$-进拓扑下给出真实级数。代入后，$a(T^2)$ 只含偶次项，$T^3b(T^2)$ 只含奇次项；和为零迫使两者均零。故代入的核正是 $\mathfrak p$，目标是整环，故 $\mathfrak p$ 素。这一推导其实也适用于特征 $2$。

**(b)** 代入同态连续而目标 Hausdorff，故核闭。$\operatorname{gr}_{\mathfrak m}A=K[x,y]$，$X^2-Y^3$ 的初式为 $x^2$。齐次初式对乘积可相乘，因为此分次环是整环。因此对 $\mathfrak p$ 的诱导滤过，$\operatorname{gr}(\mathfrak p)=(x^2)$。其中有 $x^2$ 而无 $x$，故不素。

---
