## 题面

设 E 是维数 $\geqslant 2$ 的实或复赋范空间，具有下列性质：存在一个实数 $\gamma$（异于 0 与 $\pm 1$），使得关系 $\| x + y \| = \| x - y \|$ 蕴含 $\| x + \gamma y \| = \| x - \gamma y \|$。

**a)** 证明：若 $\|x+y\|=\|x-y\|$，则凸映射 $\phi:\xi\mapsto\|x+\xi y\|$（从 R 到 R）在任何区间上都不是常数。（用反证法论证；设 $[\alpha,\beta]$ 是使 $\phi$ 为常数的最大区间，证明存在 $\delta>\beta$（足够接近 $\beta$）使 $\phi(\delta)=\phi(\beta)$，方法是注意：若 $\|u+v\|=\|u-v\|$，则对每个有理整数 n 有 $\|u+\gamma^{n}v\|=\|u-\gamma^{n}v\|$）。

**b)** 证明：若 $\|x + y\| = \|x - y\|$，则有 $\|x + \xi y\| = \|x - \xi y\|$（对每个实数 $\xi$）。（用 a) 的记号，注意 $\phi$ 在点 $\xi = 0$ 处有一个相对极小，这利用了如下事实：对每个有理整数 n 有 $\phi(\gamma^{n}) = \phi(-\gamma^{n})$；由此推出我们恒有 $\phi(\xi) = \phi(-\xi)$，因为否则，会得到 $\phi(\lambda) = \phi(\mu)$ 对两个数 $\lambda, \mu$（满足 $\lambda + \mu \neq 0$）成立，而此时 $\phi$ 在点 $\frac{1}{2}(\lambda + \mu)$ 处有一个相对极小。

**c)** 由 b) 推出 E 上的范数是准希尔伯特的（首先证明：若 $\|x\| = \|y\|$，则我们有 $\|\alpha x + \beta y\| = \|\beta x + 2y\|$（对每对实数 $\alpha$、$\beta$），且等式 $\|x + y\| = \|x - y\|$ 蕴含 $\|\alpha x + \beta y\| = \|\alpha x - \beta y\|$（对每对实数 $\alpha$、$\beta$）。其次证明：若 $\|x\| = \|y\| = 1$ 且 $\|x + y\| = \|x - y\|$，则利用前面的结果可得关系式 $\left\|\left(\alpha^{2} - \beta^{2}\right)x + 2\alpha\beta y\right\| = \alpha^{2} + \beta^{2}$，并由此得出结论）。

## 解答

---
