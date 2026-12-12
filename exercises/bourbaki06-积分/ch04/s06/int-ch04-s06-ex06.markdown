## 题面

对每个可测且非可忽略的数值函数 $f \geqslant 0$，证明 $\mathrm{N}_{r}(f)$ 在它有限的区间的每个内点处都是 r 的无穷可微函数。由此推出，在 $\mathrm{N}_{r}(f)$

有限的区间内部，$\log \mathrm{N}_r(f)$ 是 $1 / r$ 的严格凸函数，只要 $f$ 在由 $x\in \mathrm{X}$（满足 $f(x)\neq 0$）组成的集中不是几乎处处常数。

## 解答

置 $A(r)=\int_{\{f>0\}} f^r\,d\mu$。若 $r$ 居于有限指数区间内部，取 $\varepsilon>0$ 使 $A(r-2\varepsilon),A(r+2\varepsilon)<\infty$，且 $r-2\varepsilon>0$。对每个 $k$，当 $|v-r|\le\varepsilon$ 时，$f^v|\log f|^k$ 由常数倍的 $f^{r-2\varepsilon}+f^{r+2\varepsilon}$ 控制。这可在 $0<f\le1$ 与 $f\ge1$ 上分别由指数压倒任意幂得到。逐次在积分号下求导，得 $A$ 光滑且 $A^{(k)}(r)=\int f^r(\log f)^k\,d\mu$，从而 $N_r=A(r)^{1/r}$ 光滑。

令 $B(r)=\log A(r)$。其二阶导数等于 $\log f$ 在概率测度 $f^r\,d\mu/A(r)$ 下的方差。该测度在 $\{f>0\}$ 上与 $\mu$ 有相同零集，所以题设非恒定时 $B''(r)>0$。令 $s=1/r$，有 $\log N_{1/s}=sB(1/s)$，其二阶导数为 $s^{-3}B''(1/s)>0$，即得严格凸性。

---
