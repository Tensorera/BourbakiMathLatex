## 题面

**第 12 题** ¶

在下面的习题中，(W, S) 表示一个 Coxeter 系统。我们假设 S 是有限的；它的基数称为 (W, S) 的秩。我们把 W 与 $\mathbf{GL}(\mathbf{E})$ 的一个子群借助 $\sigma$ 等同起来（cf.~nos. 3 与 4）。

假设型 $x.y = \mathrm{B}_{\mathrm{M}}(x,y)$ 非退化且 W 无限。把 E 与它的对偶 $\mathrm{E}^*$ 借助 $\mathrm{B}_{\mathrm{M}}$ 等同；特别地，用 $(e_s^*)$ 表示 E 的与基 $(e_s)$ 对偶的基，用 C 表示单纯锥 $\overline{\mathbf{C}}$（由诸 $e_s^*$ 生成）的内部。设 G 是 $\mathrm{B}_{\mathrm{M}}$ 的正交群，$\mu$ 是 G 上的一个 Haar 测度；群 G 是幺模的且包含 W。

**a)** 证明：若 $\nu (\mathrm{W}\backslash \mathrm{G}) < \infty$（其中 $\nu$ 是在 $\mathbf{G}$ 下不变的非零正测度），则型 $\mathrm{B_M}$ 的符号差为 $(n - 1,1)$，其中

$$
n = \dim (\mathrm{E}) = \operatorname{Card} (\mathrm{S}),
$$

且 $x.x < 0$ 对所有 $x \in C$ 成立。

（设 $x \in C$ 满足 $x.x \neq 0$，设 $\mathrm{L}_x$ 是与 $x$ 正交的超平面。利用 Exerc. 10 证明 $\mathrm{B}_{\mathrm{M}}$ 在 $\mathrm{L}_x$ 上的限制或者是正的或者是负的；证明第二种情形蕴含 $\mathrm{B}_{\mathrm{M}}$ 的符号差为 $(1, n - 1)$，而这是不可能的。由此推出 $x.x \leqslant 0$ 对所有 $x \in C$ 成立，又因 C 是开的，故 $x.x < 0$。）

**b)** 反之，假设 $B_{M}$ 的符号差为 $(n-1,1)$ 且 x.x<0 对所有 $x\in C$ 成立（此时称 W、(W,S) 或相应的 Coxeter 图是双曲型的）。设 H 是 $x\in E$ 中使 x.x<0 的元素组成的集合，设 $H_{+}$ 是 H 的包含 C 的连通分支。证明 H 是 $H_{+}$ 与 $H_{-}=-H_{+}$ 的不交并，且 $H_{-}$ 包含在由 $(e_{s})_{s\in S}$ 生成的单纯锥中（利用 $H_{-}$ 是 $H_{+}$ 的极锥这一事实）。证明 $H_{+}$ 与 $H_{-}$ 都在 W 下稳定。

**c)** 沿用 b) 的记号与假设。设 f 是 E 上由置 $f(e_{s}) = 1$（对所有 $s \in S$）定义的线性型。若 $x \in H$，置 $\varphi(x) = f(x)^{2}/(x.x)$。若用 PH 表示锥 H 在射影空间 $\mathbf{P}(\mathbf{E})$ 中的像，则函数 $\varphi$ 定义了 PH 上的一个函数 $\tilde{\varphi}$。证明映射

$$
\left. \tilde {\varphi}: \mathrm{PH} \rightarrow ] - \infty , 0 ] \right.
$$

是逆紧的。由此推出，对所有 $x \in H_{+}$，函数 $w \mapsto \varphi(w.x)$ 与 $w \mapsto f(w.x)$ 都在某个值 $w_{1} \in W$ 处达到最大（利用 G 真作用在 PH 上这一事实，cf.~Exerc. 11，以及 W 在 G 中离散）；证明这些性质等价于 $w_{1}(x) \in \overline{\mathbf{C}}$。由此推出 $\overline{C} \cap H_{+}$ 是 W 在 $H_{+}$ 中作用的一个基本域，且这个基本域在 PH 中的像关于 PH 上的不变测度 $\nu$ 有有限测度（使用 Exerc. 11）。最后得到 $\nu(\mathrm{W} \backslash \mathrm{G}) < \infty$。证明 $W \backslash G$ 是紧的当且仅当 $\overline{C}$ 包含在 $H_{+}$ 中，即 $e_{s}^{*}.e_{s}^{*} < 0$ 对所有 $s \in S$ 成立（此时称 W、(W,S) 或相应的 Coxeter 图是紧双曲型的）。

## 解答

---
