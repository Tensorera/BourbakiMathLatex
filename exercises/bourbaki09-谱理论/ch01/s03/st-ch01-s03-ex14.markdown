## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

在 $\mathbf{C}^2$ 中，设 $\Omega$ 为由下式定义的紧集：

$$
\frac {1}{2} \leqslant | z _ {1} | ^ {2} + | z _ {2} | ^ {2} \leqslant 1,
$$

并设 A 为 $\mathcal{C}(\Omega)$ 的由在 $\mathring{\Omega}$ 中全纯的函数组成的子代数。设 U 为由 $|z_1|^2 + |z_2|^2 < 1$ 定义的开集。根据 Hartogs 定理（参见 J.-P. DEMAILLY, Complex analytic and differential geometry, Ch. I, th. 3.28），对每个 $f \in \mathrm{A}$，存在函数 $\widetilde{f} \in \mathcal{C}(\overline{\mathrm{U}})$

，它是唯一的，在 U 中全纯，且在 $\Omega$ 上与 f 相合。证明 A 到 $\mathcal{C}(\Omega)$ 中的典范单射是一个等距态射 h，其像是 $\mathcal{C}(\Omega)$ 的一个全子代数，但 $\mathsf{X}(h)$ 不是满射的。

## 解答

限制的包含显然等距及保乘法。若 $f\in A$ 在 $\Omega$ 上无零点，则 $1/f$ 在 $\Omega$ 上连续且在其内部全纯，故也属于 $A$，这就是全子代数性质。另一方面 $f\mapsto\tilde f(0)$ 是 $A$ 的特征标，因为 Hartogs 延拓唯一并保持乘法。$\mathcal C(\Omega)$ 的字符都是点评价，而 $z_1,z_2$ 两坐标在此字符上的值均为 0，在 $\Omega$ 中没有这样的点。因此此字符不来自限制。

---
