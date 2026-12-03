## 题面

设 G 为一个群，A 为代数 $\mathbf{Z}^{(\mathrm{G})}, j: \mathrm{G} \to \mathrm{A}$ ，j 为典范单射。我们以由 $\pi: A \to Z$ （$\pi(e_g) = 1$ 对所有 $g \in G$ ）定义的增广来赋予 A。设 M 为一个左 A-模。

a) 设 $0 \to M_{(\pi)} \xrightarrow{i} B \xrightarrow{p} A \to 0$ 为 $A$ 被 $(A, A)$ -双模 $M_{(\pi)}$ 的一个扩张（X，第 196 页，习题 27）。我们用 $\Gamma$ 表示 $B$ 中由元素 $b$ （属于 $B$ 且满足 $p(b) \in j(G)$ ）组成的子集。证明 $\Gamma$ 赋予由 $B$ 的乘法诱导的乘法后，是一个群，即 $G$ 被 $G$ -模 $M$ 的一个扩张。

b)
前面的构造定义了一个从 $\mathrm{Ex}_{\mathbf{Z}}(\mathbf{A},\mathbf{M}_{(\pi)})$ 到 $\mathrm{Ex}(\mathbf{G},\mathbf{M})$ 的映射（VIII，§ 13）。证明图表

$$
\begin{array}{c} \operatorname{Ex} _ {\mathbf {Z}} (\mathbf {A}, \mathbf {M} _ {(\pi)}) \to \operatorname{Ex} (\mathbf {G}, \mathbf {M}) \\ \downarrow^ {c} \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \downarrow \\ \mathbf {H} ^ {2} (\mathbf {A}, \mathbf {M} _ {(\pi)}) \xrightarrow {\varphi^ {2}} \mathbf {H} ^ {2} (\mathbf {G}, \mathbf {M}) \end{array}
$$

是交换的。

## 解答

**a)** $i(M)^2=0$。若 $b$ 在商中可逆，则它在 $B$ 中可逆：任选商逆的提升，两个乘积皆与 $1$ 相差一个平方零元，因而可逆，这给出 $b$ 的左、右逆。故 $\Gamma$ 是乘法群并满到 $G$，核为 $1+i(M)$，以 $1+i(m)$ 识别为 $M$ 的加法群。若 $b$ 提升 $e_g$，则 $b i(m)b^{-1}=i(gm)$，右侧的右乘作用取决于 $\pi(e_{g^{-1}})=1$。故该群扩张诱导给定模结构。

**b)** 代数扩张的等价限制为群扩张的等价。取 $s(1)=1$，用 $\sigma(g)=s(e_g)$ 作群扩张截面。若代数乘法差为 $f$，则
$$
\sigma(g)\sigma(h)=s(e_{gh})+i(f(e_g,e_h))
=(1+i(f(e_g,e_h)))\sigma(gh),
$$
因为 $M_{(\pi)}$ 的右作用在 $e_{gh}$ 上为恒等。故群的上循环就是 $(g,h)\mapsto f(e_g,e_h)$。标准 bar 上，习题中同构 $\varphi^2$ 正是把双线性上链这样在群基上求值：代数的左作用是 $G$ 作用，右作用是平凡作用，两个上循环公式逐项相合。因此图交换。

---
