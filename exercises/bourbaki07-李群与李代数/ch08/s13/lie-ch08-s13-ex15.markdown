## 题面

**第 15 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 V 为有限维 $\geq 2$ 的向量空间，g 为 End(V) 的李子代数，$\theta$ 为 g 的元素。我们作如下假设：

**(i)** V 是半单 g-模；

**(ii)** $\theta$ 的秩为 1（即 $\dim \operatorname{Im}(\theta) = 1$）；

**(iii)** 直线 $\operatorname{Im}(\theta)$ 生成 U(g)-模 V。

**a)** 证明这些假设成立（对适当选取的 $\theta$）：当 $\mathfrak{g} = \mathfrak{sl}(V)$、当 $\mathfrak{g} = \mathfrak{gl}(V)$，或当 V 上存在非退化交错双线性形式 $\varPsi$ 使得 $\mathfrak{g} = \mathfrak{sp}(\varPsi)$ 或 $\mathfrak{g} = k.1 \oplus \mathfrak{sp}(\varPsi)$ 时。在每种情形，都可取 $\theta$ 为幂零元；仅在第二种情形（且仅在该情形）可取 $\theta$ 为半单元。

**b)** 我们将证明上述四种情形是仅有的可能情形。立即可化为 k 代数闭的情形。证明此时 V 是单 g-模，且 $g = c \oplus s$，其中 s 半单，c = 0 或 c = k.1；证明 V 不同构于维数 $\geq 2$ 的 g-模的张量积；由此推出 s 是单的。

**c)** 取定 $\mathfrak{h}$ 为 $\mathfrak{s}$ 的一个嘉当子代数，以及 $\mathrm{R}(\mathfrak{s},\mathfrak{h})$ 的基 B。令 $\lambda$ 为 $\mathfrak{s}$-模 V 的（关于 B 的）最高权，并令 $e$ 为 V 中权为 $\lambda$ 的非零元素。对偶模 $\mathrm{V}^*$ 的最高权是 $\lambda^{*} = -w_{0}\lambda$（§7 第5节）；令 $e^*$ 为 $\mathrm{V}^*$ 中权为 $\lambda^*$ 的非零元素。按惯例把 $\mathrm{V} \otimes \mathrm{V}^*$ 与 $\operatorname{End}(\mathrm{V})$ 等同起来。证明存在 $x \in \mathrm{V}, y \in \mathrm{V}^*$，使得 $x \otimes y \in \mathfrak{g}$ 且 $\langle x, e^* \rangle \neq 0, \langle e, y \rangle \neq 0$（取 $\theta$ 在 $e^n$ 下的共轭，其中 $n$ 是 $\mathfrak{g}$ 的一个适当的幂零元）。利用 $\mathfrak{g}$ 是 $\mathfrak{h}$-子模（$\mathrm{V} \otimes \mathrm{V}^*$ 中的）这一事实，推出 $\mathfrak{g}$ 含有 $e \otimes e^*$。由此推出 $\lambda + \lambda^{*} = \tilde{\alpha}$，其中 $\tilde{\alpha}$ 是 $\mathfrak{s}$ 的最高根。

$d$ ) 证明 $\mathfrak{s}$ 不是 $\mathrm{B}_l$ 型（$l\geq 2$）、$\mathrm{D}_l$ 型（$l\geq 4$）、$\mathrm{E}_6,\mathrm{E}_7,\mathrm{E}_8,\mathrm{F}_4,\mathrm{G}_2$ 型（因为由第VI章的表，$\tilde{\alpha}$ 将是基本权，从而不可能具有上面 $\lambda +\lambda^{*}$ 的形式）。由此推出 $\mathfrak{s}$ 是 $\mathrm{A}_l$ 型或 $\mathrm{C}_l$ 型，并且在第一种情形 $\lambda = \varpi_1$ 或 $\varpi_1 = \varpi_1^*$，在第二种情形 $\tilde{\alpha} = 2\varpi_1 = \varpi_1 + \varpi_1^*$；由于 $\mathfrak{c} = 0$ 或 $k.1$，这确实给出 $a)^{21}$ 中的四种可能。

## 解答

**a)** 在 $\mathfrak{sl}(V)$ 和 $\mathfrak{gl}(V)$ 取 $a\otimes\ell$，其中 $a\ne0,\ell\ne0,\ell(a)=0$；在辛例取 $\ell=\Psi(a,\cdot)$。自然模简单，故像生成。对 $\mathfrak{gl}(V)$ 也可取秩一投影。半单秩一算子的迹须非零，故在两个迹零代数中不可能。在 $kI+\mathfrak{sp}$ 中若 $\dim V>2$，非零标量部分会使算子与其辛伴随之和满秩，但该和的秩至多二，故仍不可能。维数二时 $kI+\mathfrak{sp}=\mathfrak{gl}(V)$，已是第二种代数。

**b)** 把半单 $V$ 分解为简单直和。$\theta$ 在每个因子上分别作用；总秩一使它仅作用在一个因子上，故像的循环性迫使全模就是该因子。扩域仍保留半单性和像生成性，故这个论证也可在代数闭包上用。忠实不可约线性 Lie 代数在代数闭域上约化，中心由 Schur 引理为零或标量，故 $\mathfrak g=\mathfrak c\oplus\mathfrak s$。若 $V=U\otimes W$ 且两维数大于一，则秩一 $\theta$ 的作用为 $A\otimes I+I\otimes B$。若 $A$ 非标量，取 $u$ 和 $\ell$ 使 $\ell(u)=0,\ell(Au)\ne0$，在 $u\otimes W$ 上投影到 $W$ 得满秩，矛盾。交换两因子同理得 $B$ 标量，而非零标量的秩不能为一。因此无这种分解，半单部分的简单直因子分解及其表示的外张量积结构说明 $\mathfrak s$ 必简单。

**c)** 写 $\theta=x_0\otimes y_0$。内群的根指数在两个简单模上的各轨道张成整个模。因此 $\langle gx_0,e^*\rangle$ 和 $\langle e,gy_0\rangle$ 可各自非零。将两次所用的根指数参数字接起来，各系数成为一个非零多项式，两者可同时非零。这个 $g$ 的共轭仍把 $\theta$ 保持在 $\mathfrak g$ 中。其在最高权 $\lambda+\lambda^*$ 上的分量是非零的 $e\otimes e^*$，因此该张量属于 $\mathfrak g$。它被正根算子杀掉，且权非零，于是在 $\mathfrak c\oplus\mathfrak s$ 中只能是伴随模的最高根权。

**d)** 对 $B_l$（$l\ge3$）、$D_l$（$l\ge4$）、$E_6,E_7,E_8,F_4,G_2$，最高根是基本权，不能分成两个非零占优权。$B_2=C_2$ 的最高根是两倍的旋量基本权，应归入 $C_2$，所以题面的 $B_2$ 须按同构处理。对 $A_l$，最高根为 $\varpi_1+\varpi_l$（$A_1$ 时两项相同），故取标准模或其对偶。对 $C_l$，最高根为 $2\varpi_1$，只能取标准辛模。由中心的两种可能得四个代数。最后在原基域上，标准或对偶 $A$ 型的像已按维数等于 $\mathfrak{sl}(V)$。$C$ 型在扩域后保有一条唯一的交替型线；不变型空间由线性方程定义，降到 $k$ 后仍一维，且非零型非退化。按维数即为该型的辛代数，再加所选的标量中心。

---
