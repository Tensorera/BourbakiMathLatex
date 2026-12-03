## 题面

设 A 为每个特征标都是厄米的交换幺对合 Banach 代数。假设对每个不可逆的厄米元 $x \in A$，有 $\|(x - \lambda)^{-1}\| = o(\mathcal{I}(\lambda)^{-2})$（当 $\lambda$ 保持 $\mathcal{I}(\lambda) \neq 0$ 而趋于 0 时）。则 A 的每个闭理想 I 都是一些极大理想的交。（设 $\varphi: A \longrightarrow A/I$ 为典范态射。设 $x \in A$ 使 $\varphi(x)$ 属于 A/I 的根。要证明 $\varphi(x) = 0$。化归到 $x$ 是厄米的情形。然后利用 I，第 161 页的习题 29。）

## 解答

设 $I$ 为真闭理想，$\pi:A\to A/I$ 为商映射。若 $\pi(x)$ 在商的根中，则 $x$ 在所有消去 $I$ 的特征下取零。因这些特征厄米，$x^*$ 也如此，故可分别处理 $x$ 的两个厄米部分。现令 $x=x^*$，$\bar x=\pi(x)$。若 $x$ 可逆，则其在非零幺商中的像可逆，不可能在根中；故可应用题设预解式估计。$\bar x$ 拟幂零，所以 $F(z)=(1-z\bar x)^{-1}$ 是整函数，其幂级数为 $\sum_{n\ge0}z^n\bar x^n$。

令 $z=re^{i\theta}$。当 $\sin\theta\ne0$，由 $\lambda=1/z$、商范数估计和题设，
$$
\frac{\sin^2\theta}{r}\,\|F(re^{i\theta})\|
\le \frac{\sin^2\theta}{r^2}\,\|(\lambda-x)^{-1}\|
=o(1).
$$
此界对 $\sin\theta\ne0$ 一致，因为题设的 $o$ 是对所有非实 $\lambda\to0$；在 $\sin\theta=0$ 处左端就是零。应用 I 第 161 页练习 29(b)，取三角多项式 $\sin^2\theta$ 及次数界 $1$，可知 $F$ 为常数。也可将上式乘 Fourier 指数积分：$\sin^2\theta$ 的最低频率为 $-2$，逐个提取 $F$ 的第 $n\ge1$ 次系数并除以 $r^n$，更低频率不存在、更高频率只贡献较低幂，令 $r\to\infty$ 得该系数为零。特别 $\bar x=0$。这证明 $A/I$ 无根，故它的极大理想之交为零，拉回即 $I$。$I=A$ 对应空交。

---
