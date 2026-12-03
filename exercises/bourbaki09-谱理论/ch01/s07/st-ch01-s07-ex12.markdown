## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

设 $u$ 为 Banach 空间 E 的一个自同态。用 $\sigma_{a}(u)$ 表示满足下列条件的 $\lambda\in\mathbf{C}$ 所成的集合：对每个 $\alpha\in\mathbf{R}_{+}^{*}$，存在 $x\in\mathrm{E}$ 使 $\|\lambda x-u(x)\|<\alpha\|x\|$。

**a)** 证明 $\sigma_{a}(u)$ 是 $\sigma(u)$ 的一个闭子集。

**b)** 证明 $\sigma_{a}(u)$ 包含 $\sigma(u)$ 的边界。

## 解答

令 $m(\lambda)=\inf_{\|x\|=1}\|(\lambda-u)x\|$，则 $\sigma_a(u)=\{m=0\}$。

**a)** $|m(\lambda)-m(\mu)|\le|\lambda-\mu|$，所以零集闭。若 $\lambda-u$ 可逆，便有 $m(\lambda)\ge\|(\lambda-u)^{-1}\|^{-1}>0$，故 $\sigma_a(u)\subset\operatorname{Sp}(u)$。

**b)** 对 $\lambda\in\partial\operatorname{Sp}(u)$，选预解点 $\lambda_j\to\lambda$。由 Neumann 估计，$\|R(u,\lambda_j)\|\ge|\lambda_j-\lambda|^{-1}$，否则 $\lambda-u$ 仍可逆。选单位 $y_j$ 使 $\|R(u,\lambda_j)y_j\|\ge\|R(u,\lambda_j)\|/2$，并令 $x_j$ 为该像归一化。于是 $(\lambda_j-u)x_j\to0$；加上 $(\lambda-\lambda_j)x_j$ 得 $(\lambda-u)x_j\to0$，故 $\lambda\in\sigma_a(u)$。

---
