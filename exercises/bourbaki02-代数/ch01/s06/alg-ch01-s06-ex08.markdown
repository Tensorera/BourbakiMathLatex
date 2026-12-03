## 题面

¶ 使用上述习题的记号，C(G, A) 用于表示从 G 到 A 的映射群。G 通过以下公式作用于 C(G, A)

$$
\left(^ {g} \phi\right) \left(g ^ {\prime}\right) = ^ {g} \left(\phi \left(g ^ {- 1} g ^ {\prime}\right)\right).
$$

若 $\sigma$ 表示 $\mathbf{G}$ 到 $\operatorname{Aut}(\mathbf{C}(\mathbf{G},\mathbf{A}))$ 的相应同态，则半直积 $\mathbf{C}(\mathbf{G},\mathbf{A}) \times_{\sigma} \mathbf{G}$ 记为 $\mathbf{E}_0$。

(a) 设 $\varepsilon: \mathbf{A} \to \mathbf{C}(\mathbf{G}, \mathbf{A})$ 为这样的映射：它把每个 $a \in \mathbf{A}$ 对应到等于 $a$ 的常值映射。证明 $\varepsilon$ 是一个单射同态，且与 $\mathbf{G}$ 的作用相容。

(b) 设 $\mathbf{A} \xrightarrow{i} \mathbf{E} \xrightarrow{p} \mathbf{G}$ 是 $\mathbf{G}$ 的一个以 $\mathbf{A}$ 为核的扩张，使得 $i(ga) = xi(a)x^{-1}$（若 $a \in \mathbf{A}, x \in \mathbf{E}$ 且 $g = p(x)$）。设 $\rho$ 是一个映射 $\mathbf{G} \to \mathbf{E}$，使得 $p \circ \rho = \operatorname{Id}_{\mathbf{G}}$。对所有 $x \in \mathbf{E}$，设 $\phi_x$ 是 $\mathbf{G}$ 到 $\mathbf{A}$ 的一个映射，使得

$$
x \rho (p (x ^ {- 1}) g) = i (\phi_ {x} (g)) \rho (g) \quad \text { for   all } g \in G.
$$

证明

$$
\phi_ {x y} = \phi_ {x} + ^ {p (x)} \phi_ {y} \quad \text { if } x, y \in \mathbf {E}.
$$

推断映射 $\Phi: \mathbf{E} \to \mathbf{E}_0$（它由

$$
\Phi (x) = (\phi_ {x}, p (x))
$$

定义）是一个同态，且使以下图表交换：

$$
\begin{array}{c c c c c} \mathrm{A} & \stackrel {{i}} {{\longrightarrow}} & \mathrm{E} & \stackrel {{p}} {{\longrightarrow}} & \mathrm{G} \\ \Big \downarrow_ {\varepsilon} & & \Big \downarrow_ {\Phi} & & \Big \downarrow_ {\mathrm{Id} _ {G}} \\ \mathrm{C(G,A)} & \longrightarrow & \mathrm{E} _ {0} & \longrightarrow & \mathrm{G} \end{array} .
$$

(c) A 上的 G-均值是满足以下两个条件的同态

$$
m \colon \mathbf {C} (\mathbf {G}, \mathbf {A}) \rightarrow \mathbf {A}
$$

满足以下两个条件：

$$
(c _ {1}) m \circ \varepsilon = \mathrm{Id} _ {\mathrm{A}}
$$

$$
(c _ {2}) m (^ {g} \phi) = ^ {g} m (\phi) \quad \text { if } g \in \mathrm{G}, \phi \in \mathrm{C} (\mathrm{G}, \mathrm{A}).
$$

设 $m$ 是 A 上的 G-均值。证明，如果 $\phi$ 是交叉同态且 $a = m(\phi)$，则 $\phi = \theta_{-a}$（参见习题 7）。特别地，

$$
\mathbf {Z} (\mathbf {G}, \mathbf {A}) = \mathbf {B} (\mathbf {G}, \mathbf {A}).
$$

