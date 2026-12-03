## 题面

设 U 是 C 的一个连通开子集。我们用 $\mathcal{H}(\mathrm{U})$ 表示 U 上的赋有紧收敛拓扑的全纯函数空间（EVT III, p. 10, 例 $d$）。

**a)** 设 $a \in \mathcal{H}(U)$ 。乘以 a 是 $\mathcal{H}(U)$ 的一个弗雷德霍姆自同态，当且仅当 a 的零点集是有限的。然后计算它的指标。

**b)** 设 $\mathcal{U} = (\mathrm{U}_{i})_{i \in \mathrm{I}}$ 是 U 的一个由非空连通开集组成的覆盖。我们令

$$
\begin{array}{l} \mathrm{I} _ {2} = \{(i, j) \in \mathrm{I} \times \mathrm{I} | \mathrm{U} _ {i} \cap \mathrm{U} _ {j} \neq \varnothing \}, \\ \mathrm{I} _ {3} = \{(i, j, k) \in \mathrm{I} \times \mathrm{I} \times \mathrm{I} | \mathrm{U} _ {i} \cap \mathrm{U} _ {j} \cap \mathrm{U} _ {k} \neq \varnothing \}. \end{array}
$$

我们考虑向量空间

$$
\begin{array}{l} \mathrm{Z} ^ {1} (\mathcal {U}; \mathbf {C}) = \{(c _ {i, j}) \in \mathbf {C} ^ {\mathrm{I} _ {2}} | c _ {i j} + c _ {j k} + c _ {k i} = 0 \text { for all } (i, j, k) \in \mathrm{I} _ {3} \} \\ \mathrm{B} ^ {1} (\mathcal {U}; \mathbf {C}) = \{(c _ {i, j}) \in \mathbf {C} ^ {\mathrm{I} _ {2}} | \text { there exists } c ^ {\prime} \in \mathbf {C} ^ {\mathrm{I}} \text { such that } \end{array}
$$

$$
c _ {i j} = c _ {i} ^ {\prime} - c _ {j} ^ {\prime} \text {   for all   } (i, j) \in \mathrm{I} _ {2} \}.
$$

我们有 $\mathrm{B}^1 (\mathcal{U};\mathbf{C})\subset \mathrm{Z}^1 (\mathcal{U};\mathbf{C})$ 。我们令

$$
\mathrm{H} ^ {1} (\mathcal {U}; \mathbf {C}) = \mathrm{Z} ^ {1} (\mathcal {U}; \mathbf {C}) / \mathrm{B} ^ {1} (\mathcal {U}; \mathbf {C}).
$$

设 $\mathcal{V}=(\mathrm{V}_{\alpha})_{\alpha\in\mathrm{A}}$ 是 U 的一个由非空连通开集组成且比 U 更细的覆盖，并设 $\varrho\colon A\to I$ 是一个映射，使得 $V_{\alpha}\subset U_{\varrho(\alpha)}$ 对所有 $\alpha\in A$ 成立。

映射 $(c_{ij})_{i,j} \mapsto (c_{\varrho(\alpha)\varrho(\beta)})_{\alpha,\beta}$ 诱导一个不依赖于 $\varrho$ 的选取的线性映射，从 $\mathrm{H}^1(\mathcal{U};\mathbf{C})$ 到 $\mathrm{H}^1(\mathcal{V};\mathbf{C})$ 。

我们用 $H^{1}(U; \mathbf{C})$ 表示当 U 取遍 U 的由非空连通开集组成的覆盖时所得到的赋有这些线性映射的向量空间 $H^{1}(\mathcal{U}; \mathbf{C})$ 的归纳极限。

**c)** 设 D 是 $\mathcal{H}(\mathrm{U})$ 的由 $Df = f'$ 定义的自同态。证明存在一个从 D 的余核到 $\mathrm{H}^1 (\mathrm{U};\mathbf{C})$ 上的向量空间同构。由此推出 D 是弗雷德霍姆自同态，当且仅当空间 $\mathrm{H}^1 (\mathrm{U};\mathbf{C})$ 是有限维的。然后计算 D 的指标。

