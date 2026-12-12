## 题面

记号是 §4 的 Exer. 21 与 §3 的 Exer. 11 的。

**a)** 设 $(\mu_n)$ 是 $G$ 上的有界测度序列。假设对每个函数 $f \in L^1(G, \beta)$ ，序列 $(\mu_n * f)$ 在 $\mathcal{M}_I$ 中收敛于 0。证明范数序列 $(\|\mu_n\|)$ 是有界的（对映射族 $f \mapsto \mu_n * f$ （$L^1(G, \beta)$ 到自身的）利用 Banach-Steinhaus 定理，并利用 Exer. 15）。由此推出序列 $(\mu_n)$ 在 $\mathcal{M}_I$ 中趋于 0（利用 Exer. 20）。

**b)** 设 $(\mu_n)$ 是 $G$ 上的有界测度序列，使得序列 $(\mu_n * f)$ 对每个函数 $f \in L^1(G, \beta)$ 淡收敛于 0；证明序列 $(\mu_n)$ 淡收敛于 0（对每个紧子集 $K$ （$G$ 的），按 $a$ ) 的方式论证序列 $(|\mu_n|(K))$ 有界）。给出一个例子（取 $G = Z$ ），其中序列 $(\|\mu_n\|)$ 不是有界的。

**c)** 设 $(\mu_n)$ 是 $G$ 上的有界测度序列，使得对每个函数 $f \in L^1(G, \beta)$ ，序列 $(\mu_n * f)$ 在 $\mathcal{M}_{II}$ 中收敛于 0；证明序列 $(\mu_n)$ 在 $\mathcal{M}_{II}$ 中收敛于 0（利用 $a$ )）。

## 解答

**a)** 对固定 $f\in L^1$，$(\mu_n*f)$ 在 $C_0(G)$ 的每个测试上有界，故其 $L^1$ 范数有界。依 Banach–Steinhaus，算子 $f\mapsto\mu_n*f$ 的范数一致有界，再由第 15 题，这些范数恰为 $\|\mu_n\|$。给 $h\in C_0(G)$，取非负紧支承近似单位 $u$，定义 $h_u(s)=\int h(sx)u(x)\,d\beta(x)$。因 $h$ 左一致连续，$\|h_u-h\|_\infty$ 随 $u$ 的支集缩小而趋零。对每个固定的 $u$，$\mu_n(h_u)=(\mu_n*u)(h)\to0$，而一致误差由 $\sup_n\|\mu_n\|\|h_u-h\|_\infty$ 控制，故 $\mu_n(h)\to0$。

**b)** 对固定 $h\in C_c(G)$，在 $L^1$ 上的泛函 $f\mapsto(\mu_n*f)(h)$ 点态有界。Banach–Steinhaus 给出 $x\mapsto\int h(sx)\,d\mu_n(s)$ 在 $L^\infty$ 中的一致上界。它是连续函数，故本性上界等于处处上界。固定紧邻域型集合 $L$，再将这个过程看成算子从 Banach 空间 $C_L(G)$（支集包含于 $L$）到 $C_b(G)$，并应用 Banach–Steinhaus，得对所有 $\|h\|_\infty\le1$、支集在 $L$ 中的一致上界。在 $x=e$ 评价，得到 $|\mu_n|(K)$ 的一致上界，只要 $K$ 是 $L$ 内部的紧子集。由于 $L$ 可取任意紧集的紧邻域，故每个紧集上都有此上界。

对 $h\in C_c(G)$，仍取 **a)** 的 $h_u$，但要求 $u$ 的支集始终含于某个固定紧单位邻域。于是 $h,h_u$ 都有共同紧支集，可用上述局部变差界控制 $\mu_n(h-h_u)$。由所给淡收敛 $\mu_n(h_u)\to0$，得到 $\mu_n(h)\to0$。反例取 $G=\mathbb Z$、$\mu_n=\sum_{j=n}^{2n}\varepsilon_j$。对 $f\in\ell^1$，在每个固定整数 $k$ 上，$|(\mu_n*f)(k)|\le\sum_{j=n}^{2n}|f(k-j)|\to0$，因而淡趋零，但 $\|\mu_n\|=n+1$。

**c)** $\mathcal T_{\mathrm{II}}$ 比 $\mathcal T_{\mathrm I}$ 细，故由 **a)** 仍得 $\sup_n\|\mu_n\|<\infty$。对有界左一致连续的 $h$，同一定义下 $\|h_u-h\|_\infty\to0$。此时假设给出 $\mu_n(h_u)=(\mu_n*u)(h)\to0$，故用同一一致误差界得 $\mu_n(h)\to0$。

---
