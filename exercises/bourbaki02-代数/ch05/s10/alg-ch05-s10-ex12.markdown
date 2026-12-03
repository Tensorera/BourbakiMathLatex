## 题面

设 K 为无限域，N 为 K 的 n 次伽罗瓦扩张， $f \in K[X]$ 为 N 中一个元素 $\theta$ 的极小多项式，使得 $\mathbf{N} = \mathbf{K}(\theta)$ 。群 $\Gamma = \operatorname{Gal}(N/K)$ 可以作用在 N[X] 中的多项式上，方式是作用于这些多项式的系数。

a) 设 $g \in \mathbb{N}[\mathbf{X}]$ 为次数 $\leqslant n - 1$ 的、使得 $g(\theta) = 1$ , $g(\sigma(\theta)) = 0$ （对所有 $\sigma \neq 1$ ， $\Gamma$ 中的）的多项式。对于每个子群 $\Delta$ （ $\Gamma$ 的），令 $p_{\Delta} \in \mathbb{N}[\mathbf{X}]$ 为多项式 $\det(\sigma\tau(g))_{\sigma \in \Delta, \tau \in \Delta}$ 。证明

$$
p _ {\Delta} ^ {2} \equiv \sum_ {\sigma \in \Delta} \sigma (g) \mod f
$$

并推导出 $p_{\Delta} \neq 0$ .

b) 推导出存在一个元素 $\alpha \in K$ ，使得对于每个子群 $\Delta$ （ $\Gamma$ 的）， $g(\alpha)$ 在子域 $k(\Delta)$ 上的共轭元构成 N 在 $k(\Delta)$ 上的一个正规基.

## 解答

**(a)** 写 $\Gamma=G$。插值给出题述 $g\in N[X]$。对任意 $\rho\in G$，在 $X=\rho(\theta)$ 时有
$$
(\sigma\tau(g))(\rho(\theta))=
\begin{cases}1&\text{若 }\sigma\tau=\rho,\\0&\text{否则。}\end{cases}
$$
若 $\rho\in\Delta$，这是一个置换矩阵，行列式的平方为 $1$；若 $\rho\notin\Delta$，矩阵全零。$\sum_{\sigma\in\Delta}\sigma(g)$ 在相同点上的值也分别为 $1,0$。$f$ 的根互异，故两多项式之差被 $f$ 整除。在 $\theta$ 处为 $1$ 又说明 $p_\Delta\ne0$。

**(b)** $G$ 的子群只有有限多个，每个 $p_\Delta$ 非零。因 $K$ 无限，可选 $\alpha\in K$ 同时避开它们的零点。记 $z=g(\alpha)$。若 $\sum_{\tau\in\Delta}a_\tau\tau(z)=0$、$a_\tau\in N^\Delta$，对各 $\sigma\in\Delta$ 作用后得到系数矩阵 $(\sigma\tau(g)(\alpha))$。它的行列式是 $p_\Delta(\alpha)\ne0$，故所有系数为零。又这些元素的数目等于 $[N:N^\Delta]$，所以给出正规基。

---
