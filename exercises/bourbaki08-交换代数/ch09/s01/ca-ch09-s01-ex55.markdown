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

**a)** 外幂的 $G$ 作用由逐向量作用给出，且有限投射模的外幂仍有限投射（例如看作自由模相应外幂的直和因子）。在短正合列 $0\to F\to E\to Q\to0$ 上，题中 $L_p$ 为 $G$-稳定过滤。由楔积，有规范映射
$$
\Lambda^pF\otimes_C\Lambda^{n-p}Q\longrightarrow L_p/L_{p+1},
$$
在 $Q$ 中每个输入任意提升到 $E$，改变提升只多一个来自 $F$ 的因子，故模 $L_{p+1}$ 不变。取底层 $C$-模分裂 $E=F\oplus Q$ 并展开外幂，逐项验证该映射是同构；其定义已是 $G$-等变。各过滤商有限投射，逐次使 $L_p$ 亦有限投射，故在表示 Grothendieck 群的加法关系中得到所写等式。对每个正合关系，此式恰说明 $\lambda(E)=\lambda(F)\lambda(Q)$（普通级数乘法）。所以映射下降到加法群，常数项为 $1$，一次系数为类本身，从而给预 $\lambda$-结构。各表示类加法生成，故唯一。

**b)** 限制 $G$ 的作用与对角张量、各外幂及平凡表示相容，故 $\alpha_*$ 是保单位的环同态和 $\lambda$-态射。沿 $\{1\}\to G$ 忘记作用，沿 $G\to\{1\}$ 加上平凡作用，复合是恒等，给所称右逆。

**c)** $f(st)=f(ts)$ 的条件对逐点运算封闭且含单位。逐点应用习题 46(e) 的恒等式，得到规范的 $\lambda$ 结构。

**d)** $\det(1+xyT)=\det(1+yxT)$ 对有限投射模的两个自同态成立：化为自由模后，可由分块矩阵 $\begin{pmatrix}1&x\\-yT&1\end{pmatrix}$ 对两个单位对角块分别消元。取 $x=s_E,y=t_E$，得特征级数函数是中心的。短正合列中的子模在作用下稳定且底层为直和因子，习题 49(b) 使其特征级数在普通乘法下相乘，即在 $\Lambda(C)$ 的加法下相加。张量与外幂分别由习题 49(g)、(e) 保 $*$ 与各 $\lambda_n$，且平凡秩一的像是 $1+T$。因此得到题给的 $\lambda$-态射。

**e)** 当 $C$ 是域，题引的特征级数分离表示 Grothendieck 类定理给单射。靶是 $\lambda$-环，由习题 46(f) 得其单射的预 $\lambda$-源也为 $\lambda$-环。

---
