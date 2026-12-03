## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 $n \in \mathbf{N}$ ，$\Delta$ 为 $\mathrm{L}^2(\mathbf{R}^n)$ 上唯一的拉普拉斯算子。用 B 表示 $\mathbf{R}^n$ 中的单位球。

若 $g \in \mathcal{L}_{\mathrm{u}}(\mathbf{R}^{n})$ 使 $\Delta$ 的定义域包含于 $m_{g}$ 的定义域，则

$$
\sup _ {y \in \mathbf {R} ^ {n}} \int_ {\mathrm{B}} | g (x + y) | ^ {2} d x
$$

是有限的。（首先验证 $m_{g}$ 是 $\Delta$ -有界的。）

## 解答

装备 $\operatorname{dom}\Delta$ 的图范数 $\|f\|_2+\|\Delta f\|_2$，该空间为 Banach 空间。乘法算子 $m_g$ 在 $L^2$ 上闭：若 $f_j\to f$ 及 $gf_j\to h$ 均在 $L^2$ 中，取共同几乎处处收敛子列即有 $h=gf$。因此由题给的定义域包含，$m_g:\operatorname{dom}\Delta\to L^2$ 的图为闭。闭图定理给出
$$
\|gf\|_2\le C(\|f\|_2+\|\Delta f\|_2)\quad(f\in\operatorname{dom}\Delta).
$$

取光滑紧支撑函数 $\eta$，使它在单位球 $B$ 上恒为 $1$。记 $\eta_y(x)=\eta(x-y)$。平移保持 $\|\eta_y\|_2$ 与 $\|\Delta\eta_y\|_2$。故对所有 $y$，
$$
\int_B|g(x+y)|^2\,dx=\int_{B+y}|g(z)|^2\,dz
\le \|g\eta_y\|_2^2
\le C^2(\|\eta\|_2+\|\Delta\eta\|_2)^2.
$$
得到统一上界。

---
