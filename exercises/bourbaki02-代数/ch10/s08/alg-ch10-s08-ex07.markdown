## 题面

设 M 为一个 A-模。我们称 M 的平坦维数（记为 $dpl_{A}$ (M)）为 M 的平坦分解的长度在 $\overline{Z}$ 中的下确界。

a) 如果 n 是一个整数 $\geqslant 0$ ，证明以下条件是等价的：

$\alpha)\mathrm{dpl}_{\mathbf{A}}(\mathbf{M})\leqslant n.$

$\beta)\ \mathrm{Tor}_{r}^{\mathbf{A}}(\mathbf{N},\mathbf{M})=0\ \text{对每个右 A-模 N 及每个整数 }r>n.$

$\gamma)\ \mathrm{Tor}_{n+1}^{\mathbf{A}}(\mathbf{N},\mathbf{M})=0$ 对每个右 A-模 N。

$\delta)\ \mathrm{Tor}_{n+1}^{\mathbf{A}}(\mathbf{N},\mathbf{M})=0$ 对每个单生成右 A-模 N。

ε) 对每个正合列 $0 \rightarrow K \rightarrow P_{n-1} \rightarrow \cdots \rightarrow P_{0} \rightarrow M \rightarrow 0$ ，其中诸 $P_{k}$ 是平坦的，则 K 是平坦的。

b) 证明有 $\mathrm{dpl}_{\mathbf{A}}(\mathbf{M}) \leqslant \mathrm{dp}_{\mathbf{A}}(\mathbf{M})$ ；若 A 是诺特环且 M 是有限生成的，则等号成立。

c) 设 $(\mathbf{N}_{\alpha})_{\alpha \in I}$ 为 A-模的一个归纳系统，N 为其归纳极限。证明不等式

$$
\mathrm{dpl} _ {A} (N) \leqslant \sup _ {\alpha \in I} \mathrm{dpl} _ {A} (N _ {\alpha}).
$$

## 解答

**a)** 用平坦分解计算 Tor 得 $\alpha\Rightarrow\beta\Rightarrow\gamma\Rightarrow\delta$。对 $\varepsilon$ 中任意一列，维数平移给出
$$
\operatorname{Tor}_{n+1}^A(N,M)\simeq\operatorname{Tor}_1^A(N,K),
$$
其中 $n=0$ 时取 $K=M$。特别地，对 $N=A/I$，右端消失等价于 $I\otimes_A K\to A\otimes_A K$ 单射。对于所有右理想 $I$，这就是平坦性的理想判据，故 $\delta\Rightarrow\varepsilon$。截断任一自由分解得到 $\varepsilon\Rightarrow\alpha$。

**b)** 投射模平坦，故得到不等式。若 $A$ 左诺特且 $M$ 有限生成，可取一列有限秩自由模作分解，所有合冲模均有限表示。若 $\operatorname{dpl}_A M=n<\infty$，由 a)，第 $n$ 个合冲模平坦。有限表示平坦模投射，故 $\operatorname{dp}_A M\le n$。

**c)** 对固定右模 $N$，用它的投射分解计算 Tor。张量与滤过上极限交换，而滤过上极限正合，所以
$$
\operatorname{Tor}_r^A(N,\varinjlim N_\alpha)
\simeq \varinjlim\operatorname{Tor}_r^A(N,N_\alpha).
$$
在 $r$ 严格大于各平坦维数上确界时，右端为零。

---
