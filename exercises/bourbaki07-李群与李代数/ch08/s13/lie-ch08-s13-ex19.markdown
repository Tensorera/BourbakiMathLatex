## 题面

**第 19 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathrm{V}$ 为有限维向量空间，$\mathrm{E} = \mathrm{V} \oplus \mathrm{V}^*$。用下式定义 $\varPhi$（$\mathrm{E}$ 上的非退化双线性形式）：

$$
\Phi ((x, x ^ {*}), (y, y ^ {*})) = \langle x, y ^ {*} \rangle + \langle y, x ^ {*} \rangle .
$$

置 $N = \bigwedge(V)$，并置 $Q(x) = \frac{1}{2}\Phi(x, x)$（对 $x \in E$）。以 $\lambda : C(Q) \to \text{End}(N)$ 表示第2节.IV 中的旋量表示，按第2节引理1 定义 $f : \mathfrak{o}(\Phi) \to C^{+}(Q)$，并以 $\rho$ 表示线性表示 $\lambda \circ f$（代数 $\mathfrak{o}(\Phi)$ 在 N 上的）。

**a)** 对 $u$（$V$ 的任一自同态），用 $\tilde{u}$（$E$ 的自同态）与之对应，公式为 $\tilde{u}(x, x^{*}) = (u(x), -^{t}u(x^{*}))$。证明 $u \mapsto \tilde{u}$ 是从 $\mathfrak{gl}(V)$ 到 $\mathfrak{o}(\varPhi)$ 的李代数同态；此外，对 $u$（$\mathfrak{gl}(V)$ 中的），$\rho(\tilde{u})$ 是代数 $\bigwedge(V) = N$ 的唯一导子，它与 $u$（在 $V$ 上）一致。

**b)** 令 $\varPsi$ 为 V 上的非退化交错双线性形式，$\gamma: V \to V^{*}$ 为由 $\varPsi(x, y) = \langle x, \gamma(y) \rangle$（x, y 在 V 中）定义的同构。证明由下式定义的 E 的自同态 $\tilde{X}_{+}$ 与 $\tilde{X}_{-}$

$$
\tilde {X} _ {+} (x, x ^ {*}) = (\gamma^ {- 1} (x ^ {*}), 0), \quad \tilde {X} _ {-} (x, x ^ {*}) = (0, - \gamma (x))
$$

属于 $\mathfrak{o}(\varPhi)$。置 $\tilde{H} = (-1)^{\sim}$。证明 $(\tilde{H}, \tilde{X}_{+}, \tilde{X}_{-})$ 是一个 $\mathfrak{sl}_2$ 三元组（在李代数 $\mathfrak{o}(\varPhi)$ 中）。

**c)** 证明 $\rho$ 把自同态 $\tilde{H}, \tilde{X}_{+}, \tilde{X}_{-}$（$\mathfrak{o}(\Phi)$ 的）分别变为第3节.IV 中记作 $H, X_{+}$ 与 $X_{-}$ 的 N 的自同态。由此推出 $(H, X_{+}, X_{-})$ 是一个 $\mathfrak{sl}_{2}$ 三元组（在李代数 $\mathfrak{gl}(N)$ 中）。

## 解答

**a)** 在两块上计算，$u\mapsto\tilde u$ 保括号且满足正交斜条件。第二句须加标量修正。记 $D_u$ 为延拓 $u$ 的外代数导子。对基 $e_i$ 和对偶基 $e_i^*$，习题 18 的公式给
$$
\rho(\tilde u)=\sum_i L_{u e_i}\iota_{e_i^*}-\tfrac12\operatorname{Tr}(u)I
              =D_u-\tfrac12\operatorname{Tr}(u)I.
$$
这里 $L$ 为左外乘，$\iota$ 为收缩，等式用 $\iota_{e_i^*}L_v+L_v\iota_{e_i^*}=e_i^*(v)I$。例如 $u=I$ 时，算子在 $1$ 上为 $-\tfrac12\dim V$，而导子在 $1$ 上为零。

**b)** $\gamma$ 及 $\gamma^{-1}$ 都是斜对称的，故题中两个非对角块矩阵满足正交斜条件。按题写的符号实际给
$$
[\tilde H,\tilde X_+]=-2\tilde X_+,\quad
[\tilde H,\tilde X_-]=2\tilde X_-,\quad
[\tilde X_+,\tilde X_-]=\tilde H.
$$
交换两个算子并各取负后，$(\tilde H,-\tilde X_-,-\tilde X_+)$ 符合本章 $[X_+,X_-]=-H$ 的三元组约定。

**c)** 取辛基 $a_i,b_i$，$\Psi(a_i,b_i)=1$。由定义，$\gamma(a_i)=-b_i^*,\gamma(b_i)=a_i^*$。用习题 18(a)，$\tilde X_+=-\sum_i\theta(a_i\wedge b_i)$，$\tilde X_-=-\sum_i\theta(a_i^*\wedge b_i^*)$。因此前者的像是 $-L_\Gamma=-X_-$，后一像为 $-\sum_i\iota_{a_i^*}\iota_{b_i^*}=-X_+$，其中 $X_\pm$ 正是第 3 段 IV 的算子。由 a)，$\rho(\tilde H)$ 在 $r$ 次外幂上为 $\frac12\dim V-r$，即该段的 $H$。因此 b) 的修正三元组映到 $(H,X_+,X_-)$，并给出所需括号关系。

---
