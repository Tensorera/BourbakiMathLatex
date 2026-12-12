## 题面

设 $X, Y$ 是两个局部紧空间。

**a)** 试证：映射 $(\mu, \nu) \mapsto \mu \otimes \nu$ （从 $\mathcal{M}(\mathrm{X};\mathbf{C}) \times \mathcal{M}(\mathrm{Y};\mathbf{C})$ 到 $\mathcal{M}(\mathrm{X} \times \mathrm{Y};\mathbf{C})$ 中）当 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 、$\mathcal{M}(\mathrm{Y};\mathbf{C})$ 及 $\mathcal{M}(\mathrm{X} \times \mathrm{Y};\mathbf{C})$ 均赋以拟强拓扑（§1，习题 8）时是连续的。

**b)** 试证：映射 $(\mu, \nu) \mapsto \mu \otimes \nu$ （从 $\mathcal{M}_{+}(X) \times \mathcal{M}_{+}(Y)$ 到 $\mathcal{M}_{+}(X \times Y)$ 中）当 $\mathcal{M}_{+}(X)$ 、$\mathcal{M}_{+}(Y)$ 及 $\mathcal{M}_{+}(X \times Y)$ 均赋以淡拓扑时是连续的。

## 解答

**(a)** 给非负测试函数 $f$，取紧支集投影分别含于 $K,L$，并选 $C_c$ 非负截断 $\chi,\psi$ 分别 $\ge1$ 于 $K,L$。由 $|\mu\otimes\nu|=|\mu|\otimes|\nu|$，
$$
|\mu\otimes\nu|(f)\le\|f\|_\infty\,|\mu|(\chi)\,|\nu|(\psi).
$$
右侧为两空间的拟强半范数之积，给在零点的连续性及分别连续性；展开差得联合连续。

**(b)** 对单项 $g(x)h(y)$，积分是两个淡连续求值之积；有限和亦然。任一 $f\in C_c(X\times Y)$ 可在共同的紧矩形支集上一致逼近于这种有限和（先用紧集上 Stone–Weierstrass，再以两端截断保证共同支集）。在给定正测度对的淡邻域内，两测度在步骤中固定的截断测试函数上有共界，因正性而共界地控制积分误差。于是 $\mu\otimes\nu$ 在每个 $f$ 上的作用淡连续。

---
