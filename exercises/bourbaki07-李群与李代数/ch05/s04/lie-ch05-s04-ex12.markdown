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

a) 非退化及 \(W\) 无限说明 \(B_M\) 不正定。对任一 \(x\in C\) 且 \(B_M(x,x)\ne0\)，习题 10 由有限测度给出其正射线的紧稳定子，其中含 \(O(B_M|_{x^\perp})\)。非退化不定型的正交群不紧：选一个 \((1,1)\) 平面即可写出双曲旋转 \(\bigl(\begin{smallmatrix}\cosh t&\sinh t\\ \sinh t&\cosh t\end{smallmatrix}\bigr)\)。故 \(x^\perp\) 上限制定号。

\(B_M\) 的正指标至少为 \(2\)：否则每个二阶主 Gram 行列式都非正，但它等于 \(1-B_M(e_s,e_t)^2\ge0\)，所以所有非对角项均为 \(-1\)。此时 Gram 矩阵 \(2I-\boldsymbol1\boldsymbol1^\top\) 在 \(n\ge3\) 有 \(n-1\) 个正特征值，而 \(n=2\) 时退化。\(n=1\) 与 \(W\) 无限矛盾。故 \(x^\perp\) 不能负定。它正定后，由全型不正定知 \(x\) 负且签名为 \((n-1,1)\)。若 \(C\) 内有零向量方向（非零等距向量），因 \(B_M\) 非退化，其附近既有负值也有正值，与 \(C\) 开及前述结果矛盾。因此整个 \(C\) 为负。

b) 用 Lorentz 坐标 \((t,z)\) 把两分支写为 \(t>|z|\) 和 \(t<-|z|\)。Cauchy 不等式表明，取 \(v\in H_-\) 与 \(u\in\overline H_+\setminus\{0\}\)，有 \(B_M(v,u)>0\)。因对偶基向量 \(e_s^*\) 位于 \(\overline C\setminus\{0\}\subset\overline H_+\)，可得 \(v=\sum_s B_M(v,e_s^*)e_s\) 的坐标全正。这正是题给的极锥比较。每个 \(e_s\) 是正向量，故其正交超平面含负向量。反射固定这个向量及其负向量，因此保持两个分支，\(W\) 亦如此。

c) 在 \(H_+\) 上 \(f<0\)，且在 \(\overline H_+\setminus\{0\}\) 上亦严格负。后者因为 b) 给出 \(\overline H_-\) 中每个向量坐标非负，非零者的坐标和为正。用单位球面上的正分支向量代表射影点，趋近零锥边界时 \(f(x)^2\) 保持有正下界，而 \(x.x\to0^-\)，故 \(\tilde\varphi\to-\infty\)。因此 \(\tilde\varphi\) 逆紧。

\(W\) 离散且 \(G\) 真作用于 \(PH\)，故 \(W\)-轨道与紧集交有限。在非空紧超水平集 \(\{\tilde\varphi\ge\varphi(x)\}\) 内取最大值。沿 \(W\)-轨道 \(x.x\) 不变，且 \(f<0\)，故最大化 \(\varphi\) 与最大化 \(f\) 等价。若 \(y=w_1x\) 实现最大，则 \(f(sy)-f(y)=-2B_M(y,e_s)\le0\) 对每个 \(s\) 成立，所以 \(y\in\overline C\)。反之，\(\overline C\) 中同一轨道至多有一点（本节命题 6），故落在 \(\overline C\) 的点就是刚得到的极大者。因此 \(\overline C\cap H_+\) 为基本域。

在 \(PH\) 中其内部为有限测度的射影单纯形（习题 11 c)，此处 \(n\ge3\)），边界的有限个超平面部分为零测。通过 \(PH=G/K\)，其中 \(K\) 为紧稳定子，商测度在 \(W\backslash PH\) 上与 \(W\backslash G\) 的 Haar 商测度的推前成正比，故 \(W\backslash G\) 有限测度。对紧性，同一映射是紧群 \(K\) 作用的商映射，且真。射影闭室与 \(W\backslash PH\) 同胚：局部只有有限条反射超平面（过任一固定紧球的反射因真作用而有限），邻域被这些墙切成有限个局部室，折回闭室在共面处对各块一致。由此闭室的连续双射到商的逆也连续。因此紧性恰为闭射影室远离零锥，等价于所有 \(e_s^*.e_s^*<0\)，亦即 \(\overline C\setminus\{0\}\subset H_+\)。

---
