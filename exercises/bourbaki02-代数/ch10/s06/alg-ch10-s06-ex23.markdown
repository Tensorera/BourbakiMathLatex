## 题面

设G是一个群，M是一个以G为算子域的群（1，第29页，定义2）。我们用 $^{g}m$ 表示 $g \in G$ 与 $m \in M$ 的复合。我们说M是一个G-群，如果有 $^{h(g)m} = ^{hg}m$ （对 $m \in M$ , $g$ , $h \in G$ ），换句话说，如果映射 $\varphi$ （从 G 到 Aut(M)，由 $\varphi(g), m = ^{g}m$ （对 $g \in G$ , $m \in M$ ）给出）是一个同态。

如果 M 是一个 G-群，我们用 $\mathbf{H}^{0}(\mathbf{G},\mathbf{M})$ 表示 M 的由元素 $m\in M$ （满足 $^{g}m=m$ ，对所有 $g\in G$ ）组成的子群，并用 $\mathbf{Z}^{1}(\mathbf{G},\mathbf{M})$ 表示从 G 到 M 的满足以下条件的映射 h 的集合：

$$
h (g g ^ {\prime}) = h (g) ^ {g} h (g ^ {\prime}) \quad \text { for } \quad g, g ^ {\prime} \in G.
$$

a) 我们说两个元素 $h_1, h_2$ （$Z^1(\mathbf{G}, \mathbf{M})$ 中的）是上同调的，如果存在一个元素 $m$ （属于 $\mathbf{M}$ ）使得 $h_2(g) = m^{-1} h_1(g)^g m$ （对所有 $g \in \mathbf{G}$ ）。证明这样定义的关系是 $Z^1(\mathbf{G}, \mathbf{M})$ 上的一个等价关系；其商集记为 $H^1(\mathbf{G}, \mathbf{M})$ 。$H^1(\mathbf{G}, \mathbf{M})$ 中映射 $i \in Z^1(\mathbf{G}, \mathbf{M})$ （它满足 $i(g) = 1_{\mathbf{M}}$ ，对所有 $g \in \mathbf{G}$ ）的类记为 $e_{G,\mathbf{M}}$ 或简记为 $e_{\mathbf{M}}$ 。

b) 设 $f: \mathbf{M} \to \mathbf{N}$ 为 G-群的一个同态（I，第30页，定义3）；证明 $f$ 诱导一个群同态 $f^{0}: \mathrm{H}^{0}(\mathbf{G}, \mathbf{M}) \to \mathrm{H}^{0}(\mathbf{G}, \mathbf{N})$ 以及一个映射 $f^{1}: \mathrm{H}^{1}(\mathbf{G}, \mathbf{M}) \to \mathrm{H}^{1}(\mathbf{G}, \mathbf{N})$ 使得 $f^{1}(e_{\mathbf{M}}) = e_{\mathbf{N}}$ .

c) 设 $\mathbf{M} \xrightarrow{i} \mathbf{N} \xrightarrow{p} \mathbf{Q}$ 为一个由 $\mathbf{G}$ -群与同态构成的序列，其中 $i$ 单射， $p$ 满射，且

$$
\operatorname{Im} (i) = \operatorname{Ker} (p).
$$

证明群 $\mathbf{N}^{\prime}=p^{-1}(\mathbf{H}^{0}(\mathbf{G},\mathbf{Q}))$ 作用于 $\mathbf{Z}^{1}(\mathbf{G},\mathbf{M})$ ，使得 $(n,h)(g)=n^{-1}h(g)^{g}n$ （对 $n\in\mathbf{N}^{\prime}$ , $h\in\mathbf{Z}^{1}(\mathbf{G},\mathbf{M})$ , $g\in\mathbf{G}$ ）；证明该作用通过取商诱导出 $\mathbf{H}^{0}(\mathbf{G},\mathbf{Q})$ 在 $\mathbf{H}^{1}(\mathbf{G},\mathbf{M})$ 上的一个作用。映射 $i^{1}:\mathbf{H}^{1}(\mathbf{G},\mathbf{M})\to\mathbf{H}^{1}(\mathbf{G},\mathbf{N})$ 通过取商定义了一个从 $\mathbf{H}^{1}(\mathbf{G},\mathbf{M})/\mathbf{H}^{0}(\mathbf{G},\mathbf{Q})$ 到 $\operatorname{Im}(i^{1})$ 上的双射。

d) $\mathbf{H}^0 (\mathbf{G},\mathbf{Q})$ 在 $\mathbf{H}^{1}(\mathbf{G},\mathbf{M})$ 上的作用使我们可以定义一个映射 $\partial :\mathbf{H}^{0}(\mathbf{G},\mathbf{Q})\to \mathbf{H}^{1}(\mathbf{G},\mathbf{M})$ ，它由 $\partial (q) = q\cdot e_{\mathrm{M}}$ （对 $q\in \mathbf{H}^0 (\mathbf{G},\mathbf{Q})$ ）给出。证明我们有

$$
\operatorname{Im} \left(i ^ {0}\right) = \operatorname{Ker} \left(p ^ {0}\right), \operatorname{Im} \left(p ^ {0}\right) = \partial^ {- 1} (e _ {\mathrm{M}}), \quad \operatorname{Im} (\partial) = (i ^ {1}) ^ {- 1} \left(e _ {\mathrm{N}}\right), \quad \operatorname{Im} \left(i ^ {1}\right) = (p ^ {1}) ^ {- 1} \left(e _ {\mathrm{Q}}\right).
$$

