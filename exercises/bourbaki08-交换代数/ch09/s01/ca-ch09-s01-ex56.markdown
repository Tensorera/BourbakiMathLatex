## 题面

**第 56 题**

设 G 是由一个元素 T 生成的自由幺半群，于是 $\mathrm{C}^{(\mathrm{G})}$ 等同于 C[T]。用 $C_{0}$ 表示模 $C{[}T{]}/T C{[}T{]}$。则 $[C_{0}]$ 是 $\mathrm{R}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 的一个幂等元。典范 $\lambda$-态射 $\mathrm{R}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}]) \rightarrow \mathrm{K}_{0}(\mathrm{C})$ 的核是由 $1 - [\mathrm{C}_{0}]$ 生成的理想。令

$$
\tilde {\mathrm{R}} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]) = \mathrm{R} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]) / [ \mathrm{C} _ {0} ]. \mathrm{R} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]).
$$

**a)** 证明 $[C_{0}].R_{C}(C[T])$ 是 $\lambda$-理想，从而 $\tilde{R}_{C}(C[T])$ 具有一个商准-$\lambda$-环。

**b)** 对每个 $\operatorname{Rep}_{\mathbf{C}}(\mathbf{C}[\mathbf{T}])$ 型的有限型模 E，用 $\mathbf{T}_{\mathbf{E}}$ 表示 E 中比为 T 的位似。我们有

以及

$$
\begin{array}{l} \overline {{\chi}} _ {\mathrm{E}} (\mathrm{T}) = \det _ {\mathrm{E} [ \mathrm{T} ]} (1 + \mathrm{T} _ {\mathrm{E}} \mathrm{T}) \in \Lambda (\mathrm{C}) \\ \chi_ {\mathrm{E}} (\mathrm{T}) = \det _ {\mathrm{E} [ \mathrm{T} ]} (\mathrm{T} - \mathrm{T} _ {\mathrm{E}}) \end{array}
$$

是 $T_{E}$ 的特征多项式（参见第 62 页习题 49）。证明 $[E] \mapsto \overline{\chi}_{E}(T)$ 定义了一个 $\lambda$-态射 $R_{C}(C[T]) \to \Lambda(C)$，它的核包含 $[C_{0}]$。通过过渡到商，我们得到 $\lambda$-态射

$$
\overline {{\chi}}: \tilde {\mathrm{R}} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]) \to \Lambda (\mathrm{C}).
$$

**c)** 用 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 表示 $\Lambda(\mathbf{C})$ 的由 $\Lambda(\mathbf{C})$ 中 T 的多项式元素所生成的子群。证明 $\overline{\chi}$ 的像是 $\Lambda_{\mathrm{rat}}(\mathbf{C})$。由此得出 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 是一个子 $\lambda$-环，包含在 $\Lambda(\mathbf{C})$ 中。

**d)** 对每个 $r \in \mathbf{Z}$，定义 $\sigma_r: \mathrm{C}[\mathrm{T}, \mathrm{T}^{-1}] \to \mathrm{C}[\mathrm{T}, \mathrm{T}^{-1}]$ 为 $(\sigma_r f)(\mathrm{T}) = \mathrm{T}^{r} f((-\mathrm{T})^{-1})$。我们有 $(\sigma_r(\sigma_s f))(\mathrm{T}) = (-1)^s \mathrm{T}^{r-s} f(\mathrm{T})$，特别地 $\sigma_r(\sigma_r f) = (-1)^r f$，以及 $(\sigma_r f).(\sigma_s g) = \sigma_{r+s}(f.g)$（$r, s$ 取遍 $\mathbf{Z}$，$f, g$ 取遍 $\mathrm{C}[\mathrm{T}, \mathrm{T}^{-1}]$）。若 $f$ 是 $T$ 的次数 $\leqslant r$（$r \geqslant 0$）的多项式，则 $\sigma_r f$ 也是。此外，若 $f \in \Lambda(\mathrm{C})$（即 $f(0) = 1$），则 $\sigma_r f$ 是次数为 $r$ 的首一多项式。若 E 是 C[T]-模，且是秩为 $r$ 的自由 C-模，则有 $\sigma_r(\overline{\chi}_{\mathrm{E}}(\mathrm{T})) = \chi_{\mathrm{E}}(\mathrm{T})$。e) 若 $f \in \Lambda(\mathrm{C})$ 是 $T$ 的次数 $\leqslant r$ 的多项式，令 $E_{r,f} = C[T]/\sigma_r f.C[T]$；它是秩为 $r$ 的自由 C-模。若 $f = 1$，我们有 $E_{r,1} = C[T]/T^{r}C[T]$。若 $g \in \Lambda(\mathrm{C})$ 是 $T$ 的次数 $\leqslant s$ 的多项式，则有 C[T]-模的一个正合列

