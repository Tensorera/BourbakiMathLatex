## 题面

设 F 与 G 是处于分离对偶中的两个向量空间，G（相应地，F）当后者赋以拓扑 σ(F, G)（相应地，σ(G, F)）时与 F（相应地，G）的对偶视为同一。设 S（相应地，T）是 F（相应地，G）的一个覆盖，由对于 σ(F, G)（相应地，σ(G, F)）凸、均衡且有界的子集组成。证明下列命题等价：

$\alpha)$ 每个集 $\mathbf{M} \in \mathfrak{S}$ 对于 $\mathfrak{T}$-拓扑预紧。

β) 每个集 $\mathbf{N} \in \mathfrak{T}$ 对于 $\mathfrak{S}$-拓扑预紧。

$\gamma)$ 在每个集 $\mathbf{M} \in \mathfrak{S}$ 上，由 $\mathfrak{T}$-拓扑诱导的拓扑与由 $\sigma(\mathrm{F}, \mathrm{G})$ 诱导的拓扑相同。

$\delta)$ 在每个集 $\mathbf{N} \in \mathfrak{T}$ 上，由 $\mathfrak{S}$-拓扑诱导的拓扑与由 $\sigma(\mathbf{G}, \mathbf{F})$ 诱导的拓扑相同。

（利用 III, 第 17 页 的命题 5 证明 $\alpha$ ) 蕴含 $\delta$ )，并利用 II, 第 74 页 的习题 1 证明 $\delta$ ) 蕴含 $\beta$。）

## 解答

记 $p_N(x)=\sup_{y\in N}|\langle x,y\rangle|$，$q_M(y)=\sup_{x\in M}|\langle x,y\rangle|$。两个一致收敛拓扑都比相应弱拓扑细，因为两族覆盖全空间。

$\alpha\Rightarrow\delta$：固定 $M\in\mathfrak S,N\in\mathfrak T$。对给定 $\varepsilon>0$，用 $p_N$ 的有限 $\varepsilon$ 网 $x_1,\ldots,x_r\in M$ 覆盖 $M$。对 $y,y_0\in N$ 有
$$
q_M(y-y_0)\le \max_i|\langle x_i,y-y_0\rangle|+2\varepsilon.
$$
这说明 $q_M$ 在 $N$ 上的收敛由弱收敛控制，得到 $\delta$。交换两空间给 $\beta\Rightarrow\gamma$。

$\delta\Rightarrow\beta$：固定 $N\in\mathfrak T$。因 $N-N\subset 2N$，且弱拓扑与 $\mathfrak S$ 拓扑在 $2N$ 上都由各自在 $N$ 上的拓扑伸缩得到，它们在 $0$ 处对 $N-N$ 给相同的邻域。故在 $N$ 上，两种拓扑还诱导相同的一致结构。$N$ 弱有界，映入配对的标量乘积后每坐标有界，所以弱预紧，因而在 $\mathfrak S$ 拓扑下也预紧。交换两空间给 $\gamma\Rightarrow\alpha$，于是四命题等价。

---
