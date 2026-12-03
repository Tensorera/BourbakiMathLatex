## 题面

设 $\mu$ 为 $[0,1]$ 上的 Lebesgue 测度，H 为 Hilbert 空间 $\mathrm{L}_{\mathbf{C}}^{2}([0,1],\mu)$ ，$\mathrm{A} = \mathcal{L}(\mathrm{H})$ ，$x \in \mathrm{A}$ 为把函数 $f(t)$ 变换为函数 $tf(t)$ 的算子。证明 $\mathrm{Sp}_{\mathrm{A}}(x) = [0,1]$ ，但 $x$ 没有特征值。

## 解答

若 $z\notin[0,1]$，乘以 $(t-z)^{-1}$ 给有界逆。若 $z\in[0,1]$，在 $[0,1]\cap(z-\epsilon,z+\epsilon)$ 上取 $L^2$ 归一化指标函数 $f_\epsilon$，则 $\|(x-z)f_\epsilon\|_2\le\epsilon$，故 $x-z$ 不可逆。若 $(t-z)f(t)=0$ 几乎处处，则 $f$ 只可能在零测度的单点非零，故为零。

---
