## 题面

设 $\mathbf{K}$ 是特征为 $p$ 的域， $n$ 为一个不是 $p$ 的倍数的整数， $\mathbf{R}_n(\mathbf{K})$ 为 $n$ 次单位根域，以及 $\mathbf{E}$ 为 $\mathbf{R}_n(\mathbf{K})$ 的一个循环扩张，其次数为 $n$ （在 $\mathbf{K}$ 上）；$\mathbf{E}$ 因此是多项式 $X^{n}-\alpha\in\mathbb{R}_{n}(\mathbf{K})[\mathbf{X}]$ 的根域（V，第 89 页，定理 4）。要使 E 成为 K 的伽罗瓦扩张，必要且充分的条件是：对每个自同构 $\tau\in\operatorname{Gal}\left(\mathbb{R}_{n}(\mathbf{K})/\mathbf{K}\right)$ ，存在一个整数 r\textgreater0 和一个元素 $\gamma\in\mathbb{R}_{n}(\mathbf{K})$ 使得 $\tau(\alpha)=\gamma^{n}\alpha^{r}$ .

## 解答

记 $L=R_n(K)$，并在题给分裂域中取 $\theta$ 使 $\theta^n=\alpha$ 且 $E=L(\theta)$。以下按通常的库默尔情形取 $n>0$ 且 $\alpha\ne0$。若 $\alpha=0$，分裂域只是 $L$，结论直接成立。$L/K$ 正规可分，$E/L$ 也正规可分，因为 $L$ 包含全部 $n$ 次单位根。故 $E/K$ 为伽罗瓦扩张，当且仅当对每个 $\tau\in\operatorname{Gal}(L/K)$，$X^n-\tau(\alpha)$ 在 $E$ 中有一根。事实上，任一延拓 $\tau$ 的 $K$-嵌入必须把 $\theta$ 送到这种根；若其中一根在 $E$，则该多项式的全部根都在 $E$，所以每个这种嵌入的像都在 $E$。

设 $m=[E:L]$，取 $\operatorname{Gal}(E/L)$ 的生成元 $\rho$。由 $\rho(\theta)/\theta\in\mu_n(L)$ 且 $\theta$ 生成 $E/L$，该比值的阶为 $m$。因而在基 $1,\theta,\ldots,\theta^{m-1}$ 上，$\rho$ 的特征值两两不同。若 $z^n=\tau(\alpha)$ 且 $z\in E$，则 $\rho(z)/z\in\mu_n(L)$，故 $z$ 是特征向量，必可写为 $\gamma\theta^r$，其中 $\gamma\in L$。可让 $r>0$，若原本 $r=0$，改用 $r=n$ 并将 $\gamma$ 除以 $\alpha$。取 $n$ 次幂即得 $\tau(\alpha)=\gamma^n\alpha^r$。反过来，该等式使 $\gamma\theta^r$ 成为所需根。由此证明充要条件。

---