$$
(*) \quad 0 \rightarrow \mathrm{E} _ {s, g} \rightarrow \mathrm{E} _ {r + s, f g} \rightarrow \mathrm{E} _ {r, f} \rightarrow 0
$$

（利用 $d$）。）证明 $\tau(f)$（$\mathrm{E}_{r,f}$ 在 $\tilde{\mathrm{R}}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 中的类）与 $r$（ $\geqslant \deg(f)$ ）无关。（事实上，$\sigma_{r+s}f = (\sigma_s1).(\sigma_rf) = \mathrm{T}^s.(\sigma_rf)$，而模 $\mathrm{C}[\mathrm{T}] / \mathrm{T}^s\mathrm{C}[\mathrm{T}]$ 在 $\tilde{\mathrm{R}}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 中的类为零。）证明：若 $g$ 是 $\Lambda(\mathrm{C})$ 中的多项式，则有 $\tau(fg) = \tau(f) + \tau(g)$。（再次利用正合列 (*)。）由此推出，$\tau$ 可扩张为群同态

$$
\tau : \Lambda_ {\mathrm{rat}} (\mathrm{C}) \rightarrow \tilde {\mathrm{R}} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]).
$$

**f)** 证明 $\overline{\chi} \circ \tau$ 是 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 的恒等映射（利用下述事实：若 $f \in \Lambda(\mathbf{C})$ 是次数 $\leqslant r$ 的多项式，则 $\mathrm{T}_{\mathrm{E}_r,f}$ 的特征多项式是 $\sigma_r f$。）

**g)** 证明 $\tilde{\mathrm{R}}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 的每个元素都是某个作为自由 C-模的 C[T]-模 E 的类。

$h$ ) 设 E 是 C[T]-模，用 $u\in \mathrm{End}_{\mathrm{C}}(\mathrm{E})$ 表示 E 中比为 T 的位似；令 $\overline{u} = \mathrm{Id}_{\mathrm{C[T]}}\otimes_{\mathrm{C}}u\in \mathrm{End}_{\mathrm{C[T]}}(\mathrm{E}[\mathrm{T}])$。我们有一个 C[T]-模的正合列

$$
0 \longrightarrow \mathrm{E} [ \mathrm{T} ] \xrightarrow {\mathrm{T} - \bar {u}} \mathrm{E} [ \mathrm{T} ] \longrightarrow \mathrm{E} \longrightarrow 0
$$

（A, III, 第 106 页）。设 E 是以 $(e_1, \ldots, e_r)$ 为基的自由 C-模。则 E[T] 是自由 C[T]-模，以 $(1 \otimes e_i)$ 为基。若 $u$ 在基 $(e_i)$ 下的矩阵是 $(a_{ij})$，则 T - $\overline{u}$ 在基 $(1 \otimes e_i)$ 下的矩阵是 $(\mathrm{T}\delta_{ij} - a_{ij})$。

