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

---
