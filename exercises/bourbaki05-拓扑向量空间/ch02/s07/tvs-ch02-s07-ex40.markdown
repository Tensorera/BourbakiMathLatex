## 题面

设 $\mathbf{X}$ 是 $\mathbf{E}$ （一个 Hausdorff 局部凸空间）中一个紧凸集，$f$ 是一个有下界的上半连续函数。设 $g$ 是一个下半连续的凹函数，满足 $g \geqslant f$ 。证明（用习题 38 的记号）：$g \geqslant \tilde{f}$ 。（化归到 $\inf_{x \in \mathbf{X}} (g(x) - f(x)) > 0$ 的情形。如果 $(f_{\alpha})$ 是由连续

函数组成的一个递减有向族，使得 $f = \inf(f_{\alpha})$ ，证明此时也有 $\inf_{x \in X} (g(x) - f_{\alpha}(x)) \geqslant 0$ 对 $\alpha \geqslant \alpha_0$ 成立，从而把问题化归到 $f$ 连续的情形。然后利用习题 38, e)。

## 解答

若 $f$ 连续，则由 $g$ 凹且 $g\ge f$，对每个有限重心表示 $x=\sum_j\lambda_j x_j$ 有
$$
g(x)\ge\sum_j\lambda_j g(x_j)\ge\sum_j\lambda_j f(x_j).
$$
由练习 38 e)，取上确界即得 $g\ge f'=\tilde f$。

一般地，取 $\varepsilon>0$，把 $f$ 写成连续上界 $f_\alpha$ 的递减定向下包络，见练习 38 b)。因 $g$ 下半连续，开集 $\{x:f_\alpha(x)<g(x)+\varepsilon\}$ 递增覆盖紧集 $X$，故某一个已覆盖 $X$。此时 $g+\varepsilon$ 是 $f_\alpha$ 的凹上界。用连续情形及包络的单调性，得 $g+\varepsilon\ge\widetilde{f_\alpha}\ge\tilde f$。令 $\varepsilon\downarrow0$ 即得结论。

---