**i)** 设 $f = (f_{ij})_{1 \leqslant i,j \leqslant r}$ 是系数在 C[T] 中的矩阵。则称 $f$ 为特殊矩阵，如果对所有 $i, j$（属于 $\{1, \dots, r\}$ 且 $i \neq j$），$f_{ii}$ 都是首一多项式且 $\deg(f_{ii}) > \deg(f_{ij})$。证明 $\det(f)$ 是首一多项式（次数为 $\deg(f_{11}) + \cdots + \deg(f_{rr})$），且 $f$ 定义了 C[T] $^r$ 的一个单射自同态。由 h) 推出：每个 C[T]-模，只要是秩为 $r$ 的自由 C-模，就同构于 C[T] $^r$ 的这样一个自同态的余核。

**j)** 设 f 是如 i) 中的特殊矩阵。置 $f = \begin{pmatrix} f_{11} & f_{+} \\ f_{-} & f' \end{pmatrix}$，其中 $f_{+}$，$f_{-}$，$f'$ 分别是 $(1, r - 1)$，$(r - 1, 1)$ 与 $(r - 1, r - 1)$ 型的矩阵。令

$$
g = \left( \begin{array}{c c} 1 & 0 \\ - f _ {-} & f _ {1 1} \mathrm{I} \end{array} \right) \quad \text {and} \quad h = g f = \left( \begin{array}{c c} f _ {1 1} & f _ {+} \\ 0 & \overline {{f}} \end{array} \right) \quad \text {where} \quad \overline {{f}} = f _ {1 1} f ^ {\prime} - f _ {-} f _ {+}.
$$

证明 h 是特殊矩阵。此外，把方阵与相应的自同态等同起来，就得到 C[T]-模的正合列

$$
0 \rightarrow \operatorname{Coker} (f) \rightarrow \operatorname{Coker} (h) \rightarrow \operatorname{Coker} (g) \rightarrow 0,
$$

（其中 Coker(g) 同构于 $\mathbf{C}[\mathbf{T}]^{r - 1} / f_{11}\mathbf{C}[\mathbf{T}]^{r - 1}$ ）以及

$$
0 \rightarrow \mathrm{C} [ \mathrm{T} ] / f _ {1 1} \mathrm{C} [ \mathrm{T} ] \rightarrow \operatorname{Coker} (h) \rightarrow \operatorname{Coker} (\bar {f}) \rightarrow 0.
$$

由此对 $r$ 作归纳推出：$\operatorname{Coker}(f)$ 是投射 C-模，且它在 $\mathbf{R}_{\mathrm{C}}(\mathbf{C}[\mathrm{T}])$ 中的类是 $\mathbf{Z}$-线性组合，其项形如 $[\mathbf{C}[\mathrm{T}] / p\mathbf{C}[\mathrm{T}]]$，其中 $p$ 是首一多项式。

$k$ ) 利用前面的 $f$、$g$、$i)$ 与 $j)$ 各款，证明 $\tau : \Lambda_{\mathrm{rat}}(\mathbf{C}) \to \tilde{\mathbf{R}}_{\mathrm{C}}(\mathbf{C}[\mathrm{T}])$ 是满射，从而 $\overline{\chi} : \tilde{\mathbf{R}}_{\mathrm{C}}(\mathbf{C}[\mathrm{T}]) \to \Lambda_{\mathrm{rat}}(\mathbf{C})$ 是同构。

**l)** 证明 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 在 $\mathbf{V}_n$ 与 $\mathbf{F}_n$ 之下稳定（对每个 $n \in \mathbf{J}$）。于是它们借助上述同构对应于 $\mathbf{V}_n$ 与 $\mathbf{F}_n$，即 $\tilde{\mathbf{R}}_{\mathbf{C}}(\mathbf{C}[\mathbf{T}])$ 的自同态。设 $\varphi_n$ 是 C[T] 到其自身的、把 T 映为 $\mathbf{T}^n$ 的 C-代数同态。证明 $\mathbf{V}_n$（相应地 $\mathbf{F}_n$）是通过过渡到商从自同态 $\varphi_n^*$（相应地 $(\varphi_n)_*$）导出的，这些自同态定义在 $\mathbf{R}_{\mathbf{C}}(\mathbf{C}[\mathbf{T}])$ 上。

## 解答

---
