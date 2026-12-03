## 题面

设 X 是紧空间，T 是 X 的所有同胚所成的群的一个子群，赋有局部紧拓扑 $\mathcal{C}$ ，关于它习题 21 的条件 (A) 满足。设 G 是 T 的一个可数子群，$f$ 是 X 上的一个连续实值函数。考察连续映射 $x \to \varphi(x)$ (从 X 到 $\mathbf{I}^{\mathrm{G}}$ 中)，其中 $\mathbf{I} = f(\mathbf{X}) \subset \mathbf{R}$ 且 $\varphi(x) = (f(u(x)))_{u \in \mathbf{G}}$ 。设 Y 是 X 在 $\varphi$ 下的像；Y 是 $\mathbf{I}^{\mathrm{G}}$ 的一个紧可度量化子空间。

a) 证明所有这样的 $v \in T$ (满足 $\varphi \circ v = \varphi$ )所成之集是 T 的一个子群 K，它在 T 中的正规化子包含 G。设 R 是 T 上的等价关系 $u \circ v^{-1} \in K$ ，设 $T'$ 是商空间 T/R，$p: T \to T/R$ 是典范映射。证明 $T'$ 是局部紧的，且若令 $p(u)v = p(u \circ v)$ ，则 T 右作用于 $T'$ ，使得 $t' \to t'v$ 在 $T'$ 上对所有 $v \in T$ 连续。

b) 设 $\mathbf{G}' = p(\mathbf{G})$ ，$H'$ 是 $G'$ 在 $T'$ 中的闭包，$\mathbf{H} = \overline{p}^{1}(\mathbf{H}')$ 。证明若 $u \in H$ ，则关系 $p(v) = p(v')$ 蕴含 $p(u \circ v) = p(u \circ v')$ ，从而 H 左作用于 $T'$ ；此外，若令 $up(v) = p(u \circ v)$ (对 $u \in H, v \in T$ )，则映射 $t' \to ut'$ 在 $T'$ 上连续。最后，若 $u_1, u_2$ 是 H 中使 $p(u_1) = p(u_2)$ 的元素，则有 $u_1t' = u_2t'$ ；于是通过过渡到商，我们定义了一个映射 $(u', t') \to u't'$ (从 $H' \times T'$ 到 $T'$ 中)，使得 $t' \to u't'$ 在 $T'$ 上对所有 $u' \in H'$ 连续。证明若 $u' \in H'$ 且 $v' \in H'$ ，则 $u'v' \in H'$ ，且这样在 $H'$ 上定义的合成律在 $G'$ 上诱导出一个群结构（关于它 $G'$ 同构于 GK/K）。

c) 若 $u \in \mathbf{H}$ ，则关系 $\varphi(x) = \varphi(y)$ 蕴含 $\varphi(u(x)) = \varphi(u(y))$ ，从而存在唯一的映射 $\tilde{u}: Y \to Y$ 使得 $\varphi \circ u = \tilde{u} \circ \varphi$ 。证明 $\tilde{u}$ 是连续且满射的，且 $\tilde{u}_1 = \tilde{u}_2$ 当且仅当 $p(u_1) = p(u_2)$ ；这使我们可以写 $\tilde{u} = \tilde{u}'$ (其中 $u' = p(u)$ )，并定义一个单射映射 $\psi: u' \to \tilde{u}'$ (从 $H'$ 到 $C_s(Y; Y)$ 中)。证明 $\psi$ 是连续的，且 $\psi(u'v') = \psi(u') \circ \psi(v')$ ；用 $\psi$ 把 $H'$ 与 $C_s(Y; Y)$ 的一个子集等同起来，并用 $C'$ 表示 $H'$ 上由 $T'$ 的拓扑诱导的拓扑，证明 $(H', C')$ 满足习题 21 的性质 (A)。

d) 证明若 G 赋有由 $\mathfrak{G}$ 诱导的拓扑，则映射 $(u, x) \to u(x)$ (从 $\mathbf{G} \times \mathbf{X}$ 到 $\mathbf{X}$ 中)是连续的。[证明对每个连续实值函数 $f$ ( $\mathbf{X}$ 上的)，映射 $(u, x) \to f(u(x))$ 在 $\mathbf{G} \times \mathbf{X}$ 上连续，方法是利用 $c$ ) 与习题 21；然后应用第 IX 章，§ 1，第 5 号，命题 4。]

## 解答

---
