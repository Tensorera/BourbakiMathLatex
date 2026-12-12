## 题面

设 $\mathbf{X}$ 是一个局部紧空间，$\alpha$ 是一个有限数值函数 $\geqslant 0$，定义在 $\mathbf{X}$ 上，使得对每个紧子集 $\mathbf{K}$（含于 $\mathbf{X}$）有 $\sum_{x\in \mathbf{K}}\alpha (x) < +\infty$。设 $\mu$ 是 $\mathbf{X}$ 上由质量 $\alpha (x)$ 定义的测度。试证：对这个测度，$\mathcal{F}_{\mathrm{F}}^{p} = \mathcal{L}_{\mathrm{F}}^{p}$ 对每个有限的 $p\geqslant 1$ 与每个 Banach 空间 $\mathbf{F}$ 成立。

## 解答

若 $f\in\mathcal F_F^p$，则 $\mu^*(\|f\|^p)<\infty$。由 §1 习题 4 b)，
\[
N_p(f)^p=\sum_{x\in X}\alpha(x)\|f(x)\|^p.
\]
对有限点集 $E$，令 $f_E=f\mathbf 1_E$。$\|f-f_E\|^p\le\|f\|^p$，故同一等式给
\[
N_p(f-f_E)^p=\sum_{x\notin E}\alpha(x)\|f(x)\|^p.
\]
可取有限 $E$ 使之任意小，因此只须证明每个有限支撑函数可以用 $C_c(X;F)$ 逼近。

对 $v\mathbf 1_{\{x\}}$，取 $x$ 的紧邻域 $K$。给定 $\epsilon>0$，选有限 $S\subset K\setminus\{x\}$，使 $\sum_{y\in K\setminus(S\cup\{x\})}\alpha(y)<\epsilon$，这由 $K$ 的质量和有限得到。取 $0\le\phi\le1$ 的紧支集连续函数，使 $\phi(x)=1$ 且支集包含于 $\operatorname{int}K\setminus S$。此时差 $v\mathbf 1_{\{x\}}-v\phi$ 的 $p$ 阶上积分有限（有界且支集在紧集内），适用 §1 习题 4 b) 得
\[
N_p(v\mathbf 1_{\{x\}}-v\phi)^p\le\|v\|^p\epsilon .
\]
这给出单点支撑函数的逼近，有限次相加得到所有 $f_E$ 的逼近，再逼近原 $f$。故 $\mathcal F_F^p\subset\mathcal L_F^p$，反向由定义。

---
