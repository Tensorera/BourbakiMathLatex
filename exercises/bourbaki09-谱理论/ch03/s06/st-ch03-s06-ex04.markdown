## 题面

设 E 是可数型的巴拿赫空间。设 $u \in \mathcal{L}(\mathrm{E})$ 。假设序列 $(\| u^k \|)_{k \in \mathbf{N}}$ 有界。

对每个 $\lambda\in\mathrm{Sp}(u)\cap\mathbf{U}$ ，设 $x_{\lambda}\in\mathrm{E}$ 是 $u$ 的属于 $\lambda$ 的范数为 1 的特征向量 。

**a)** 对所有 $\lambda_1$ 、$\lambda_2$ （属于 $\mathrm{Sp}(u) \cap \mathbf{U}$ ）以及每个整数 $k \in \mathbf{N}$ ，我们有

$$
\left| \lambda_ {1} ^ {k} - \lambda_ {2} ^ {k} \right| \leqslant \left(1 + \| u ^ {k} \|\right) \| x _ {\lambda_ {1}} - x _ {\lambda_ {2}} \|.
$$

**b)** 存在实数 c > 0 ，使得 $\|x_{\lambda_{1}} - x_{\lambda_{2}}\| \geqslant c$ 对所有 $\lambda_{1} \neq \lambda_{2}$ （$\operatorname{Sp}(u) \cap \mathbf{U}$ 中的）成立。

**c)** 集合 $\operatorname{Sp}(u) \cap \mathbf{U}$ 是可数的（“贾米森定理”）。

**d)** 若 E 不是可数型的，贾米森定理一般不成立。

## 解答

a) 对单位特征向量 $x_j$，有 $(\lambda_1^k-\lambda_2^k)x_1=u^k(x_1-x_2)-\lambda_2^k(x_1-x_2)$，取范数。

b) 若 $\zeta=\lambda_1/\lambda_2\ne1$，可取正整数 $k$ 使其第 $k$ 幂的辐角绝对值介于 $\pi/3$ 与 $\pi$（取首次超过 $\pi/3$ 的倍角）。所以 $|\lambda_1^k-\lambda_2^k|\ge1$。取 $c=(1+\sup_k\|u^k\|)^{-1}$ 即得。

c) 贾米森结论适用于单位圆上的特征值集合 $\operatorname{Sp}_{\mathrm p}(u)\cap\mathbb T$，不是整个谱。由 b)，相应单位特征向量互距至少 $c$，故在可分度量空间中至多可数（可按可数稠密集上的半径 $c/3$ 的球分配）。整个谱的版本反例为 $\ell^2(\mathbb Z)$ 上的双边移位，经 Fourier 变换为圆周坐标乘法，谱为整圆且无特征值。

d) 对不可数的 $\ell^2(\mathbb T)$ 取 $ue_z=ze_z$，则 $u$ 酉且每个单位圆点都是特征值。

---
