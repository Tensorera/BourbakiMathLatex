## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $u \in \mathcal{L}(\mathrm{E})$ 满足 $\| u \| \leqslant 1$ 。对每个 $\lambda \in \mathbf{C}$ ，用 $p_{\lambda}$ 表示 E 到 $u$ 的对应于 $\lambda$ 的特征空间上的正交投影算子。对 E 中所有的 $x$ 与 $y$，我们有

$$
\lim_{N\to +\infty}\frac{1}{N}\sum_{n = 1}^{N}|\langle x \mid u^{n}(y)\rangle |^{2} = \sum_{\substack{\lambda \in \mathbf{C}\\ |\lambda | = 1}}|\langle p_{\lambda}(y) \mid p_{\lambda}(x)\rangle^{2}|\\ = \sum_{\substack{\lambda \in \mathbf{C}\\ |\lambda | = 1}}|\langle y \mid p_{\lambda}(x)\rangle |^{2}
$$

（可以利用 II, p. 300 的习题 64）。

## 解答

在 Hilbert–Schmidt 算子空间上令 $R(X)=uXu^*$，它是收缩。均值遍历定理使其幂的 Cesàro 均值强收敛到不动空间的正交投影。

若 $R(X)=X$，则在 $\|uXu^*\|_2\le\|uX\|_2\le\|X\|_2$ 和对称的右乘不等式中都取等号。由缺陷算子 $1-u^*u$，这给出 $(u^*u)X=X=X(u^*u)$，所以 $u^*Xu=X$。再对 $u^*$ 重复，得到 $(uu^*)X=X=X(uu^*)$；由两不动恒等式右乘 $u$ 或 $u^*$，推出 $X$ 与 $u,u^*$ 交换。因而紧正算子 $|X|$ 也与两者交换，其非零特征空间是有限维约化空间，而且位于 $\overline{\operatorname{ran}(X^*)}$，其上 $u$ 酉。$X$ 于是只作用在 $u$ 的单位圆特征空间的闭直和上，并在相应相同特征值的块内作用；也可对 $X^*$ 应用上述结论来确认值域。反之任一只在同一单位圆特征值块内作用的 Hilbert–Schmidt 算子，由公式即为 $R$ 的不动点。因此其正交投影是 $X\mapsto\sum_{|\lambda|=1}p_\lambda Xp_\lambda$。

取 $X=|y\rangle\langle y|$，与秩一算子 $|x\rangle\langle x|$ 作 Hilbert–Schmidt 内积，得到左端的均值和右端 $\sum_\lambda|\langle p_\lambda x,p_\lambda y\rangle|^2$。正交投影的性质给出题中第二种写法。

---
