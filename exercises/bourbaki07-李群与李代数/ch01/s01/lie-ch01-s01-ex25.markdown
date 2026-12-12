## 题面

**第 25 题**

在 $n$ 个变量上，域 $\mathbf{K}$，记为 $\mathbf{GL}(n, \mathbf{K})$（无混淆时），是维数为 $n^2$，其群律由 $f_{ij}(\mathbf{u}, \mathbf{v}) = -\delta_{ij} + \sum_{k=1}^{n} (\delta_{ik} + \mathrm{U}_{ik})(\delta_{kj} + \mathrm{V}_{kj})$（$\delta_{ij}$ 为克罗内克指标；一般定义中练习 24 的 $3n^2$ 个不定元在这里记为 $\mathrm{U}_{ij}, \mathrm{V}_{ij}, \mathrm{W}_{ij}$，两个指标从 1 变化到 $n$）。证明，若 $\mathrm{D}_{ij} = \partial/\partial \mathrm{U}_{ij}$，满足该条件的左不变导子 $\mathrm{X}_{ij}$ 满足 $\mathrm{X}_{ij}^{(e)} = \mathrm{D}_{ij}^{(e)}$ 由下式给出

$$
\mathrm{X} _ {i j} = (1 + \mathrm{U} _ {i i}) \mathrm{D} _ {i j} + \sum_ {k \neq i} \mathrm{U} _ {k i} \mathrm{D} _ {k j}.
$$

的李代数 $\mathbf{GL}(n,\mathbf{K})$ 被识别为 $\mathfrak{gl}(n,\mathbf{K})$，将 $X_{ij}$ 与规范基中的元素 $E_{ij}$（使用练习 24 的公式 (3)）。若 K 的特征为 p >，$X_{ii}^{p} = X_{ii}$，且 $X_{ij}^{p} = 0$ 当 $i \neq j$。

## 解答

写 $U=(U_{ij})$，给常矩阵 $B$ 定义导子 $X_B$ 为沿 $U+t(I+U)B$ 取关于 $t$ 的一次系数。因为 $I+f(U,V)=(I+U)(I+V)$，这是第 24 题（b）的 $T_B$。对于 $B=E_{ij}$，方向 $(I+U)E_{ij}$ 只在第 $j$ 列有分量，分量为 $\delta_{ki}+U_{ki}$，即题给公式。

在坐标矩阵 $I+U$ 上，
$$
[X_B,X_C](I+U)=(I+U)(BC-CB).
$$
导子由坐标值决定，所以 $B\mapsto X_B$ 是李同构。在特征 $p$ 时，$X_B^p$ 是导子，而且对坐标矩阵反复作用给 $X_B^p(I+U)=(I+U)B^p$。因此 $X_B^p=X_{B^p}$，代入基矩阵即得各指定等式。

---