e) 我们现在假设 $i(\mathbf{M})$ 包含于 $\mathbf{N}$ 的中心中。证明 $\partial$ 是一个群同态；构造群 $\mathrm{H}^{1}(\mathrm{G},\mathrm{M})$ 在集合 $\mathrm{H}^{1}(\mathrm{G},\mathrm{N})$ 上的一个作用，使得映射 $p^1$ 通过取商定义了一个从 $\mathrm{H}^{1}(\mathrm{G},\mathrm{N}) / \mathrm{H}^{1}(\mathrm{G},\mathrm{M})$ 到 $\operatorname{Im}(p^1)$ 上的双射。

f) 设 E 为从 G 到 N 的映射 k 的集合，使得 $p \circ k \in \mathbb{Z}^{1}(\mathbf{G}, \mathbf{Q})$ 。对于 $k \in E$ ，证明存在一个元素 $f_{k}$ 的 $\mathbb{Z}^{2}(\mathbf{G}, \mathbf{M})$ 使得 $i(f_{k}(x, y)) = k(x)^{x} k(y)(k(xy))^{-1}$ 当 $x, y \in G$ 。证明映射 $k \mapsto f_{k}$ 通过取商定义了一个映射 $\partial^{1}: H^{1}(\mathbf{G}, \mathbf{Q}) \to H^{2}(\mathbf{G}, \mathbf{M})$ 。证明我们有 Im $(p^{1}) = (\partial^{1})^{-1}(0)$ 。

## 解答

用 $h^n(g)=n^{-1}h(g)\,{}^g n$ 记题中的变换，且把 $M$ 识别为 $\ker p$。

**(a)** 代入交叉同态恒等式，$n$ 与 $n^{-1}$ 的相邻因子抵消，得 $h^n(gg')=h^n(g)\,{}^g h^n(g')$。并且 $(h^n)^{n'}=h^{nn'}$，故这是右作用；取逆即给等价的左作用。取 $n\in M$ 的轨道关系为等价关系，常值 $1$ 给定基点。

**(b)** 等变同态 $f$ 将不变元映到不变元，诱导群同态。复合 $f\circ h$ 仍为交叉同态，且 $f(h^m)=(f\circ h)^{f(m)}$，故给出保基点映射于商集。

**(c)** 若 $p(n)\in H^0(G,Q)$，则 $p(h^n(g))=p(n)^{-1}\,{}^g p(n)=1$，所以公式在 $Z^1(G,M)$ 内定义右作用。因 $M$ 是 $N'$ 的正规子群，对其轨道取商后，作用通过 $N'/M=H^0(G,Q)$。两条 $M$-值交叉同态在 $H^1(G,N)$ 中同类，恰当且仅当被某个 $n\in N$ 如上联系；把等式施以 $p$ 得 $p(n)\in H^0(G,Q)$。因此 $i^1$ 的各纤维正是该作用的轨道，得到所需双射。

**(d)** 不变元中的核显然是 $M^G$。对 $q\in Q^G$ 选提升 $n$，$\partial(q)$ 由 $n^{-1}\,{}^g n$ 表示。若它在 $M$ 中是基点，则有 $n^{-1}\,{}^g n=m^{-1}\,{}^g m$ 对某个 $m\in M$ 成立，故 $nm^{-1}$ 是 $q$ 的不变提升；反向直接可见。这给出第二个等式。由 (c)，$i^1$ 的基点纤维是基点轨道，恰为 $\operatorname{im}\partial$。最后，若 $p\circ h$ 与常值 $1$ 等价，就用等价元在 $N$ 中的提升变换 $h$，使其像常值 $1$，得到 $M$-值代表。反之 $M$-值交叉同态显然映到基点。

**(e)** 今设 $M$ 中央。对提升 $n,n'$，有 $(nn')^{-1}\,{}^g(nn')=(n^{-1}\,{}^g n)(n'^{-1}\,{}^g n')$，因为两个因子中央，故 $\partial$ 是群同态。按点相乘 $M$-值交叉同态与 $N$-值交叉同态给出一个交叉同态；中央性也保证相容于两边的等价变换，于是定义 $H^1(G,M)$ 的作用。若两个 $N$-值类在 $Q$ 中同像，可先用某个等价元的提升作变换，使其 $Q$-值代表相同。此时两个代表逐点的比值落在 $M$，中央性与交叉同态式说明这个比值是一个 $M$-值交叉同态。反之该乘法不改变 $Q$-像，所以纤维正是轨道。

**(f)** 若 $p\circ k$ 为交叉同态，则缺陷 $k(x)\,{}^x k(y)k(xy)^{-1}$ 落在 $M$，唯一确定 $f_k(x,y)$。比较三因子的两种括号，并用缺陷中央，得到
$$
f_k(x,y)f_k(xy,z)={}^{x} f_k(y,z)\,f_k(x,yz),
$$
这就是二上循环式。将提升 $k$ 乘以 $M$-值一上链使缺陷乘以其余边界。若在 $Q$ 中对代表施以等价变换，则用等价元在 $N$ 中的提升 $n$ 把 $k(x)$ 改为 $n^{-1}k(x)\,{}^x n$；所得缺陷由 $n$ 共轭，中央性使它不变。因此缺陷类定义 $\partial^1$。缺陷类为零恰当且仅当可以乘一个 $M$-值一上链使缺陷恒为 $1$，即有 $N$-值交叉同态提升，这等价于属于 $\operatorname{im}p^1$。

---