证明映射 $(\phi, g) \mapsto (m(\phi), g)$ 是 $\mathbf{E}_0$ 到 $\mathbf{A} \times_{\tau} \mathbf{G}$ 的一个同态。由此推出，每个扩张 $\mathbf{E}$（$\mathbf{G}$ 的、以 $\mathbf{A}$ 为核且满足 $(b)$ 中条件者）都同构于 $\mathbf{A} \times_{\tau} \mathbf{G}$（使用复合 $\mathbf{E} \xrightarrow{\Phi} \mathbf{E}_0 \to \mathbf{A} \times_{\tau} \mathbf{G}$），从而有一个截面。证明两个这样的截面可以通过 $\mathbf{E}$ 的一个内自同构（由 $\mathbf{A}$ 的一个元素所定义）相互变换（使用习题 7 以及以下事实：$\mathbf{Z}(\mathbf{G}, \mathbf{A}) = \mathbf{B}(\mathbf{G}, \mathbf{A})$）。

(d) 假设 G 是 n 阶有限群，且映射 $\alpha \mapsto n\alpha$ 是 A 的一个自同构。对所有 $\phi \in \mathrm{C}(\mathrm{G}, \mathrm{A})$，设 $m(\phi)$ 表示 A 中满足

$$
n. m (\phi) = \sum_ {g \in G} \phi (g).
$$

的唯一元素。证明 m 是 A 上的一个 G-均值。

这特别适用于 A 是阶与 n 互素的有限群的情形。

## 解答

**(a)** 常值映射逐点相加，故 $\varepsilon$ 是单射同态。对任一点 $h\in G$，$({}^g\varepsilon(a))(h)={}^ga$，所以 $({}^g\varepsilon(a))=\varepsilon({}^g a)$。

**(b)** 设 $h=p(x),k=p(y)$。$\phi_x(g)$ 唯一存在，因为等式两侧去掉 $i(\phi_x(g))$ 后的元素在 $G$ 中都投影到 $g$，其比值在 $i(A)$ 内。由定义及共轭作用，

$$
\begin{aligned}
xy\rho(k^{-1}h^{-1}g)
&=x i\!\left(\phi_y(h^{-1}g)\right)\rho(h^{-1}g)\\
&=i\!\left({}^{h}\phi_y(h^{-1}g)\right)i(\phi_x(g))\rho(g).
\end{aligned}
$$

故 $\phi_{xy}=\phi_x+{}^{p(x)}\phi_y$。按半直积的乘法公式，$\Phi$ 因此是同态，且第二坐标为 $p$。若 $x=i(a)$，则 $p(x)=1$，公式给出 $\phi_x(g)=a$ 对每个 $g$ 成立。因此 $\Phi i(a)=(\varepsilon(a),1)$，两个方块都交换。

**(c)** 若 $\phi$ 是交叉同态，则 $({}^g\phi)(g')={}^g\phi(g^{-1}g')=\phi(g')-\phi(g)$。按题中 $C(G,A)$ 的作用记法，这表示 $({}^g\phi)=\phi-\varepsilon(\phi(g))$。应用 $m$ 得 $({}^g a)=a-\phi(g)$，其中 $a=m(\phi)$，故 $\phi(g)={}^g(-a)-(-a)=\theta_{-a}(g)$。于是 $Z(G,A)=B(G,A)$。

由 $m$ 的加法性与等变性，$(\psi,g)\mapsto(m(\psi),g)$ 保持半直积乘法。将它与 $\Phi$ 复合，得到与核的嵌入及商投影相容的同态 $E\to A\rtimes_\tau G$，因为 $m\varepsilon=1$。该同态单射，因为它在核上单射且诱导商群上的恒等映射。它也满射：先提升目标元素的第二坐标，再通过乘一个核元素修正第一坐标。因此是扩张的同构，并把半直积的典范截面传给 $E$。由第 7 题 (b)，两个截面相应的交叉同态之差属于 $Z(G,A)=B(G,A)$，故两截面经 $i(A)$ 中元素共轭。

**(d)** 因乘以 $n$ 是自同构，$m(\phi)$ 是 $\sum_{g\in G}\phi(g)$ 在该自同构下的唯一原像，所以 $m$ 有定义且是同态。常值函数的和是 $na$，所以 $m\varepsilon(a)=a$。左乘 $g^{-1}$ 置换求和指标，且 $g$ 的作用可移到和号外，所以

$$
n\,m({}^g\phi)=\sum_{h\in G}{}^g\phi(g^{-1}h)
={}^g\sum_{h\in G}\phi(h)=n\,{}^gm(\phi).
$$

约去乘以 $n$ 的自同构即得等变性。若 $A$ 有限且 $|A|$ 与 $n$ 互素，取 $u,v\in\mathbf Z$ 使 $un+v|A|=1$，则乘以 $u$ 是乘以 $n$ 的逆。

---
