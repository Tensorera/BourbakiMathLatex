## 题面

用习题 6 的记号，试证

$$
\mu_ {1} \mathrm{G} _ {1} + \mu_ {2} \mathrm{G} _ {2} + \dots + \mu_ {n} \mathrm{G} _ {n} \leqslant \lambda_ {1} a _ {1} + \lambda_ {2} a _ {2} + \dots + \lambda_ {n} a _ {n}
$$

只要 $\lambda_{k}\geqslant 0$ 对每个 $k$ 成立，并且

$$
\mu_ {k} = k \left(\left(\lambda_ {k} \beta_ {k}\right) ^ {1 / k} - \beta_ {k + 1} ^ {1 / k}\right) \quad \text { for } 1 \leqslant k \leqslant n
$$

其中 $\beta_{k}\geqslant 0$ 对一切 $k$ 成立，$\beta_{1}\leqslant 1$ 且 $\beta_{n + 1} = 0$ （习题 8 的方法）。

特别地，适当选取 $\lambda_{k}$ 与 $\beta_{k}$ ，便有

$$
\mathrm{G} _ {1} + \mathrm{G} _ {2} + \dots + \mathrm{G} _ {n} + n \mathrm{G} _ {n} \leqslant 2 a _ {1} + \left(\frac {3}{2}\right) ^ {2} a _ {2} + \dots + \left(\frac {n + 1}{n}\right) ^ {n} a _ {n}
$$

而特别地有（卡莱曼不等式）

$$
\begin{array}{c} \mathrm{G} _ {1} + \mathrm{G} _ {2} + \dots + \mathrm{G} _ {n} <   e (a _ {1} + a _ {2} + \dots + a _ {n}); \\ e \mathrm{A} _ {n} \geqslant \Gamma_ {n} e ^ {\mathrm{G} _ {n} / \Gamma_ {n}} \end{array}
$$

其中 $\Gamma_{n}=(\mathrm{G}_{1}+\mathrm{G}_{2}+\cdots+\mathrm{G}_{n})/n$ （卡莱曼不等式的加强）；

$$
\frac {\mathrm{A} _ {n}}{\mathrm{G} _ {n}} \geqslant \frac {1}{2} \left(\frac {\Gamma_ {n}}{\mathrm{G} _ {n}} + \frac {\mathrm{G} _ {n}}{\Gamma_ {n}}\right)
$$

若序列 $(a_{k})$ 递增；

$$
n \mathrm{G} _ {n} - m \mathrm{G} _ {m} \leqslant a _ {m + 1} + a _ {m + 2} + \dots + a _ {n}.
$$

## 解答

加权算术几何平均给出，对 $k\ge2$，
$$
\lambda_k a_k +(k-1)\beta_k^{1/(k-1)}G_{k-1}
\ge k(\lambda_k\beta_k)^{1/k}G_k.
$$
$k=1$ 时则 $\lambda_1a_1\ge\lambda_1\beta_1G_1$。求和后移项，正得到所给系数 $\mu_k$，末项用 $\beta_{n+1}=0$。

取 $\beta_1=\cdots=\beta_n=1$，$\lambda_k=(1+1/k)^k$，则 $\mu_k=1$（$k<n$），$\mu_n=1+n$。这给出第一条特例。因 $\log(1+1/k)<1/k$，有 $\lambda_k<e$，于是得到严格的卡莱曼不等式。

一般地，任取 $s\in\mathbb R$，保持 $\beta_k=1$，改取 $\lambda_k=\max(0,1+s/k)^k$。则有 $\lambda_k\le e^s$、$\mu_k\ge s$（$k<n$）及 $\mu_n\ge s+n$。因而
$$
e^s A_n\ge s\Gamma_n+G_n.
$$
取 $s=1-G_n/\Gamma_n$ 即得 $eA_n\ge\Gamma_n e^{G_n/\Gamma_n}$。当 $a_k$ 递增时，$a_{k+1}\ge G_k$，故 $G_k$ 也递增，$z=G_n/\Gamma_n\ge1$。由指数级数，
$$
e^{z-1}\ge 1+(z-1)+(z-1)^2/2=(1+z^2)/2.
$$
代入加强式并除以 $G_n$，得到题中的二次下界。

最后，由上题的单步不等式 $kG_k-(k-1)G_{k-1}\le a_k$，从 $k=m+1$ 加到 $n$ 即得末式。

---
