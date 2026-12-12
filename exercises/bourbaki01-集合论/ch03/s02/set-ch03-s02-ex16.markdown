## 题面

一个序数 $\rho > 0$ 称为不可分解的，如果不存在一对序数 $\xi, \eta$ 使得 $\xi < \rho, \eta < \rho$ ，以及 $\xi + \eta = \rho$ .

(a) 一个序数 $\rho$ 是不可分解的，当且仅当 $\xi + \rho = \rho$ 对于每一个序数 $\xi$ 使得 $\xi < \rho$ .

(b) 如果 $\rho > 1$ 是一个不可分解的序数，并且如果 $\alpha$ 是任意序数 $>0$ ，那么 $\alpha\rho$ 是不可分解的，反之亦然（使用习题15（f））。

(c) 如果 $\rho$ 是不可分解的，并且如果 $0 < \alpha < \rho$ ，那么 $\rho = \alpha\xi$ ，其中 $\xi$ 是一个不可分解的序数（使用习题15（f））。

(d) 让 $\alpha$ 为一个序数 $>0$ 。证明在不可分解序数中存在一个最大的不可分解序数 $\leqslant \alpha$ （考虑分解 $\alpha = \rho + \xi$ ，其中 $\rho$ 是不可分解的）。

(e) 如果 $\mathbf{E}$ 是任意一组不可分解序数，从（d）推出 $\mathbf{E}$ 的上确界（习题14（d））是一个不可分解的序数。

## 解答

**(a)** 若 $\rho$ 不可分解，且 $\xi<\rho$，则 $\rho\le\xi+\rho$。若严格小于，由习题 15(e) 可写 $\rho=\xi+\eta$，而固定左项后的严格单调性给出 $\eta<\rho$，矛盾。于是 $\xi+\rho=\rho$。反向，若该式对所有 $\xi<\rho$ 成立，再取 $\eta<\rho$，便有 $\xi+\eta<\xi+\rho=\rho$，故不可分解。

**(b)** 若 $\rho>1$ 不可分解，$\alpha>0$，任取 $\zeta<\alpha\rho$。由习题 15(f) 写 $\zeta=\alpha\eta+\xi$，$\eta<\rho,\xi<\alpha$。由于 $1+\rho=\rho$，
$$
\alpha\rho\le\xi+\alpha\rho\le\alpha+\alpha\rho=\alpha(1+\rho)=\alpha\rho.
$$
于是 $\zeta+\alpha\rho=\alpha(\eta+\rho)=\alpha\rho$，由 (a) 得 $\alpha\rho$ 不可分解。反向，若 $\rho=\eta+\zeta$ 且两项严格小于 $\rho$，分配律给出 $\alpha\rho=\alpha\eta+\alpha\zeta$，两项由 $\alpha>0$ 的严格性也严格较小。所以 $\alpha\rho$ 不可分解强制 $\rho$ 不可分解。

**(c)** 对 $\alpha>0$，映射 $\eta\mapsto\alpha\eta$ 严格递增，在非零极限处等于此前取值的上确界，这是把此前各块取并得到的。另有 $\alpha\eta\ge\eta$，可在各非空块选一点。于是满足 $\alpha\eta\le\rho$ 的 $\eta$ 组成有界非空集合，其上确界仍满足不等式，令最大者为 $\eta_0$。因 $\alpha<\rho$，有 $\eta_0\ge1$。现在 $\alpha\eta_0\le\rho<\alpha(\eta_0+1)$，用习题 15(f) 得 $\rho=\alpha\eta_0+\xi$，其中 $\xi<\alpha$。若 $\xi>0$，这就把 $\rho$ 分解为两个严格较小的序数，矛盾。故 $\rho=\alpha\eta_0$，并且若 $\eta_0$ 可分解，由乘法分配律会使 $\rho$ 可分解，故 $\eta_0$ 不可分解。

**(d) 与 (e)** 对任一非空不可分解序数集 $H$，令 $s=\sup H$。$s>0$。若 $\xi,\eta<s$，可选 $r\in H$ 大于 $\xi,\eta$，故 $\xi+\eta<r\le s$。因此 $s$ 不可分解，这直接证明 (e) 的非空情形。特别地，对所有不大于 $\alpha>0$ 的不可分解序数取 $H$，它是含 $1$ 的集合，其上确界仍不大于 $\alpha$ 且不可分解，于是是其中最大元，得 (d)。若 (e) 允许 $H=\varnothing$，其上确界为 $0$，按定义并非不可分解，故须排除空集。

---
