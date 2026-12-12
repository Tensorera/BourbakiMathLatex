## 题面

**第 16 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是可解复李代数，h 是 g 的嘉当子代数，$\mathfrak{g} = \bigoplus \mathfrak{g}^{\lambda}(\mathfrak{h})$ 是 g 的相应准素子空间分解，其中 $\mathfrak{g}^{0}(\mathfrak{h}) = \mathfrak{h}$ 。

**a)** 证明线性形式在 $\mathfrak{h}$ 上的限制——这些线性形式即第三章 §9 习题 17 c) 中称为 $\mathfrak{g}$ 的根者——是 $\mathfrak{h}$ 在 $\mathfrak{g}$ 中的权，即诸 $\lambda$ ，使得 $\mathfrak{g}^{\lambda}(\mathfrak{h}) \neq 0$ ；推出这样的 $\lambda$ 在 $\mathfrak{h} \cap \mathcal{D}\mathfrak{g}$ 上为零。

**b)** 设 $(x,y)\mapsto [x,y]'$ 是从 $\mathfrak{g}\times \mathfrak{g}$ 到 $\mathfrak{g}$ 的交错双线性映射，具有下列性质：

**(i)** 若 $x \in \mathfrak{g}^{\lambda}(\mathfrak{h}), y \in \mathfrak{g}^{\mu}(\mathfrak{h})$ ，其中 $\lambda \neq 0, \mu \neq 0$ ，则 $[x, y]' = [x, y]$ ；

**(ii)** 若 $x \in \mathfrak{g}^{0}(\mathfrak{h}), y \in \mathfrak{g}^{\mu}(\mathfrak{h})$ ，则 $[x, y]' = [x, y] - \mu(x)y$ 。

证明这在 $\mathfrak{g}$ 上给出一个新的李代数结构（利用 $a$ ）。把它记作 $\mathfrak{g}'$ 。

**c)** 证明：若 $x \in \mathfrak{g}^{\lambda}(\mathfrak{h})$ ，则映射 $ad'x : y \mapsto [x, y]'$ 幂零。推出 $g'$ 幂零（把第一章 §4 习题 11 应用于 $ad'x$ 的集合 E，其中 x 属于诸 $\mathfrak{g}^{\lambda}(\mathfrak{h})$ 之并）。

## 解答

**(a)** 由 Lie 定理，可解复李代数的伴随模有一维组成因子；题指的根是这些因子的线性形式 $\alpha$。限制到 $\mathfrak h$，原组成列仍是由一维模组成的组成列。另一方面，广义权分解的每项由 §1 第 11 题有共同三角基，所有对角系数都是该权 $\lambda$。所以各 $\alpha|_{\mathfrak h}$ 恰是这些权，带重数也相同。每个一维表示消去 $\mathcal D\mathfrak g$，故每个权都消去 $\mathfrak h\cap\mathcal D\mathfrak g$。

**(b)** 对 $x=\sum_\lambda x_\lambda$，定义 $S(x)$ 在 $\mathfrak g^\mu$ 上为标量 $\mu(x_0)$。由原括号的加权规则，$S(x)$ 是原代数的导子，且这些导子两两交换。$\mathcal D\mathfrak g$ 在 $\mathfrak h$ 的作用下稳定，故按权空间分解，若 $x\in\mathcal D\mathfrak g$，则 $x_0\in\mathfrak h\cap\mathcal D\mathfrak g$，从（a）得 $S(x)=0$。另外 $S(x)y$ 没有零权分量，故 $S(S(x)y)=0$。在 $\operatorname{Der}\mathfrak g\ltimes\mathfrak g$ 中取线性图 $x\mapsto(-S(x),x)$，两个图元素的括号第一分量为零，第二分量为
$$
[x,y]'=[x,y]-S(x)y+S(y)x,
$$
而 $S([x,y]')=0$，故图在括号下封闭。传回即成李括号，且在齐次分量上恰为题给规则。

**(c)** 当 $x\in\mathfrak h$，$\operatorname{ad}'x$ 在 $\mathfrak g^\mu$ 上等于 $\operatorname{ad}x-\mu(x)I$，故幂零。若 $x\in\mathfrak g^\lambda,\ \lambda\ne0$，新括号仍保持权相加，因此 $(\operatorname{ad}'x)^r\mathfrak g^\mu\subseteq\mathfrak g^{\mu+r\lambda}$；特征零且权集有限，故这些迭代最终为零。所有齐次元素的伴随像因加权规则关于取交换子封闭。应用第一章 §4 第 11 题，得到它们生成的结合子环幂零，从而它们线性张成的所有算子均幂零。Engel 定理给出 $\mathfrak g'$ 幂零。

---
