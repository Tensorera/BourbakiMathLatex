## 题面

设 $x_0 \in \mathbf{R}^n$ ，$r > 0$ 且 $t > 1$ 。存在 $\varphi \in \mathcal{D}(\mathbf{R}^n)$ 使得

**(i)** 我们有 $0 \leqslant \varphi \leqslant 1$ ；

**(ii)** $\varphi(x)=1$ 对 $\|x-x_{0}\|\leqslant r$ 成立，且 $\varphi(x)=0$ 对 $\|x-x_{0}\|\geqslant tr$ 成立；

**(iii)** 对每个 $\alpha \in \mathbf{N}^n$ ，我们有

$$
\sup _ {x \in \mathbf {R} ^ {n}} | \partial^ {\alpha} \varphi (x) | \leqslant \alpha ! ((t - 1) r) ^ {| \alpha |}.
$$

## 解答

对 $n\ge1$，题列 (iii) 不可能与 (i)、(ii) 同时成立。令 $s=(t-1)r>0$，取任一坐标方向上的直线 $x=x_0+he_1$。限制函数 $F(h)=\varphi(x_0+he_1)$ 满足 $\sup |F^{(m)}|\le m!s^m$。Taylor 余项在任一点展开时至多为 $(s|\Delta h|)^{m+1}$，所以 $F$ 在每点半径 $1/s$ 内等于其 Taylor 级数。这使 $F$ 成为整条实直线上的实解析函数。它却在 $|h|\ge tr$ 为零，并满足 $F(0)=1$，与解析函数的恒等定理矛盾。即使把 (iii) 中的 $s^{|\alpha|}$ 改成倒数，仍是同一个解析性障碍。

通常的截断结论可以保留 (i)、(ii)，并将 (iii) 改为对每个 $\alpha$ 有 $\|\partial^\alpha\varphi\|_\infty\le C_{n,\alpha}s^{-|\alpha|}$，其中常数允许依赖 $\alpha$。例如将球 $B(x_0,r+s/2)$ 的示性函数与积分为一、支撑在 $B(0,s/3)$ 的非负光滑核卷积。对 $|x-x_0|\le r$，整份核都落在球内；对 $|x-x_0|\ge r+s$，整份核都落在球外。核是固定测试函数的按尺度缩放，求导后用其 $L^1$ 范数正得到上述估计。维数 $n=0$ 时只有一个点，取 $\varphi=1$ 即可。

---
