## 题面

**第 16 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

设 g 是一个 3 维单李代数，且 $\Phi$ 是它的 Killing 型。记 $\mathfrak{o}(\Phi)$ 为 $\Phi$ 的正交代数，即由 $\mathfrak{gl}(\mathfrak{g})$ 中保持 $\Phi$ 不变的元素组成的子代数。

**a)** 证明 ad：$\mathfrak{g} \to \mathfrak{o}(\varPhi)$ 是一个同构。

**b)** 证明以下性质等价：

**(i)** $\mathfrak{g}$ 含有一个非零迷向向量（相对于 $\varPhi$）。

**(ii)** $\mathfrak{g}$ 含有一个非零幂零元。

**(iii)** g 同构于 s。

**c)** 证明存在一个扩域 $k_{1}$，其基域为 $k$，次数为 $\leq 2$，使得 $\mathfrak{g}_{(k_1)} = k_1 \otimes_k \mathfrak{g}$ 同构于 $\mathfrak{s}_{(k_1)}$。

**d)** 在向量空间 $\mathbf{A} = k\oplus \mathfrak{g}$ 上赋予唯一的代数结构，使 1 为单位元，并使得乘法 $\mathfrak{g}\times \mathfrak{g}\to \mathrm{A}$ 由公式给出

$$
x. y = \frac {1}{8} \Phi (x, y). 1 + \frac {1}{2} [ x, y ] \quad (x, y \in \mathfrak {g}).
$$

证明 A 是 k 上的四元数代数，而 g 是 A 中由迹为零的元素组成的李子代数（通过扩张基域归约到 g = s 的情形，并证明此时 A 可与矩阵代数 $\mathbf{M}_{2}(k)$ 认同）。

反之，若 D 是 k 上的四元数代数，则 D 中迹为零的元素构成一个 3 维单李代数，并且相应的代数 A 可与 D 认同。

**e)** 证明下列公式

$$
\begin{array}{c} \Phi (x, x) = - 8 \mathrm{Nrd} _ {\mathrm{A}} (x), \quad \Phi (x, y) = 4 \mathrm{Trd} _ {\mathrm{A}} (x y) \\ 2 [ x, [ y, z ] ] = \Phi (x, y) z - \Phi (x, z) y \qquad (x, y, z \in \mathfrak {g}). \end{array}
$$

$f$ ) 证明 $\varPhi$ 的判别式（相对于 $\mathfrak{g}$ 的任意基）具有 $-2\lambda^2$ 的形式，其中 $\lambda \in k^{*}$。

**g)** 设 n 是一个 $\geq 0$ 的整数。证明 g-模 $\mathbf{S}^{n}(\mathfrak{g})$ 有一个唯一的维数为 $2n + 1$ 的单子模，且此模是绝对单的（归约到 g = s 的情形，并利用习题 9）。

证明 g 只有在同构于 s（即~只有在 A 同构于 $\mathbf{M}_{2}(k)$）时才有维数为 2n 的绝对单模。（设 V 是这样的模。如果 $n \geq 2$，利用习题 6 c) 证明 g-模 $V \otimes g$ 有唯一的维数为 2n - 2 的绝对单子模。然后归约到 n = 1 的情形，这显然。）

## 解答

**a)** Killing 型不变，所以 $\operatorname{ad}\mathfrak g\subset\mathfrak o(\Phi)$，而单性给 $\operatorname{ad}$ 单射。$\Phi$ 非退化，三维正交代数的维数为 $3$（与交错双线性型空间同构），故为同构。

**b)** $\operatorname{ad}x$ 是三维斜自伴算子，有特征多项式 $T(T^2-\Phi(x,x)/2)$：由斜自伴知反号谱相同，二次系数用 $\operatorname{Tr}((\operatorname{ad}x)^2)=\Phi(x,x)$。因此 $\Phi(x,x)=0$ 当且仅当 $\operatorname{ad}x$ 幂零。若三维非退化型有非零迷向量，可取双曲对，把该型写为 $uv+a w^2$，$a\ne0$。整体缩放并改一个双曲坐标即可得到 $uv+w^2$。它的正交代数就是分裂 $\mathfrak{sl}_2$（用迹零二阶矩阵的 $-\det$ 型和 a)）。反向 $\mathfrak{sl}_2$ 含非零根幂零元，故等价。

**c)** 对角化 $\Phi$，取其中两个非零系数 $a,b$；加入 $\sqrt{-b/a}$，即可在这两坐标得到迷向量。扩域次数至多二，应用 b)。

**d)** 题式与单位唯一决定双线性乘法。到 c) 的分裂域，迹零二阶矩阵恒有
$$
xy+yx=\operatorname{tr}(xy)1,\qquad \Phi(x,y)=4\operatorname{tr}(xy).
$$
因此题中的乘积就是实际矩阵乘法，结合律及分裂同构可下降，故 $A$ 为四维中心单代数，即四元数代数。其约化迹在分裂后等于矩阵迹，故迹零部分正是 $\mathfrak g$。反向取四元数代数 $D$，过分裂域后其迹零 Lie 代数为 $\mathfrak{sl}_2$，所以原域上也单；同一对称积与括号公式给回 $D$。

**e)** 在分裂域中，$x^2=-\det(x)1$，并有上一小问的 Killing 迹式。由迹零矩阵的反交换式展开双重换位，
$$
[x,[y,z]]=2\bigl(\operatorname{tr}(xy)z-\operatorname{tr}(xz)y\bigr).
$$
代入 $4\operatorname{tr}=\Phi$ 得全部等式，由扩域忠实性回到 $k$。

**f)** 取四元数标准基 $i,j,ij$ 的纯部，$i^2=a,j^2=b,ij=-ji$，$a,b\ne0$。Killing 矩阵为 $\operatorname{diag}(8a,8b,-8ab)$，行列式为 $-2(16ab)^2$。任一基变换只乘非零平方。

**g)** 在 c) 的分裂域，习题 9 分解 $S^n$，各维数互异而绝对单。唯一的 $2n+1$ 维直和分量在扩域的 Galois 作用下稳定，故下降为 $k$ 上的子模。因分裂后仍单，绝对单性及唯一性均成立。若有 $2n$ 维绝对单模 $V$，分裂后为 $V(2n-1)$。当 $n\ge2$，Clebsch–Gordan 公式把 $V\otimes\mathfrak g$ 分为维数 $2n+2,2n,2n-2$ 三个不同的绝对单模；唯一的末分量下降，逐步归到二维。任何二维绝对单模的非零表示，由单性单射，且 $\mathfrak g$ 完美性使其像迹零；维数相等便为 $\mathfrak{sl}_2(k)$。反向分裂情形本有全部 $V(m)$。

---
