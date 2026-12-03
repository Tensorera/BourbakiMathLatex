## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为复巴拿赫空间，u 为 E 上的一个部分算子。我们称 u 是增生的，如果对每个 $x \in \text{dom}(u)$ 存在连续线性形式 $\ell \in E'$ 使得

**(i)** $\mathcal{R}(\ell(u(x))) \geqslant 0;$

**(ii)** 我们有 $\|\ell\|=\|x\|$ 且 $\ell(x)=\|x\|^{2}$ 。

我们称 E 上的连续半群 $s$ 是压缩的，如果 $\|s(t)\|\leqslant1$ 对所有 $t\in\mathbf{R}_{+}$ 成立。

**a)** 部分算子 $u$ 是 E 上一个连续压缩半群的无穷小生成元，当且仅当 $u$ 是增生的并且存在 $\lambda > 0$ 使部分算子 $\lambda 1_{\mathrm{E}} + u$ 是满射的。（为证明条件必要，设 $s$ 为以 $u$ 为无穷小生成元的压缩半群；对 $x \in \operatorname{dom}(u)$ ，考虑由 $t \mapsto \ell(s(t)x)$ 定义的函数；它在 0 处可微，且其在 0 处的导数为 $-\mathcal{R}(\ell(u(x)))$ 。）

**b)** 假设 u 是闭的，且 $u$ 与 $^{t}u$ 都是增生的。则 u 是 E 上一个连续压缩半群的无穷小生成元。

## 解答

**(a)** 若 $u$ 生成压缩半群，对非零 $x\in\operatorname{dom}u$ 取 Hahn–Banach 支持形式 $\ell$，满足 $\|\ell\|=\|x\|$、$\ell(x)=\|x\|^2$。因 $\operatorname{Re}\ell(s(t)x)\le\|x\|^2$，右导数 $-\operatorname{Re}\ell(ux)\le0$，所以 $u$ 增生。第 5 题给出 $\lambda I+u$ 对每个 $\lambda>0$ 满射。

反过来，增生性直接给出
$$
\|(\lambda I+u)x\|\ge\lambda\|x\|\qquad(\lambda>0).
$$
若某 $\lambda_0 I+u$ 满射，则它的逆有界并定义于整个 $E$；交换其闭图的两坐标可知 $u$ 闭。令 $J$ 为正半轴中使 $\lambda I+u$ 满射的集合。若 $\lambda\in J$，Neumann 级数说明所有 $|\mu-\lambda|<\lambda$ 的正数 $\mu$ 都在 $J$，因为逆的范数至多 $1/\lambda$。这既说明 $J$ 开，也说明任何正的极限点在 $J$，故 $J=(0,\infty)$。此时所有预解幂都有第 6 题 $C=1,M=0$ 的估计。如果 $\operatorname{dom}u$ 稠密，第 6 题给出所求压缩半群。

题面遗漏了这个稠密条件。取 $E=C([0,1],\mathbb C)$，$u(f)=f'$，定义域为满足 $f(0)=0$ 的 $C^1$ 函数。对每个非零 $f$，取 $|f|$ 的最大点 $t_0>0$，用 $\ell(g)=\overline{f(t_0)}g(t_0)$。在内部最大点，$\operatorname{Re}(\overline{f(t_0)}f'(t_0))=0$；若 $t_0=1$，其值非负，因为 $|f|^2$ 的左导数非负。故 $u$ 增生。方程 $(\lambda I+u)f=g$ 的解是 $f(t)=\int_0^t e^{-\lambda(t-r)}g(r)\,dr$，所以满射。定义域包含在闭真子空间 $\{f:f(0)=0\}$，因而不能生成连续半群。

**(b)** 按第 3 题，写出转置已假定 $D=\operatorname{dom}u$ 稠密。因 $u$ 闭且有上述估计，$(\lambda I+u)D$ 闭：收敛的像列使原像 Cauchy，再应用闭性。若值域非稠密，取非零 $\ell\in E'$ 零化它，则 $\ell(ux)=-\lambda\ell(x)$ 对 $x\in D$ 成立。所以 $\ell\in\operatorname{dom}{}^tu$ 且 $u$ 的转置将 $\ell$ 送到 $-\lambda\ell$，与转置的增生估计矛盾。故值域是全空间，(a) 的正确版本适用。

---
