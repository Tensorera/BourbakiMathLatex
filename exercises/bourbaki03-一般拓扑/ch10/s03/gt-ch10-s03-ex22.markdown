## 题面

设 X 是紧空间，T 是 X 的所有同胚所成的群的一个子群，赋有局部紧拓扑 $\mathcal{C}$ ，关于它习题 21 的条件 (A) 满足。设 G 是 T 的一个可数子群，$f$ 是 X 上的一个连续实值函数。考察连续映射 $x \to \varphi(x)$ (从 X 到 $\mathbf{I}^{\mathrm{G}}$ 中)，其中 $\mathbf{I} = f(\mathbf{X}) \subset \mathbf{R}$ 且 $\varphi(x) = (f(u(x)))_{u \in \mathbf{G}}$ 。设 Y 是 X 在 $\varphi$ 下的像；Y 是 $\mathbf{I}^{\mathrm{G}}$ 的一个紧可度量化子空间。

a) 证明所有这样的 $v \in T$ (满足 $\varphi \circ v = \varphi$ )所成之集是 T 的一个子群 K，它在 T 中的正规化子包含 G。设 R 是 T 上的等价关系 $u \circ v^{-1} \in K$ ，设 $T'$ 是商空间 T/R，$p: T \to T/R$ 是典范映射。证明 $T'$ 是局部紧的，且若令 $p(u)v = p(u \circ v)$ ，则 T 右作用于 $T'$ ，使得 $t' \to t'v$ 在 $T'$ 上对所有 $v \in T$ 连续。

b) 设 $\mathbf{G}' = p(\mathbf{G})$ ，$H'$ 是 $G'$ 在 $T'$ 中的闭包，$\mathbf{H} = \overline{p}^{1}(\mathbf{H}')$ 。证明若 $u \in H$ ，则关系 $p(v) = p(v')$ 蕴含 $p(u \circ v) = p(u \circ v')$ ，从而 H 左作用于 $T'$ ；此外，若令 $up(v) = p(u \circ v)$ (对 $u \in H, v \in T$ )，则映射 $t' \to ut'$ 在 $T'$ 上连续。最后，若 $u_1, u_2$ 是 H 中使 $p(u_1) = p(u_2)$ 的元素，则有 $u_1t' = u_2t'$ ；于是通过过渡到商，我们定义了一个映射 $(u', t') \to u't'$ (从 $H' \times T'$ 到 $T'$ 中)，使得 $t' \to u't'$ 在 $T'$ 上对所有 $u' \in H'$ 连续。证明若 $u' \in H'$ 且 $v' \in H'$ ，则 $u'v' \in H'$ ，且这样在 $H'$ 上定义的合成律在 $G'$ 上诱导出一个群结构（关于它 $G'$ 同构于 GK/K）。

c) 若 $u \in \mathbf{H}$ ，则关系 $\varphi(x) = \varphi(y)$ 蕴含 $\varphi(u(x)) = \varphi(u(y))$ ，从而存在唯一的映射 $\tilde{u}: Y \to Y$ 使得 $\varphi \circ u = \tilde{u} \circ \varphi$ 。证明 $\tilde{u}$ 是连续且满射的，且 $\tilde{u}_1 = \tilde{u}_2$ 当且仅当 $p(u_1) = p(u_2)$ ；这使我们可以写 $\tilde{u} = \tilde{u}'$ (其中 $u' = p(u)$ )，并定义一个单射映射 $\psi: u' \to \tilde{u}'$ (从 $H'$ 到 $C_s(Y; Y)$ 中)。证明 $\psi$ 是连续的，且 $\psi(u'v') = \psi(u') \circ \psi(v')$ ；用 $\psi$ 把 $H'$ 与 $C_s(Y; Y)$ 的一个子集等同起来，并用 $C'$ 表示 $H'$ 上由 $T'$ 的拓扑诱导的拓扑，证明 $(H', C')$ 满足习题 21 的性质 (A)。

d) 证明若 G 赋有由 $\mathfrak{G}$ 诱导的拓扑，则映射 $(u, x) \to u(x)$ (从 $\mathbf{G} \times \mathbf{X}$ 到 $\mathbf{X}$ 中)是连续的。[证明对每个连续实值函数 $f$ ( $\mathbf{X}$ 上的)，映射 $(u, x) \to f(u(x))$ 在 $\mathbf{G} \times \mathbf{X}$ 上连续，方法是利用 $c$ ) 与习题 21；然后应用第 IX 章，§ 1，第 5 号，命题 4。]

## 解答

