## 题面

设 $\mathrm{K}$ 是一个交换域，$\mathrm{L}$ 是一个有限集。用 B 表示 VIII, 第 169 页习题 17 中构造的代数，把中心元素 $1 - \sum_{\lambda} c_{\lambda} + \sum_{\lambda \neq \mu} r_{\lambda \mu}$（$\mathrm{B}$ 的）记作 $\varepsilon$，并用 A 表示代数 $\mathrm{B} / \mathrm{B}\varepsilon$。K-代数 A 是有限维的，它的根 $\mathfrak{r}$ 的平方为零，且 $\mathrm{A} / \mathfrak{r}$ 同构于 $\mathrm{K}^{\mathrm{L}}$。证明 A 不同构于两个非零代数的乘积。

## 解答

按第 9 节第 17 题的乘法表，$\varepsilon$ 左右乘每个 $c_\lambda,r_{\lambda\mu}$ 都为零。例如
$$
c_\lambda\varepsilon
=c_\lambda-c_\lambda-\sum_{\mu\ne\lambda}r_{\lambda\mu}
  +\sum_{\mu\ne\lambda}r_{\lambda\mu}=0.
$$
另外 $\varepsilon^2=\varepsilon$，所以 $B\varepsilon=K\varepsilon$。尤其基元 $r_{\lambda\mu}$ 在 $A$ 中仍非零，所张成的根的平方为零。

若 $z$ 是 $A$ 的中心幂等元，其在 $A/\mathfrak r\simeq K^L$ 的各坐标 $a_\lambda$ 都是 $0$ 或 $1$。利用乘法表和 $\mathfrak r^2=0$，对任意 $\lambda,\mu$ 有
$$
z r_{\lambda\mu}=a_\lambda r_{\lambda\mu},\qquad
r_{\lambda\mu}z=a_\mu r_{\lambda\mu}.
$$
由于这些元非零，中心性迫使 $a_\lambda=a_\mu$。因此 $z$ 或 $1-z$ 在根中。幂零理想中没有非零幂等元，所以 $z=0$ 或 $1$。而一个由两个非零环构成的直积有非平凡中心幂等元，故所给分解不可能。若 $L$ 为空，$A=0$，同样不可能分解为两个非零因子。

---
