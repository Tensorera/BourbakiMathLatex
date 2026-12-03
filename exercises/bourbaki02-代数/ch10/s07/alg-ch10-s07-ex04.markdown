## 题面

\* 设 g 为一个李 k-代数，M 为一个 g-模。g 被 M 的扩张是 k-模的一个正合列 $0 \rightarrow M \xrightarrow{i} h \xrightarrow{p} g \rightarrow 0$ ，其中 h 是李 k-代数，p 是李代数同态，且 $i(p(H)m) = [H, i(m)]$ 对 $H \in h, m \in M$ 成立。两个扩张

$$
0 \rightarrow \mathrm{M} \stackrel {i} {\rightarrow} \mathfrak {h} \stackrel {p} {\rightarrow} \mathfrak {g} \rightarrow 0, 0 \rightarrow \mathrm{M} \stackrel {i ^ {\prime}} {\rightarrow} \mathfrak {h} ^ {\prime} \stackrel {p ^ {\prime}} {\rightarrow} \mathfrak {g} \rightarrow 0
$$

被称为等价的，如果存在一个同态 $u: \mathfrak{h} \to \mathfrak{h}'$ 使得 $p' \circ u = p$ , $u \circ i = i'$ 。我们用 Liex (g, M) 表示 g 被 M 扩张的等价类集合。我们假设 g 是一个自由 k-模。

a) 设 $(\mathcal{E}):0\to \mathrm{M}\stackrel {i}{\to}\mathfrak{h}\stackrel {p}{\to}\mathfrak{g}\to 0$ 为 $\mathfrak{g}$ 被 $\mathbf{M}$ 的一个扩张；我们选择一个 $k$ -线性截面 $s:\mathfrak{g}\to \mathfrak{h}$ （相对于 $p$ ）。我们用下式定义一个元素 $f\in C^2 (\mathfrak{g},\mathbf{M})$ （X，第 196 页，习题 28，b））：

$$
i (f (x, y)) = [ s (x), s (y) ] - s ([ x , y ]) \quad \text { for } \quad x  ,   y \in \mathfrak {g}  .
$$

证明 $f$ 是一个 2-上循环，且它在 $\mathbf{H}^{2}(\mathfrak{g},\mathbf{M})$ 中的类不依赖于 $s$ 的选择；我们将其记作 $\theta(\mathcal{E})$ 。b) 证明 $\theta$ 定义了从 Liex $(\mathfrak{g},\mathbf{M})$ 到 $\mathbf{H}^{2}(\mathfrak{g},\mathbf{M})$ 上的一个双射。直接描述 Liex $(\mathfrak{g},\mathbf{M})$ 上经由 $\gamma$ 转移而得到的群结构。

c) 设 U 为 g 的包络代数， $M_{(\pi)}$ 为借助增广 $\pi: U \to k$ 与 M 相关联的 (U, U)-双模（X，第 196 页，习题 27）。设 $0 \to M_{(\pi)} \to B \xrightarrow{p} U \to 0$ 为 U 被 $M_{(\pi)}$ 的一个扩张（习题 1）；我们用 b 表示 B 中满足 $p(b) \in j(g)$ 的元素 b 的集合。

的元素b的集合。证明b是一个李k-代数，是g通过M的一个扩张。此构造定义了一个映射 $\lambda: \mathrm{Ex}_{k}(\mathrm{U}, \mathrm{M}_{(\pi)}) \to \mathrm{Liex}(\mathfrak{g}, \mathrm{M})$ 。证明该图表

$$
\begin{array}{c c c} \operatorname{Ex} _ {k} (\mathrm{U}, \mathrm{M} _ {(\pi)}) & \xrightarrow {\lambda} & \text { Liex(g,M) } \\ \downarrow^ {c} & & \downarrow^ {\gamma} \\ \mathrm{H} ^ {2} (\mathrm{U}, \mathrm{M} _ {(\pi)}) & \xrightarrow {\varphi^ {2}} & \mathrm{H} ^ {2} (\mathrm{g,M}) \end{array}
$$

（其中 $\varphi^2$ 是 X 第 196 页习题 27 所定义的同构）是交换的。由此推出 $\lambda$ 是一个同构。\*

## 解答

**a)** 因 $p$ 为李同态，差 $[s(x),s(y)]-s([x,y])$ 落在 $i(M)$，且交错双线性。核内的括号为零。把定义代入 $s(x),s(y),s(z)$ 的 Jacobi 等式，$s$ 的部分由 $\mathfrak g$ 内的 Jacobi 等式消去，余项就是
$$
x f(y,z)-y f(x,z)+z f(x,y)-f([x,y],z)+f([x,z],y)-f([y,z],x)=0.
$$
若换截面 $s+i t$，差为 $d t(x,y)=x t(y)-y t(x)-t([x,y])$，故类不变。

**b)** 反向在 $\mathfrak g\oplus M$ 上定义
$$
[(x,m),(y,n)]=([x,y],\,x n-y m+f(x,y)).
$$
交错与 Jacobi 分别由交错性、上循环等式和 $M$ 的模恒等式得到。包含及投影给出所需扩张。自由性保证每个扩张能取线性截面而成为此模型。改变 $f$ 一个上边缘恰由改变坐标 $(x,m)\mapsto(x,m-t(x))$ 实现，因此为双射。群运算可直接取两个扩张的纤维积，再商掉反对角核 $(i(m),-i'(m))$；截面的括号差相加，故对应上同调加法，逆元反转核的标识。

**c)** $j(\mathfrak g)\subset U$ 对交换子闭合，故逆像对交换子亦闭合且是李代数。由 PBW，$j$ 为单射且 $U$ 是自由 $k$-模。逆像到 $\mathfrak g$ 满，核为 $i(M)$。对提升 $b$ 有 $[b,i(m)]=i(xm)$，因为 $p(b)=j(x)$ 的增广为零，右作用项消失。故得到所述扩张。以代数截面 $s$ 限制到 $j(\mathfrak g)$，其李上循环就是
$$
(x,y)\longmapsto f(j(x),j(y))-f(j(y),j(x)).
$$
从 Chevalley–Eilenberg 分解到 bar 分解的比较映射，在度二正把 $x\wedge y$ 送到 $[j(x)|j(y)]-[j(y)|j(x)]$；在一般度用全排列带符号和，微分相容由 $j([x,y])=[j(x),j(y)]$ 得到。它提升恒等并比较两个投射分解，因而诱导题示同构 $\varphi^2$。上述公式证明图交换。其他两边是分类同构，故 $\lambda$ 是群同构。

---
