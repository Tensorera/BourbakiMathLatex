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

---
