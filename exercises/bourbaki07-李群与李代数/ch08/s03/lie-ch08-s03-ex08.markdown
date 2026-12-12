## 题面

**第 8 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

选择 R 的一个基，因而得到一组正根 $R_{+}$。假设 R 不可约。令 $\tilde{\alpha}$ 为最高根，S 为与 $\tilde{\alpha}$ 正交的根的集合，且 $S_{+} = S \cap R_{+}$。

**a)** 令

$$
\mathfrak {g} ^ {\prime} = \mathfrak {g} ^ {\mathrm{S}} \oplus \mathfrak {h} _ {\mathrm{S}}, \quad \mathfrak {m} _ {+} = \sum_ {\alpha \in \mathrm{S} _ {+}} \mathfrak {g} ^ {\alpha}, \quad \mathfrak {m} _ {-} = \sum_ {\alpha \in \mathrm{S} _ {+}} \mathfrak {g} ^ {- \alpha}.
$$

则 $\mathfrak{g}'$ 是半单的且 $\mathfrak{g}' = \mathfrak{h}_{\mathrm{S}} \oplus \mathfrak{m}_{+} \oplus \mathfrak{m}_{-}$。

**b)** 置：

$$
\mathfrak {n} _ {+} = \sum_ {\alpha \in \mathrm{R} _ {+}} \mathfrak {g} ^ {\alpha}, \quad \mathfrak {p} = \sum_ {\alpha \in \mathrm{R} _ {+} - \mathrm{S} _ {+}} \mathfrak {g} ^ {\alpha}, \quad \mathfrak {p} _ {0} = \sum_ {\alpha \in \mathrm{R} _ {+} - \mathrm{S} _ {+} - \{\tilde {\alpha} \}} \mathfrak {g} ^ {\alpha}.
$$

则

$$
\mathfrak {n} _ {+} = \mathfrak {m} _ {+} \oplus \mathfrak {p}, \quad [ \mathfrak {m} _ {+}, \mathfrak {p} _ {0} ] \subset \mathfrak {p} _ {0}, \quad [ \mathfrak {n} _ {+}, \mathfrak {g} ^ {\tilde {\alpha}} ] = 0.
$$

特别地，$\mathfrak{p}$ 是 $\mathfrak{n}_{+}$ 的理想。

**c)** 对所有 $\alpha \in \mathrm{R}_{+} - \mathrm{S}_{+} - \{\tilde{\alpha}\}$，存在唯一的 $\alpha' \in \mathrm{R}_{+} - \mathrm{S}_{+} - \{\tilde{\alpha}\}$，使得 $\alpha + \alpha' = \tilde{\alpha}$。对所有 $\alpha \in \mathrm{R}_{+} - \mathrm{S}_{+} - \{\tilde{\alpha}\}$，可以选择非零元素 $X_{\alpha}$，它属于 $\mathfrak{g}^{\alpha}$，使得

$$
\begin{array}{r l} {[ X _ {\alpha}, X _ {\alpha^ {\prime}} ] = \pm X _ {\tilde {\alpha}}} & {\mathrm{if} \alpha \in \mathrm{R} _ {+} - \mathrm{S} _ {+} - \{\tilde {\alpha} \}} \\ {[ X _ {\alpha}, X _ {\beta} ] = 0} & {\mathrm{if} \alpha , \beta \in \mathrm{R} _ {+} - \mathrm{S} _ {+}, \beta \neq \alpha^ {\prime}. ^ {1 1}} \end{array}
$$

**原书注 11** 本习题由 A. JOSEPH 提供给我们。

## 解答

令 $\theta=\widetilde\alpha$，按 $\beta(H_\theta)$ 分次。最高根为长根且主导，所以正根所得分次只有 $0,1,2$，得 $2$ 的只有 $\theta$（Cauchy–Schwarz 等号及既约性）。度零根恰为 $S$。

**a)** $S$ 在取负和成根的加法下封闭，且其余根张成 $\mathfrak h_S$。闭对称根子系的半单子代数是 $\mathfrak h_S+\mathfrak g^S$；其按正负根分解即为题给直和。

**b)** $\mathfrak m_+$、$\mathfrak p_0$ 与 $kX_\theta$ 分别是 $\mathfrak n_+$ 的度 $0,1,2$ 部分。括号保加法分次，且 $\theta$ 为最高根，所以与任一正根之和不是根；这给全部包含和 $\mathfrak p$ 的理想性。

**c)** 对度一正根 $\alpha$，反射 $s_\theta$ 送它到 $\alpha-\theta$，这是负根（否则 $\alpha>\theta$）。故 $\alpha'=\theta-\alpha$ 是度一正根，也是唯一可取者。两度一正根的和若为根，只可能是度二的 $\theta$，且相应括号非零。固定一个非零 $X_\theta$，对每对 $\{\alpha,\alpha'\}$ 任取一根向量并缩放另一根向量，使括号为 $X_\theta$，交换次序即得负号。没有自配对，因为既约根系中 $2\alpha$ 不是根。其他括号由分次或最高性而为零。

---