## 解答

**(a)** 若 $a\ne0$，连通域上乘 $a$ 的核为零。其像恰由那些在每个零点 $z$ 都至少以 $a$ 的重数 $m_z$ 消失的全纯函数组成，因为此时商 $f/a$ 的孤立奇点可去。像因而是若干连续导数取值泛函的共同核，闭。若零点有限，Hermite 插值表明这些 jet 条件相互独立，余维为 $\sum_z m_z$，故按本书 III.43 的约定（余核维数减核维数），指标为 $\sum_z m_z$。若零点无限，则任取有限多个零点，其取值条件独立，故余维无限。若 $a=0$，零点集为整个非空开集，且算子核无限维，也非 Fredholm。有限维核及闭有限维余核的情形为 Fredholm，因为 Fréchet 空间间可对相应商映射应用开映射定理。

**(b)** 差分族 $c_i'-c_j'$ 满足三重交条件，故 $\mathrm B^1\subset\mathrm Z^1$。细化保持两类数据。若细化同时由 $\varrho$ 和 $\sigma$ 实现，置 $d_\alpha=c_{\varrho(\alpha)\sigma(\alpha)}$。对相交的 $V_\alpha,V_\beta$，四个上层开集在共同点相交，运用三重交循环关系得
$$
c_{\varrho(\alpha)\varrho(\beta)}-c_{\sigma(\alpha)\sigma(\beta)}
=d_\alpha-d_\beta .
$$
故诱导映射相同。两个覆盖总可取各交集的连通分支作共同细化，所以所述归纳系统成立。

**(c)** 给 $h\in\mathcal H(U)$ 选由开圆盘组成的覆盖及各圆盘上的原函数 $H_i$。圆盘交集连通，所以 $c_{ij}=H_i-H_j$ 在交集上为常数，定义一阶类。改变原函数只加差分，改变覆盖在共同圆盘细化上相同。若有全局原函数，类为零。反之，类为零意味着在某细化上它为差分，故对局部原函数减去适当常数即可粘合为全局原函数。这给出从余核到所述归纳极限的单射。

为证满射，取任意循环族，并先细化到一个有从属单位分解 $(\chi_j)$ 的局部有限圆盘覆盖（原循环族按细化拉回）。在每个圆盘上令 $s_i=\sum_j\chi_j c_{ij}$，只在相交处取项。因单位分解的各支撑含于相应圆盘，$s_i$ 光滑，且 $s_i-s_j=c_{ij}$。于是 $\bar\partial s_i$ 粘合为 $U$ 上的光滑 $(0,1)$ 形式。平面域上的 $\bar\partial$ 方程可解：取 Runge 紧穷竭，分割右端为支撑在逐个紧环带的光滑函数，对每项作 Cauchy 核卷积。各项在较早的紧域上全纯；由 Runge 定理减去一个在 $U$ 上全纯的函数，把它在较早的紧集上的上确界压至 $2^{-j}$（在稍大的紧集上这样逼近亦控制各阶导数）。修正后的级数局部在所有导数下收敛，所得 $s$ 满足 $\bar\partial s=\bar\partial s_i$。所以 $s_i-s$ 是全纯函数，差恰为 $c_{ij}$。它们的导数粘合为所求 $h$。故余核同构成立。

最后，$\operatorname{im}D$ 是所有闭合分段光滑曲线的积分泛函的共同核：全部周期为零正是路径积分可定义全局原函数的条件。因此像闭，核为常数。由开映射定理与上述判据，Fredholm 性等价于 $\dim H^1(U;\mathbb C)<\infty$，此时指标为 $\dim H^1(U;\mathbb C)-1$。

---
