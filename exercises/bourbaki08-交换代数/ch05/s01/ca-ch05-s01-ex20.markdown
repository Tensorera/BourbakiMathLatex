## 题面

**第 20 题** ¶ \*

设 $\mathbf{K}_0$ 为特征 $p > 0$ 的完满域，$\mathbf{K}$ 为有理函数域 $\mathrm{K}_0(\mathrm{X}_n)_{n \in \mathbb{N}}$，$\mathbf{B}$ 为形式幂级数环 $\mathrm{K}[[\mathrm{Z}]]$，其中 $\mathbf{Z}$ 是一个未定元；若 $m$ 是 $B$ 的极大理想，则 $B$ 对 $m$ -进拓扑是 Hausdorff 且完备的，并且是一个离散赋值环。设 $L = K((Z))$ 为 $B$ 的分式域，$E_0$ 为 $L$ 的子域，由 $L^p$ 与元素 $Z$ 和 $X_n$（对 $n \in N$）生成。

**(a)** 证明元素 $c = \sum_{n=0}^{\infty} \mathbf{X}_n \mathbf{Z}^n$（属于 $L$）不属于 $E_0$。

**(b)** 设 E 为 L 的包含 $E_{0}$ 而不包含 c 的子域所成之集的一个极大元；记 $A = B \cap E$。证明 A 是一个离散赋值环（从而是 Noether 的），其分式域为 E；若 $m'$ 是 A 的极大理想，则 $m'^{k} = m^{k} \cap A$，且 A 对 m-进拓扑在 B 中稠密；$L = K(c)$ 是 K 的一个次数为 p 的扩张，B 是 A 在 L 中的整闭包，但 B 不是有限生成 A-模（利用第三章 §3 习题 9 (b)）。*

## 解答

**(a)** 记 $K_I=K^p(X_i:i\in I)$，其中 $I$ 有限。由于 $K_0$ 完满，$L^p=K^p((Z^p))$。在有限常数域扩张中，Laurent 级数可用一个有限常数域基逐系数分解，故
$$
K^p((Z^p))(X_i:i\in I)(Z)=K_I((Z)).
$$
于是 $E_0$ 是这些域的定向并。$p$-独立性给出 $X_n\notin K_I$ 当 $n\notin I$（在有理函数域中可用变量的指数模 $p$ 的单项式作为 $p$ 基）。所以 $c$ 的系数不能全部落入任何 $K_I$，即 $c\notin E_0$。

**(b)** 由 Zorn 引理可以取到 $E$。若 $u\in L\setminus E$，则 $u^p\in E$，且由于极大性，$E(u)$ 含 $c$。$[E(u):E]=p$，又 $c\notin E$、$c^p\in E$，故 $E(u)=E(c)$。由此 $L=E(c)$、$[L:E]=p$。题面这里的 $K$ 应为 $E$。实际上 $K$ 在 $K((Z))$ 中相对代数闭：若非零 $v$ 有非零阶，则对常系数多项式，各非零项的阶互不相同，故 $v$ 超越。若 $v$ 阶为零却不是常数，减去常数项即可归到前一种情形。因此 $c$ 超越于 $K$。

$A$ 是 $Z$ 阶赋值在 $E$ 上的赋值环。因 $Z\in E$ 且阶为 $1$，它是离散赋值环，$\mathfrak m'=ZA$，分式域为 $E$，且 $\mathfrak m'^k=\mathfrak m^k\cap A$。$E$ 含 $K$ 与 $Z$，故 $K[Z]\subset A$，截断级数给出 $A$ 在 $B$ 中稠密。对 $b\in B$，$b^p\in L^p\cap B\subset A$，所以 $B$ 整于 $A$；且 $B$ 在 $L$ 中整闭，因此它就是所求整闭包。

最后若 $B$ 是有限 $A$-模，则由常数项得到 $B/ZB=K=A/ZA$，故 $1$ 在此商中生成。Nakayama 引理应用于 $B/A$ 给出 $B=A$，与 $c\in B\setminus A$ 矛盾。因此 $B$ 不是有限 $A$-模。

---
