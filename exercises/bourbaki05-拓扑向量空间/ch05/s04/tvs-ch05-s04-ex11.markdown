## 题面

设 $\mathrm{E}$ 与 $\mathrm{F}$ 是两个希尔伯特空间。证明：对每个元素 $u$（$\mathrm{E} \hat{\otimes}_2 \mathrm{F}$ 中的），存在一个标准正交序列 $(e_n)$（$\mathrm{E}$ 中的）、一个标准正交序列 $(f_n)$（$\mathrm{F}$ 中的）以及一个序列 $(\lambda_n)$（其诸数 $\geqslant 0$），使得 $\sum_{n} \lambda_n^2 < +\infty$ 且 $u = \sum_{n} \lambda_n e_n \otimes f_n$；于是 $\| u \|_2^2 = \sum_{n} \lambda_n^2$

(cf. V, p. 55, th. 2 及 p. 53, th. 1)。

## 解答

按实情形 $E$、复情形共轭空间 $\overline E$，把 Hilbert 张量积等距识别为到 $F$ 的 Hilbert–Schmidt 算子空间，简单张量对应秩一算子。设对应算子为 $T$。$T$ 紧，正紧算子 $T^*T$ 的非零谱由有限重数的正特征值组成，至多可数。取其正特征空间的一组标准正交向量 $\bar e_n$，记特征值为 $\lambda_n^2>0$。定义 $f_n=T\bar e_n/\lambda_n$，由特征方程知它们标准正交。$T$ 在剩余核上为零，故为这些秩一算子的和。Hilbert–Schmidt 范数平方就是 $\sum_n\lambda_n^2$，故级数在张量范数收敛，并给所列范数公式。有限秩时把和理解为有限和；若空间本身有限维，无须添加无限个零系数所对的单位向量。

---
