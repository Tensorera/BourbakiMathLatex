## 题面

在习题 2 的假设下，设 $a$ 是 E 中的迷向向量 $\neq 0$ （相应地，非奇异的迷向向量（注意这样的向量只在 A 的特征为 2 时才存在））。设 $\lambda \in \mathbf{A}$ 满足 $\lambda + \varepsilon \bar{\lambda} = 0$ （相应地，$\lambda = (\mathrm{Q}(a))^{-1}$ ）；证明平延 $x \to x + \Phi(x, a) \lambda a$ （第 II 章，§ 6，习题 7）是 E 的度量自同构；反之亦然。

## 解答

令 $T(x)=x+\Phi(x,a)\lambda a$。因 $\Phi(a,a)=0$，加上的秩至多一的算子平方为零，故 $T$ 可逆。

在 $\varepsilon$-Hermite 情形直接展开得
$$
\Phi(Tx,Ty)-\Phi(x,y)
=\Phi(x,a)\,(\lambda\varepsilon+\bar\lambda)\,\overline{\Phi(y,a)} .
$$
由于 $a\ne0$ 且型非退化，可令两端配对因子非零。因此保持型的正确充要条件是 $\lambda\varepsilon+\bar\lambda=0$，即 $\lambda+\bar\varepsilon\bar\lambda=0$。当 $\bar\varepsilon=\varepsilon$ 时它等同于题式；一般则不等同。例取 $A=\mathbb C$、标准共轭、$\varepsilon=i$、Gram 矩阵 $\begin{pmatrix}0&1\\i&0\end{pmatrix}$、$a=e_1$、$\lambda=1-i$。这是满足 (T) 的非退化 $i$-Hermite 型，题给 $\lambda+i\bar\lambda=0$，但上式的中项非零。

二次情形中，$a$ 迷向但不奇异意味着 $Q(a)\ne0$ 且 $2=0$。直接算得
$$
Q(Tx)-Q(x)=\Phi(x,a)^2\bigl(\lambda^2Q(a)+\lambda\bigr).
$$
故 $\lambda=Q(a)^{-1}$ 给出等距。若 $a$ 不在极化根中，反向亦由式子给出：除恒等对应的 $\lambda=0$ 外只有这一取值。若 $a$ 在极化根中，参考 §3 对非退化二次型的定义，这仍可能发生，此时 $T$ 恒等，不可能从等距性反推出 $\lambda$。

---
