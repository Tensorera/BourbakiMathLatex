## 题面

**第 17 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $(x, h, y)$ 为一个主 $\mathfrak{sl}_2$ 三元组，位于半单代数 $\mathfrak{g}$ 中。对所有 $i \in \mathbf{Z}$，以 $\mathfrak{g}_i$ 表示 ad $h$ 相应于特征值 $i$ 的特征子空间；我们有 $\mathfrak{g} = \bigoplus_{i \in \mathbf{Z}} \mathfrak{g}_i$，且 $\mathfrak{g}_i = 0$（当 $i$ 为奇数）。直和 $\mathfrak{b}$——诸 $\mathfrak{g}_i$（$i \geq 0$）之和——是 $\mathfrak{g}$ 的 Borel 子代数，而 $\mathfrak{g}_0$ 是嘉当子代数。

**a)** 证明对所有 $z \in \mathfrak{b}$，$y + z$ 在 $\mathfrak{g}$ 中的交换子的维数为 $l = \operatorname{rk}(\mathfrak{g})$。

**b)** 令 I 为 $\mathfrak{g}$ 上的不变多项式函数代数，$\mathrm{P}_1, \ldots, \mathrm{P}_l$ 为生成 I 的 I 中齐次元素；置 $\deg(\mathrm{P}_i) = k_i = m_i + 1$。证明 $\mathfrak{c}$（$x$ 在 $\mathfrak{g}$ 中的交换子）具有基 $x_1, \ldots, x_l$，其中 $x_i \in \mathfrak{g}_{2m_i}$（参见习题11）。

**c)** 令 $i \in \{1, l\}$，并令 $J_i$（分别地 $K_i$）为由 $j \in (1, l)$（满足 $m_j = m_i$（分别地 $m_j < m_i$））组成的集合。令 $f_i \in k[X_1, \ldots, X_l]$ 为使得

$$
f _ {i} \left(a _ {1}, \dots , a _ {l}\right) = \mathrm{P} _ {i} \left(y + \sum_ {j = 1} ^ {j = l} a _ {j} x _ {j}\right) \quad \text { for } \left(a _ {j}\right) \in k ^ {l}.
$$

证明 $f_{i}$ 是线性型 $\mathrm{L}_i$（关于诸 $\mathrm{X}_j$，$j \in \mathrm{J}_i$）与一个多项式（关于诸 $\mathrm{X}_j$，$j \in \mathrm{K}_i$）之和。（若 $t \in k^*$，则 $\mathfrak{g}$ 上等于 $t^i$（在 $\mathfrak{g}_i$ 上）的自同构属于 $\operatorname{Aut}_0(\mathfrak{g})$，它把 $y$ 变为 $t^{-2}y$，把 $x_j$ 变为 $t^{2m_j}x_j$。利用 $\mathrm{P}_i$ 在该自同构下的不变性。）

$d)$ 令 $\mathrm{P}$ 为从 $\mathfrak{g}$ 到 $k^l$ 的、由诸 $\mathrm{P}_i$ 定义的映射。若 $z \in \mathfrak{g}$，以 $\mathrm{D}_z\mathrm{P} : \mathfrak{g} \to k^l$ 表示 $\mathrm{P}$ 在 $z$ 处的切线性映射（第VII章附录I第2节）。

证明 $\mathfrak{c}\cap\operatorname{Im}\operatorname{ad}(y-x)=0$（相对于由所给 $sl_{2}$ 三元组生成的子代数，把 g 分解为单子模的直和）。由此推出 $D_{y-x}P$ 在 c 上的限制是从 c 到 $k^{l}$ 的同构（利用前一习题及§8的习题18 a)）。利用这一结果证明，c) 中定义的线性型 $L_{i}$ 的行列式 $\neq0$，并由此推出下列结果：

$d_{1})$ 多项式 $f_{1},\ldots ,f_{l}$ 代数无关，且生成 $k[\mathrm{X}_1,\dots ,\mathrm{X}_l]$；

$d_{2})$ 映射 $z \mapsto \mathrm{P}(y + z)$（从 $\mathfrak{c}$ 到 $k^{l}$）是双射多项式映射，且其逆映射也是多项式映射；

$d_{3})$ 对所有 $z\in y + \mathfrak{c}$，线性映射 $\mathrm{D}_z\mathrm{P}|\mathfrak{c}$ 的秩为 $l$。

特别地，映射 $\mathrm{P}:\mathfrak{g}\to k^l$ 是满射。

**e)** 若 $k$ 代数闭，则 $\mathfrak{g}$ 中每个交换子维数为 $l$ 的元素都经 $\mathrm{Aut}_0(\mathfrak{g})$ 共轭于 $y + \mathfrak{c}$ 的唯一元素。

$f$ ) 给出一个没有主 $\mathfrak{sl}_2$ 三元组且映射 $\mathrm{P}$ 非满射的单李代数的例子（取 $k = \mathbf{R}$ 及 $l = 1$）。

## 解答

