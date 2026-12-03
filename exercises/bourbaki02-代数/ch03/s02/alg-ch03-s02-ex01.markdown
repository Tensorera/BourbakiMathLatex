## 题面

设 E 是一个 A-代数，具有由两个元素 $e_1, e_2$ 组成的基和一个单位元 $e = \lambda e_1 + \mu e_2$ 。

(a) 证明理想 $a$ （ A 的由 $\lambda$ 和 $\mu$ 生成的理想）就是整个环 A（在相反的情形，注意 $\mathrm{E} / \mathrm{aE} = \mathrm{E} \otimes_{\mathbf{A}} (\mathrm{A} / \mathrm{a}) = \{0\}$ 将与如下事实矛盾： $\mathrm{A} / \mathrm{a} \neq \{0\}$ 且 E 是自由 A-模）。

(b) 若 $\alpha, \beta$ 是 A 的两个元素，使得 $\alpha\lambda + \beta\mu = 1$ ，证明元素 $e$ 和 $u = \beta e_1 - \alpha e_2$ 也构成 E 的一组基，并由此推出 E 是一个二次 A-代数。

## 解答

**(a)** 设 $\mathfrak a=(\lambda,\mu)$。由于 $e\in\mathfrak a E$，而 $\mathfrak a E$ 是 $E$ 的理想，每个 $x=ex$ 都属于 $\mathfrak a E$，故 $E/\mathfrak a E=0$。另一方面，由所给的基，$E/\mathfrak a E\simeq(A/\mathfrak a)^2$。故 $A/\mathfrak a=0$，即 $\mathfrak a=A$。

**(b)** $e,u$ 对旧基的坐标列所组成的矩阵为

$$
\begin{pmatrix}\lambda&\beta\\\mu&-\alpha\end{pmatrix},
$$

其行列式为 $-\alpha\lambda-\beta\mu=-1$，是单位，所以 $e,u$ 是一组基。$e$ 是单位元，且 $u^2$ 可唯一写成 $a e+b u$。因此 $E$ 是具有类型 $(a,b)$ 的二次 $A$-代数。

---
