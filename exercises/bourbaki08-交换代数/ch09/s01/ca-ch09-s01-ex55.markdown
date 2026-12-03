## 题面

**第 55 题**

设 C 是环。设 G 是幺半群，$\mathbf{C}^{(\mathbf{G})}$ 是它在 C 上的代数。我们把 $\mathrm{Rep}_{\mathbf{C}}(\mathbf{C}^{(\mathbf{G})})$ 与 $\mathbf{R}_{\mathbf{C}}(\mathbf{C}^{(\mathbf{G})})$ 简记为 $\mathrm{Rep}_{\mathbf{C}}(\mathbf{G})$ 与 $\mathbf{R}_{\mathbf{C}}(\mathbf{G})$。若 $\alpha : \mathbf{G}' \to \mathbf{G}$ 是幺半群同态，我们也用 $\alpha$ 表示由它定义的 C-代数同态 $\mathbf{C}^{(\mathbf{G}')} \to \mathbf{C}^{(\mathbf{G})}$，并用 $\alpha_{*}: \mathbf{R}_{\mathbf{C}}(\mathbf{G}) \to \mathbf{R}_{\mathbf{C}}(\mathbf{G}')$ 表示相应的同态。

根据 A, VIII, § 10, n° 5，在 R $_{C}$ (G) 上存在一个（交换）环结构，使得

$$
[ \mathbf {E} ]. [ \mathbf {F} ] = [ \mathbf {E} \otimes_ {\mathrm{C}} \mathbf {F} ]
$$

其中 E 与 F 是 $\mathrm{Rep}_{\mathbb{C}}(\mathbf{G})$ 型的有限型模。这个乘法的单位元是模 $C_1$ 的类，即带有 G 的平凡作用的 C。

**a)** 环 $\mathbf{R}_{\mathrm{C}}(\mathbf{G})$ 具有唯一的准-$\lambda$-环结构，使得

$$
\lambda [ \mathrm{E} ] = \sum_ {n \geqslant 0} \left[ \Lambda ^ {n} (\mathrm{E}) \right] \mathbf {T} ^ {n}
$$

对每个 $\mathrm{Rep}_{\mathrm{C}}(\mathrm{G})$ 型的有限型模 E 成立。（首先注意 $\Lambda^{\mathrm{n}}(\mathrm{E})$ 仍是 $\mathrm{Rep}_{\mathrm{C}}(\mathrm{G})$ 型的有限型模。然后，设 F 是使 F 与 E/F 都是 $\mathrm{Rep}_{\mathrm{C}}(\mathrm{G})$ 型有限型模的子模，证明

$$
\left[ \Lambda ^ {n} (\mathrm{E}) \right] = \sum_ {p = 0} ^ {n} \left[ \Lambda ^ {p} (\mathrm{F}) \otimes_ {\mathrm{C}} \Lambda ^ {n - p} (\mathrm{E/F}) \right].
$$

在 $\mathbf{R}_{\mathbf{C}}(\mathbf{G})$ 中成立。）为此，用 $\mathbf{L}_p$ 表示 $\Lambda^p(\mathbf{F}) \otimes_{\mathbf{C}} \Lambda^{n-p}(\mathbf{E})$ 在乘法之下在 $\Lambda^n(\mathbf{E})$ 中的像。我们有 $\Lambda^n(\mathbf{E}) = \mathbf{L}_0 \supset \mathbf{L}_1 \supset \ldots \supset \mathbf{L}_n = \Lambda^n(\mathbf{F}) \supset \mathbf{L}_{n+1} = 0$，并且存在 $\mathbf{C}^{(\mathbf{G})}$-模的典范同构，把 $\mathbf{L}_p / \mathbf{L}_{p+1}$ 映到 $\Lambda^p(\mathbf{F}) \otimes \Lambda^{n-p}(\mathbf{E}/\mathbf{F})$ 上。

**b)** 对每个幺半群同态 $\alpha: \mathbf{G}' \to \mathbf{G}$，映射 $\alpha_*: \mathbf{R}_{\mathbf{C}}(\mathbf{G}) \to \mathbf{R}_{\mathbf{C}}(\mathbf{G}')$ 是 $\lambda$-态射。特别地，$\mathbf{K}_0(\mathbf{C})$ 是准-$\lambda$-环，且 $\varepsilon_*: \mathbf{R}_{\mathbf{C}}(\mathbf{G}) \to \mathbf{K}_0(\mathbf{C})$ 是 $\lambda$-态射。同态 $\mathbf{G} \to \{1\}$ 给出它的一个右逆。

**c)** 设 $\mathbf{G}$ 是幺半群，$\mathbf{R}$ 是一个集合。若函数 $f: \mathbf{G} \to \mathbf{R}$ 满足 $f(st) = f(ts)$（对任意 $s, t \in \mathbf{G}$），则称它为中心函数。用 FC(G, R) 表示这些函数所成的集合。若 R 是 $\lambda$-环，则 FC(G, R) 典范地带有 $\lambda$-环的结构，使得

$$
\begin{array}{r l} (f + f ^ {\prime}) (s) & = f (s) + f ^ {\prime} (s) \\ (f \cdot f ^ {\prime}) (s) & = f (s) \cdot f ^ {\prime} (s) \\ (\lambda_ {n} f) (s) & = \lambda_ {n} (f (s)) \end{array}
$$

其中 $f, f'$ 是 $\mathrm{FC}(\mathbf{G}, \mathbf{R})$ 中的任意元素，$s$ 属于 $\mathbf{G}$。这一构造特别适用于 $\mathbf{R} = \Lambda(\mathbf{C})$ 的情形。

**d)** 设 E 是 $\mathrm{Rep}_{\mathbb{C}}(\mathbf{G})$ 型的有限型模。对每个 $s \in \mathbf{G}$，用 $s_{\mathbb{E}}$ 表示 E 中比为 $s$ 的位似，并令

$$
\overline {{{{\chi}}}} _ {\mathrm{E}} (s) = \det _ {\mathrm{E} [ \mathrm{T} ]} (1 + s _ {\mathrm{E}} \mathrm{T}) \in \Lambda (\mathrm{C})
$$

（参见第 62 页习题 49）。证明

$$
\overline {{{{\chi}}}}: [ \mathrm{E} ] \mapsto \overline {{{{\chi}}}} _ {\mathrm{E}}
$$

定义了一个 λ-态射

$$
\overline {{{{\chi}}}}: \mathrm{R} _ {\mathrm{C}} (\mathrm{G}) \rightarrow \mathrm{FC} (\mathrm{G}, \Lambda (\mathrm{C})).
$$

**e)** 若 C 是域，则 $\overline{\chi}$ 是单射（A, VIII, § 10, n° 6，命题 10）。试在此情形推出 $R_{C}(G)$ 是 $\lambda$-环。

## 解答

---
