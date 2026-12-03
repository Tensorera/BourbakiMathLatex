## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为交换幺 Banach 代数，$\chi \in \mathsf{X}(\mathsf{A})$。对每个 $x \in \mathsf{A}$，令 $\|x\|_{\chi} = |\chi(x)| + \|x - \chi(x)\|$。证明 $x \mapsto \|x\|_{\chi}$ 是一个范数，$\|xy\|_{\chi} \leqslant \|x\|_{\chi}\|y\|_{\chi}$，$\|e\|_{\chi} = 1$，且若 $\|e\| = 1$，则 $\|x\| \leqslant \|x\|_{\chi} \leqslant 3\|x\|$。

## 解答

用 $x=\chi(x)1+x_0$ 作唯一分解，$x_0\in\ker\chi$。这就是直和的 $\ell^1$ 范数，单位范数为 1。展成 $xy=\chi(x)\chi(y)1+\chi(x)y_0+\chi(y)x_0+x_0y_0$，用次乘性给所求。若 $\|1\|=1$，三角不等式给 $\|x\|\le\|x\|_\chi$，而 $|\chi(x)|\le \rho(x)\le\|x\|$ 给 $\|x\|_\chi\le\|x\|+2|\chi(x)|\le3\|x\|$。

---