记 $\ell=\operatorname{rk}\mathfrak g$，并令 $a_t$ 在 $\mathfrak g_j$ 上为乘 $t^j$（$t\in k^\times$）。加权规则使它为自同构。把 $\mathfrak g_0$ 扩到代数闭包就得到分裂 Cartan；其根格特征 $\alpha\mapsto t^{\alpha(h)}$ 正给出 $a_t$ 的扩域。故 $a_t$ 几何上为内自同构，即属于 $\operatorname{Aut}_0(\mathfrak g)$。

**(a)** 对任意 $z=\sum_{j\ge0}z_j\in\mathfrak b$，多项式曲线
$$
t^2a_t(y+z)=y+\sum_{j\ge0}t^{j+2}z_j
$$
在 $t=0$ 的值是 $y$。非零参数时，中心化子维数与 $y+z$ 的相同，因为非零倍和自同构都不改变它。中心化子维数在特化时只能增大（由矩阵子式），所以 $\dim Z_{\mathfrak g}(y+z)\le\dim Z_{\mathfrak g}(y)=\ell$，后者由主三元组或第 11 题得到。而任意元素的中心化子维数至少为秩（第 9 题），故相等。

**(b)** 根据第 11 题，$\mathfrak g$ 作为三元组的模是各 $V(2m_i)$ 之和。每个分量上 $x$ 的核是最高权线，恰在 $\mathfrak g_{2m_i}$ 中。为这些线分别取非零向量，就得到所需基 $x_1,\ldots,x_\ell$。

**(c)** 注意到 $a_t(y)=t^{-2}y,\ a_t(x_j)=t^{2m_j}x_j$。利用 $\mathrm P_i$ 的不变性与其次性，得到
$$
f_i(t^{2(m_1+1)}X_1,\ldots,t^{2(m_\ell+1)}X_\ell)
=t^{2k_i}f_i(X_1,\ldots,X_\ell).
$$
因为 $k$ 无限，每个出现单项式的加权次数（给 $X_j$ 权 $m_j+1$）都等于 $k_i=m_i+1$。所以权较大的变量不可能出现，权等于 $k_i$ 的变量只能独占一个一次单项，其余仅含较小权变量，即所需形式。

**(d)** 在每个简单分量 $V(2m)$ 上，用二变量齐次多项式模型 $S^{2m}(ku+kv)$。标准 $x=E_{12}$ 的最高线是 $ku^{2m}$，而 $y-x=-(E_{21}+E_{12})$ 在二维底模上的两个本征向量为 $u+v,u-v$，本征值相反。在对称幂中，零权线由 $(u+v)^m(u-v)^m$ 张成，并且 $u^{2m}$ 沿该线的分量系数为 $2^{-2m}\binom{2m}{m}\ne0$，这是展开 $u=((u+v)+(u-v))/2$ 得到的。因为 $y-x$ 半单，其像是所有非零本征空间之和，所以最高线与其像交零。逐简单分量作直和即得 $\mathfrak c\cap\operatorname{Im}\operatorname{ad}(y-x)=0$。

由第 16 题，$x-y$ 与正则半单的 $h$ 共轭，所以 $y-x$ 也是正则半单。§8 第 18 题（a）说明在此点 $D\mathrm P$ 的核是 $\operatorname{Im}\operatorname{ad}(y-x)$，秩为 $\ell$。由刚证的交零条件及 $\dim\mathfrak c=\ell$，限制到 $\mathfrak c$ 是同构。由于 $y-x\in y+\mathfrak c$，这就是说 $f=(f_i)_i$ 的 Jacobian 在对应点可逆。按 $m_i$ 非降排列，（c）使其 Jacobian 为按同权分块的下三角矩阵，对角块就是 $L_i$ 的系数矩阵，且恒定。因此每个这样的块可逆。

于是可按权从低到高解 $f_i(X)=Y_i$：低权已解后，在当前权上用该可逆矩阵一次解出全部变量，其右端只含 $Y$ 和已求得的低权变量的多项式。这构成多项式逆，所以 $f_i$ 代数无关且生成整个多项式环，$z\mapsto\mathrm P(y+z)$ 是双射多项式且逆多项式。这也由三角 Jacobian 说明每一点的限制微分秩为 $\ell$。故 d1）、d2）、d3）均成立，并且 $\mathrm P$ 满射。

**(e)** 设底域代数闭，给定中心化子维数为 $\ell$ 的 $u$。由（d），有且只有一个 $v\in y+\mathfrak c$ 使 $\mathrm P(v)=\mathrm P(u)$，且由（a），$v$ 同样有最小中心化子维数。齐次生成元相同即全部不变式相同，故按第 12 题（f）的唯一正则轨道结论，两者内共轭。在代数闭域上 $\operatorname{Aut}_e=\operatorname{Aut}_0$，故得到指定群下的存在及唯一性。

**(f)** 取 $\mathfrak{so}_3(\mathbb R)$。它是秩一实单代数，而且每个伴随算子关于负 Killing 型斜对称，故没有非零幂零元，更没有主三元组。唯一的基本齐次不变元可取 $x\mapsto B(x,x)$，即 Killing 二次型（其次数为 $2$，且不变式环为单生成）。该型负定，故 $\mathrm P$ 的像只是一条半轴，不能满射到 $\mathbb R$。

---
