## 题面

¶ 对复数的每个有限序列 $s = (z_k)_{k \in \mathbf{I}}$ ，令

$$
\sum_ {k \in \mathbf {I}} | z _ {k} | = \rho_ {s} \cdot \sup _ {\mathbf {J} \subset \mathbf {I}} \left| \sum_ {k \in \mathbf {J}} z _ {k} \right|
$$

（参看第七章，§ 3，第 1 号，命题 2）。

a) * 若 $z_{k} = r_{k} (\cos \varphi_{k} + i \sin \varphi_{k})$ ，其中 $r_{k} = |z_{k}|$ ，而 $\varphi_{k}$ 是 $z_{k}$ 的辐角的主弧度测度，令

$$
f (\varphi) = \sum_ {k \in \mathbf {I}} r _ {k} (\cos (\varphi - \varphi_ {k})) ^ {+}
$$

对每个 $\varphi \in [0, 2\pi[$ 成立。证明 $f(\varphi)$ 在区间 $[0, 2\pi[$ 中的上确界等于 $\sup_{J \subset I} \left| \sum_{k \in J} z_k \right|$ 。考察积分 $\int_0^{2\pi}f(\varphi)d\varphi$ ，推出：对一切有限序列 $s$ 有 $\rho_{s}\leqslant \pi$ ，且不存在有限序列 $(z_k) = s$ 使得 $\rho_{s} = \pi$

b) 证明：对每个 $\varepsilon > 0$ ，存在有限序列 $(z_k) = s$ 使得 $\rho_s > \pi - \varepsilon$ （取 $z_k$ 为一个次数足够高的二项方程的根）。*

## 解答

设至少一项非零，使题中比值有定义。零项可忽略。

**(a)** 对固定 $\varphi$，可选入第 $k$ 项当且仅当它在该方向的投影为正，故
\[
f(\varphi)=\max_{J\subset I}\operatorname{Re}\left(e^{-i\varphi}\sum_{k\in J}z_k\right).
\]
对 $\varphi$ 取最大值可与有限个 $J$ 的最大值交换。对每个 $J$，沿和的方向投影最大即等于其模，因此得到所求等式。又 $\int_0^{2\pi}(\cos\theta)^+d\theta=2$，故 $f$ 的平均值为 $\sum_k|z_k|/\pi$，推出 $\rho_s\le\pi$。

如果等号成立，则连续周期函数 $f$ 必处处等于其正平均值。但在去掉有限个各余弦为零的角后，每个区间内恒定选中同一批余弦，因而 $f''=-f$；正的常函数不满足此式，矛盾。故实际有 $\rho_s<\pi$。若全为零，题面等式本身不能定义唯一的 $\rho_s$。

**(b)** 取 $z_k=e^{2\pi i k/N}$，$0\le k<N$。$f(\varphi)/N$ 是周期函数 $(\cos t)^+$ 的等距 Riemann 和，平移网格由 $\varphi$ 决定。由于被积函数一致连续，网格每段误差至多其在尺度 $2\pi/N$ 的振幅，所以一致趋向平均值 $1/\pi$。因此 $\max f/N\to1/\pi$，即 $\rho_s=N/\max f\to\pi$，从而可使 $\rho_s>\pi-\varepsilon$。

---
