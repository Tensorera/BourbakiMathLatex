## 题面

对于所有 $n \in \mathbf{N}^*$ ,

$$
n! = \sum_ {\nu = 0} ^ {n - 1} (- 1) ^ {\nu} \binom {n} {\nu} (n - \nu) ^ {n}
$$

（利用第 2 号，命题 2。）

## 解答

在第 2 号命题 2 的极化恒等式中取 $A=\mathbf Z$ 且 $x_1=\cdots=x_n=1$，得
$$
n!=\sum_{J\subseteq\{1,\ldots,n\}}(-1)^{n-|J|}|J|^n.
$$
对固定 $\nu=n-|J|$，这样的 $J$ 有 $\binom n\nu$ 个。因 $n>0$，空集项为零，故将 $\nu$ 从 $0$ 加到 $n-1$ 就得到所给恒等式。

---
