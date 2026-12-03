## 题面

记号与假设同上一习题。设 $(\mu_n)$ 是 $\mathcal{M}_+^b$ 中对距离 D 的一个 Cauchy 序列；证明序列 $(\mu_n)$ 是收敛的（这给出了空间 $\mathcal{M}_+^b$ 对紧拓扑是波兰空间这一事实的一个新证明）。可以按如下方式进行：

**a)** 设 $\varepsilon > 0$ 与 $a > 0$ 是两个实数；存在一个有限子集 $F$（$T$ 的），使得 $\sup_{n} \mu_n^\bullet(T - F^a) \leqslant \varepsilon$（选取一个整数 $N \geqslant 1$ 与一个紧子集 $K$（$T$ 的），使得 $\sup_{n \geqslant N} D(\mu_n, \mu_N) \leqslant \varepsilon/2$ 且 $\mu_N^\bullet(T - K) \leqslant \varepsilon/2$；由此推出 $\sup_{n \geqslant N} |\mu_n^\bullet(T) - \mu^\bullet(T)| \leqslant \varepsilon$ 与 $\sup_{n \geqslant N} \mu_n^\bullet(T - K^{a/2}) \leqslant \varepsilon$；最后选取一个有限子集 $F$（$T$ 的），使得 $K^{a/2} \subset F^a$ 且 $\sup_{n \geqslant N} \mu_n^\bullet(T - F^a) \leqslant \varepsilon$）。

**b)** 设 $\varepsilon > 0$；存在一个紧子集 $K$（$T$ 的），使得 $\sup_{n} \mu_n^\bullet(T - K) \leqslant \varepsilon$（对每个整数 $p \geqslant 1$，选取一个有限子集 $F_p$（$T$ 的），使得 $\mu_n^\bullet(T - (F_p)^{2^{-p}}) \leqslant \varepsilon / 2^p$，并置 $K = \bigcap_{p\geqslant 1}(\overline{(F_p)^{2^{-p}}})$。

**c)** 由 $b$ ) 推出，Cauchy 序列 $(\mu_n)$ 有一个收敛的子序列（对距离 D）。

## 解答

---
