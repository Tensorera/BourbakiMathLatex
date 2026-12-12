## 题面

**第 16 题** ¶

(a) 设 g 是复李代数. 令 $\bar{g}$ 为使用 C 的自同构 $\lambda \mapsto \bar{\lambda}$ 从 g 导出的复李代数. 令 $g_0$ 为实李代数
由限制标量从 g 导出. 令 $g' \supset g_0$ 为复李代数 $g_0 \otimes_{R} C$. 对所有 $x \in g$, 记

$$
f (x) = \frac {1}{2} (x \otimes 1 - (i x) \otimes i) \in \mathfrak {g} ^ {\prime}, \quad g (x) = \frac {1}{2} (x \otimes 1 + (i x) \otimes i) \in \mathfrak {g} ^ {\prime}.
$$

证明 $f(\text{resp. } g)$ 是从 $\mathfrak{g}$ (分别从 $\overline{\mathfrak{g}}$) 到  的理想 $\mathfrak{m}$ (分别为 $\mathfrak{n}$) 的同构, 且理想 $\mathfrak{g}'$$\mathfrak{m}, \mathfrak{n}$ 在 $\mathfrak{g}'$ 中互补. 这定义了从 $\mathfrak{g}'$ 到 $\mathfrak{m}, \mathfrak{n}$ 的投影算子. 证明对所有 $x \in \mathfrak{g}, f(x) = p(x), g(x) = q(x)$, .

**(b)** 假设 g 是有限维的. 令 G 为李代数为 g 的单连通复李群. 令 $\overline{G}$ 为共轭复李群, $G_{0}$ 为底层实李群. 则 $\mathrm{L}(\overline{\mathbf{G}})=\overline{\mathfrak{g}}$ 且 $\mathrm{L}(G_{0})=g_{0}$. 令 M (分别为 N) 为李代数为 m (分别为 n) 的单连通复李群. 于是 f 定义了从 G 到 M 的同构 $\phi$, g 定义了从  到 N 的同构 $\gamma$, 而李代数为 $\overline{G}$ 的单连通复李群 $G'$ 与 M × N 对应. 证明 $g'$$G'$ 中李代数为 $g_{0}$ 的实积分子群是闭的、单连通的, 并与 $G_{0}$ 对应. 将 $pr_{1}$ (分别为 $pr_{2}$) 限制在 G  M × N 上, 得到从 G (分别从 ) 到 M (分别到 N) 的同构 $\phi$ (分别为 $\gamma$).$\overline{G}$

**(c)** 由 (b) 以及第 10 号的注记 2 推出,  连同  到 $\mathbf{G}'$ 的典范嵌入, 是 $\mathbf{G}_0$ 的万有复化.$\mathbf{G}'$$\mathbf{G}_0$

**(d)** 设 H 是李代数为 g 的连通复李群, $\bar{H}$ 是共轭复李群, $H_{0}$ 是底层实李群, 且 G 是 H 的万有覆盖空间. 令 K 为 G 到 H 的典范态射的 (离散) 核. 证明 K 是 $G'$ 的中心子群. 因而 $G_{0}$ 到 $G'$ 的典范嵌入定义了 $H_{0}$ 到 $G'/N$ 的嵌入 i. 证明 $(G'/N, i)$ 是 $H_{0}$ 的万有复化. (注意这个有序对具有命题 20 的万有性质.)

**(e)** 记 $G^{\prime}/N = (H_{0})_{\mathbf{c}}$. 由 (d) 推出从 $\psi$$(\mathrm{H}_{0})_{\mathbf{c}}$ 到 $H \times \bar{H}$ 的典范态射 , 它是一个覆盖映射. 通过例子 $H = C^{*}$ 证明 $\psi$ 一般不是同构.

## 解答

**(a)** 令 $J$ 为 $\mathfrak g_0$ 上乘以 $i$ 的实线性算子，并复线性延拓到 $\mathfrak g'$。则 $J^2=-1$，且 $J[x,y]=[Jx,y]=[x,Jy]$，所以两个特征值 $\pm i$ 的空间 $\mathfrak m,\mathfrak n$ 是互补理想，彼此括号为零。射影 $(1-iJ)/2,(1+iJ)/2$ 在 $x\otimes1$ 上正给题列 $f(x),g(x)$。$f$ 对原复标量线性，$g$ 对共轭复标量线性；由于互补理想彼此交换，射影保持括号。两者分别为双射：其像由各自特征分量生成，且投影到第一实分量可恢复 $x/2$。这即所需的同构。

**(b)** 两个李代数同构在单连通群上积分，所得为 $G\simeq M$、$\bar G\simeq N$ 的复李群同构。因 $\mathfrak g'=\mathfrak m\oplus\mathfrak n$，$G'=M\times N$。在此识别下，$G_0$ 的嵌入为
$$
j(x)=(\phi(x),\gamma(\bar x)),
$$
其中 $\bar x$ 表示同一底层元素放入共轭群。它的微分是 $x\mapsto f(x)+g(x)=x\otimes1$；由两投影均为实解析同构，它是一个实解析同构的图，故闭且同构于单连通的 $G_0$。由积分子群唯一性，这就是所求实积分子群。图的两个投影在用各自的复结构识别后正是 $\phi,\gamma$。

**(c)** 到任意复李群的实李群态射 $G_0\to L$，其微分唯一复线性延拓到 $\mathfrak g'$。由 $G'$ 单连通，该微分积分为唯一复李群态射 $G'\to L$；限制到 $j(G_0)$ 与原态射微分相同，且 $G_0$ 连通，所以相等。这给出所述万有复化的泛性质。

**(d)** $K=\ker(G\to H)$ 是离散正规子群，而 $G$ 连通，故共轭作用在 $K$ 的每个元素上恒定，$K$ 中央。其在 $G'$ 中的像
$$
N=j(K)=\{(\phi(k),\gamma(\bar k)):k\in K\}
$$
由 (b) 的直积分解仍为离散闭中央子群。嵌入 $j$ 因而下沉为 $H_0=G_0/K$ 到 $G'/N$ 的嵌入（核恰是 $K$，闭图的像也仍闭）。给定 $H_0\to L$ 的实李态射，先提升到 $G_0$，按 (c) 唯一延拓到 $G'$。它在 $N$ 上为单位，因为在 $j(G_0)$ 上是所给的提升。于是唯一降到 $G'/N$，这就是万有性质。

**(e)** 在 $G'\simeq G\times\bar G$ 下，$G\to H$ 与 $\bar G\to\bar H$ 的乘积商掉 $K\times\bar K$，而万有复化只商掉其中的对角像 $N$。因此有典范的满射局部同构
$$
(G\times\bar G)/N\longrightarrow H\times\bar H,
$$
其核为离散群 $(K\times\bar K)/N$，故是覆叠。若 $H=\mathbb C^\times$，在加法覆叠 $\mathbb C^2$ 上用复坐标识别第二共轭因子，则 $N$ 由 $(2\pi i,-2\pi i)$ 生成，目标商掉的则是 $(2\pi i\mathbb Z)^2$。例如 $(2\pi i,0)$ 定义非平凡核元，所以一般不是同构。

---
