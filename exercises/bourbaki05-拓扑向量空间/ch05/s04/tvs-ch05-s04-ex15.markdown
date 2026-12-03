## 题面

设 $\mathbf{E}$ 是一个复希尔伯特空间；令 $\mathcal{B} = \mathcal{L}(\mathbf{E})$ 表示 $\mathbf{E}$ 的连续自同态组成的代数，赋以通常的范数 $\| T\| = \sup_{\| x\| \leqslant 1}\| T.x\|$。对 E 的每对点 $x, y$，令 $\omega_{x,y}$ 表示连续线性型 $T \mapsto \langle x|T.y \rangle$（$\mathcal{B}$ 上的），并令 $\mathcal{B}_{\circ}$ 为强对偶 $\mathcal{B}'$（Banach 空间 $\mathcal{B}$ 的）中由诸 $\omega_{x,y}$ 生成的闭子空间。a) 证明：把每个 $T \in \mathcal{B}$ 对应到线性型 $\omega \mapsto \langle \omega, T \rangle$（$\mathcal{B}_{\circ}$ 上的）的线性映射，是从 $\mathcal{B}$ 到 $\mathcal{B}_{\circ}$ 的强对偶上的一个等距；换句话说，$\mathcal{B}_{\circ}$ 是 $\mathcal{B}$ 的一个预对偶（IV, p. 56, exerc. 23）。

拓扑 $\sigma (\mathcal{B},\mathcal{B}_{\circ})$（$\mathcal{B}$ 上的）称为超弱拓扑。

**b)** 对每个元素 $T$（$\mathcal{L}^1(\mathrm{E})$ 中的），我们定义一个线性型 $\phi_T$（$\mathcal{B}$ 上的），所用公式为 $\phi_T(S) = \operatorname{Tr}(ST)$（对每个算子 $S \in \mathcal{B}$）。证明 $\phi_T$ 连续，且映射 $T \mapsto \phi_T$ 是从 Banach 空间 $\mathcal{L}^1(\mathrm{E})$（exerc. 14, e)）到 Banach 空间 $\mathcal{B}_{\circ}$ 上的一个等距（先考虑 $T$ 为有限秩的情形）。

**c)** 令 $\mathcal{B}_{\circ \circ}$ 为 $\mathcal{B}_{\circ}$ 中由诸 $\omega_{x,y}$ 生成的向量子空间（于是 $\mathcal{B}_{\circ} = \overline{\mathcal{B}}_{\circ \circ}$）。证明 $\mathcal{B}_{\circ \circ}$ 是桶型的（注意 $\mathcal{B}$ 的一个子集若对 $\sigma (\mathcal{B},\mathcal{B}_{\circ \circ})$ 有界，则对范数拓扑有界）。

**d)** 令 $F_{n}$ 为 $\mathcal{B}_{\circ \circ}$ 的一个子空间，它是 E 的秩 $\leqslant n$ 的自同态组成的集在 b) 中定义的等距下的像。证明 $F_{n}$ 在 $\mathcal{B}_{\circ \circ}$ 中无处稠密，并由此推出 $\mathcal{B}_{\circ \circ}$ 不是 Baire 空间。

## 解答

---
