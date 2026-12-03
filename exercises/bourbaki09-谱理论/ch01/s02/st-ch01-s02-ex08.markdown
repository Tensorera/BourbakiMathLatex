## 题面

设 A 为 $\mathbf{R}$ 上在无穷远处趋于 0 的复值连续函数所成的代数，赋以范数 $\|f\| = \sup_{t\in\mathbf{R}} |f(t)|$。于是 $\widetilde{\mathrm{A}}$ 就恒同于 $\mathbf{R}$ 上在无穷远处趋于有限极限的复值连续函数所成的代数。在 $\widetilde{\mathrm{A}}$ 上，范数 $\|g\| = \sup_{t\in\mathbf{R}} |g(t)|$ 与 I，第 15 页，第 1 节中定义的范数不同。

## 解答

写 $g=\lambda+f$，$f\in C_0(\mathbb R)$，即 $\lambda$ 是无穷远极限。正文的常用单位化范数为 $|\lambda|+\|f\|_\infty$，本题使用的是 $\|\lambda+f\|_\infty$。例如取 $f(t)=-\max(1-|t|,0)$、$\lambda=1$，前者为 2、后者为 1。两范数仍等价：$\|g\|_\infty\le|\lambda|+\|f\|_\infty$，而 $|\lambda|\le\|g\|_\infty$ 且 $\|f\|_\infty\le2\|g\|_\infty$。

---