本题需沿用第 21 题的条件，即 \(\mathcal C\) 细于逐点拓扑。若只保留本题字面的局部紧和 (A)，取抽象群 \(T=\mathbf R/\mathbf Z\) 按旋转作用在圆 \(X\) 上。取 \(\mathbf Q\)-向量空间分解 \(\mathbf R=\mathbf Q\oplus V\)，令 \(q+v\mapsto q+2v\)，诱导圆群的抽象自同构 \(\tau\)。它固定所有挠元素，而并非恒等。从通常圆拓扑通过 \(\tau\) 拉回的 \(\mathcal C\) 是紧豪斯多夫群拓扑，满足 (A)。取 \(s_0\) 使 \(\tau(s_0)\ne s_0\)，选有理类 \(r_n\to\tau(s_0)\)。则 \(s_0-r_n\to0\) 关于 \(\mathcal C\)，但在通常圆拓扑中趋于非零点 \(s_0-\tau(s_0)\)。可数群 \(G=\langle s_0,\mathbf Q/\mathbf Z\rangle\) 上的评价已不连续，故 (d) 失败。若取 \(f(t)=\cos(2\pi t)\)，其 \(G\)-平移通过相差 \(1/4\) 的两坐标已分离点，故 \(\varphi\) 单射，\(K\) 平凡，且 \(H'=T\)，从而 (c) 的逐点连续性也失败。以下在补足该条件后证明各问。

**(a)** 保持 \(\varphi\) 的自同胚组成子群 \(K\)。对 \(g\in G\)，\(\varphi(gx)\) 的 \(h\) 坐标等于 \(\varphi(x)\) 的 \(hg\) 坐标，故 \(\varphi\) 的纤维关系在 \(g\) 和 \(g^{-1}\) 下都保持，且 \(gKg^{-1}=K\)。关系 \(p(u)=p(v)\) 等价于 \(\varphi\circ u=\varphi\circ v\)。因 \(\varphi\) 连续及 \(\mathcal C\) 细于逐点拓扑，该等式给出闭关系。每个左乘固定群元都是同胚，由 (A) 对它及其逆平移成立，故商映射 \(p\) 开。闭关系和开商映射保证 \(T'\) 豪斯多夫。又由 \(p\) 开，紧邻域的像为紧邻域，故 \(T'\) 局部紧。给定 \(v\in T\)，相同左陪集右乘 \(v\) 仍相同，故 \(p(u)v=p(u\circ v)\) 良定义，并由商性质与 (A) 连续。

**(b)** 由 \(p\) 开，\(H=p^{-1}(\overline{p(G)})=\overline{KG}\)。\(KG\) 中各元素规范化 \(K\)，故对 \(p(v)=p(v')\) 有 \(p(hv)=p(hv')\) 对所有 \(h\in KG\)。令 \(h\to u\in H\)，用固定右平移连续与 \(T'\) 豪斯多夫，得 \(p(uv)=p(uv')\)。因此左作用良定义，且对固定 \(u\) 连续，因为 \(p\) 是商映射。若 \(u_1=k u_2\) 且 \(k\in K\)，则 \(p(u_1v)=p(u_2v)\)，所以左变量也能传到 \(H'\)。

所得乘积对固定左因子连续，对固定右因子由 (a) 也连续。\(G'=p(G)\) 依此乘法为群，同构于 \(GK/K\)，因为 \(G\) 规范化 \(K\)。连续性先给出 \(g'H'\subset H'\) 对 \(g'\in G'\)，再固定任意右因子 \(v'\in H'\) 并取左因子的闭包，得 \(H'H'\subset H'\)。

**(c)** 对 \(h\in KG\)，\(\varphi(hx)\) 只依赖 \(\varphi(x)\)，因为 \(K\) 保持 \(\varphi\)，而 \(G\) 作用为坐标置换。对 \(u\in H=\overline{KG}\) 取极限，由逐点评价连续得同一性质。故存在唯一 \(\tilde u:Y\to Y\) 满足 \(\varphi u=\tilde u\varphi\)。因 \(\varphi:X\to Y\) 是紧到豪斯多夫的满射，故商映射，\(\tilde u\) 连续，且因 \(u\) 满射也是满射。两个诱导映射相等恰当 \(\varphi u_1=\varphi u_2\)，等价于 \(p(u_1)=p(u_2)\)。

在 \(y=\varphi(x)\) 处的评价 \(p(u)\mapsto\tilde u(y)=\varphi(u(x))\) 与 \(p|_H\) 复合连续，而 \(p|_H:H\to H'\) 仍开且满，因为 \(H\) 饱和。故 \(\psi:H'\to\mathcal C_s(Y;Y)\) 连续且单射。由诱导映射的唯一性，\(\psi(u'v')=\psi(u')\circ\psi(v')\)，所以 (b) 的分别连续乘法正是 (A)，\(\mathcal C'\) 亦细于逐点拓扑。

**(d)** \(H'\) 为局部紧豪斯多夫 \(T'\) 的闭子空间，且 \(Y\) 紧可度量化，所以可对稠密子群 \(G'\) 应用第 21(b) 题。由此 \(G'\times Y\) 上评价连续，复合 \(G\to G'\) 和 \(\varphi:X\to Y\) 得 \((g,x)\mapsto\varphi(gx)\) 连续。其单位坐标就是 \(f(gx)\)，故每个连续实函数 \(f\) 与所问评价的复合都连续。紧豪斯多夫 \(X\) 的拓扑由这些实函数生成，故评价连续。

---
