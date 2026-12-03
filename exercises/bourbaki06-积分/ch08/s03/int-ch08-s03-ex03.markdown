## 题面

对 $x = (x_{1}, \ldots, x_{n}) \in \mathbf{R}^{n}$ ，置 $|x|^{2} = x_{1}^{2} + \cdots + x_{n}^{2}$ 。设 $M_{1}$ 为这样的测度 $\mu$ （在 $R^{n}$ 上）所成的集合：存在一个实数 k 使得函数 $(1 + |x|^{2})^{k}$ 是 $\mu$ -可积的。设 $M_{2}$ 为这样的测度 $\nu$ （在 $R^{n}$ 上）所成的集合：对每个 k，函数 $(1 + |x|^{2})^{k}$ 都是 $\nu$ -可积的。证明：若 $\mu \in M_{1}$ 且 $\nu \in M_{2}$ ，则 $\mu$ 与 $\nu$ 可卷积，且 $\mu * \nu \in M_{1}$ ；若 $\mu \in M_{2}$ 且 $\nu \in M_{2}$ ，则 $\mu * \nu \in M_{2}$ 。（先证明：若 $u \geqslant 0$ ，$v \geqslant 0$ ，则

$$
(1 + u ^ {2}) (1 + v ^ {2}) \geqslant \frac {1}{3} (1 + (u + v) ^ {2});
$$

由此推出，对任意的 $x, y$ （在 $\mathbf{R}^n$ 中），

$$
1 + | x | ^ {2} \leqslant 3 (1 + | y | ^ {2}) (1 + | x + y | ^ {2}).
$$

然后设 $\mu \in \mathcal{M}_1$ ，$\nu \in \mathcal{M}_2$ ，其中 $\mu \geqslant 0$ ，$\nu \geqslant 0$ 。设 $f$ 是一个连续函数 $\geqslant 0$ （在 $\mathbf{R}^n$ 上）。存在一个 $k$ 使得 $\mu = (1 + |x|^2)^k \cdot \mu_1$ ，其中 $\mu_1$ 有界；令 $\nu_1 = (1 + |x|^2)^k \cdot \nu$ ，它是有界的。于是

$$
\int^ {*} f (x + y) d \mu (x) d \nu (y) \leqslant 3 ^ {k} \int^ {*} (1 + | x | ^ {2}) ^ {k} f (x) d (\mu_ {1} * \nu_ {1}) (x).
$$

由此得到 $\mu$ 与 $\nu$ 的可卷积性以及 $\mu * \nu \in \mathcal{M}_1$ 这一事实。对 $\mu, \nu$ （$\mathcal{M}_2$ 中的）类似地论证。）

## 解答

---
