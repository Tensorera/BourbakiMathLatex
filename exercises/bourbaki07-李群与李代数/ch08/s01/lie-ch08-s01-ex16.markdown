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

---
