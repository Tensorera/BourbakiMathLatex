## 题面

**第 22 题** ¶

设 A 为局部环，m 为其极大理想，E 为有限生成 A-模。

**(a)** 若 $r = \gamma(\mathrm{E})$ 是 $\mathbf{E}$ 的一个生成系的最小基数，则 $r$ 也是最小整数 $h$，使行列式理想 $\mathfrak{d}_h(\mathbf{E})$ 等于 $\mathbf{A}$，同时也是最小整数 $k$，使 $\bigwedge^{k+1} \mathbf{E} = 0$（注意 $r$ 是 $\mathbf{E}/\mathfrak{m}\mathbf{E}$ 在 $\mathbf{A}/\mathfrak{m}$ 上的秩）。

**(b)** 若记 $e(E) = \mathfrak{d}_{r-1}(E)$，证明 $\bigwedge^{r} E$ 同构于 $A / e(E)$。理想 $a$（在 $A$ 中）包含 $e(E)$ 的充分必要条件是 $E / aE$ 是自由 $(A / a)$ -模（归结为 $a = 0$ 的情形）。

**(c)** 若 $\mathfrak{e}(\mathbf{E})$ 是主理想 $A\alpha$，证明 E 包含一个同构于 $A/A\alpha$ 的直和项（把 E 写成 $A^{r}$ 对某个子模 R 的商，并注意 R 中有一个形如 $\alpha y$ 的元素，其中 y 是 $A^{r}$ 的某组基中的元素）。

**(d)** 设 $\mathfrak{b}_h^{\prime}(\mathbf{E})$ 为 $\bigwedge^{h+1}\mathbf{E}$ 的零化子（对 $0 \leqslant h \leqslant r - 1$）。证明下列条件等价：

$(\alpha)$ 诸理想 $\mathfrak{d}_h(\mathbf{E})$（$0 \leqslant h \leqslant r - 1$）是主理想。

(β) 诸理想 $\mathfrak{d}_h^\prime (\mathrm{E})$ $(0\leqslant h\leqslant r - 1)$ 是主理想。

$(\gamma)$ E 是 r 个同构于 A/A $\lambda_{h}$ 的模的直和，其中 $\lambda_{h+1}$ 整除 $\lambda_{h}$（对 $0 \leqslant h \leqslant r - 1$）。

而且，若这些条件成立，则 $\mathfrak{d}_h'(\mathrm{E}) = \mathrm{A}\lambda_h$（对 $0 \leqslant h \leqslant r - 1$），且 $\mathfrak{d}_h(\mathrm{E}) = \lambda_h\lambda_{h+1} \ldots \lambda_{r-1}\mathrm{A}$（对 $0 \leqslant h \leqslant r - 1$）。（对 $r$ 作归纳，并利用 (c)。）

**(e)** 再设 A 是整环。证明：若 p 是 A 的素理想，使 E/pE 是自由 (A/p)-模且 $E_{p}$ 是自由 $A_{p}$ -模，则 E 是自由 A-模（利用 (b) 证明 $\gamma(E_{p}) = \gamma(E)$ 且 $e(E_{p}) = e(E)$）。

## 解答

**(a)** 令 $\kappa=A/\mathfrak m$。Nakayama 引理给出 $r=\dim_\kappa E/\mathfrak mE$。取最小自由呈示 $A^r\to E$，其关系模 $R$ 包含于 $\mathfrak m A^r$。故 $k<r$ 时 $d_k(E)$ 的生成子式全在 $\mathfrak m$ 中，而 $d_r(E)=A$。又 $\bigwedge^{r+1}E=0$，而 $0\le j\le r$ 时 $\bigwedge^j E\otimes\kappa\simeq\bigwedge^j_\kappa\kappa^r\ne0$，得到另一个最小性。

**(b)** $r>0$ 时，$\bigwedge^r E$ 是 $\bigwedge^r A^r\simeq A$ 模去 $R\wedge\bigwedge^{r-1}A^r$ 的商。后者恰为所有关系坐标生成的理想 $d_{r-1}(E)$。因此 $\bigwedge^r E\simeq A/e(E)$。若 $\mathfrak a$ 是真理想，则 $E/\mathfrak a E$ 在局部环 $A/\mathfrak a$ 上仍最少需 $r$ 个生成元，其最小呈示的关系坐标理想是 $e(E)(A/\mathfrak a)$。它是自由模，当且仅当这个关系理想为零。这便是 $\mathfrak a\supseteq e(E)$。若 $\mathfrak a=A$，两边都成立。若 $r=0$，$E=0$，可统一令 $e(E)=\operatorname{Ann}\bigwedge^0 E=0$。

**(c)** 若 $\alpha=0$，关系模为零，故 $E$ 自由。若 $\alpha\ne0$，由坐标理想为 $(\alpha)$，每个关系向量都可写成 $\alpha y$。可选其中一个 $y$ 有单位坐标：否则关系坐标均属于 $\mathfrak m(\alpha)$，由 Nakayama 引理将有 $(\alpha)=0$，矛盾。因此 $y$ 可补成自由基。对这一基，任一关系向量的 $y$ 坐标是 $\alpha$ 的倍数，可以减去该倍数的 $y$ 而得到其余坐标方向的关系向量。故关系模沿 $Ay$ 与其补空间直和分解，前一分量为 $A\alpha y$，得到所需直和项。

**(d)** 按一般局部环的题面，$(\alpha)$ 推不出 $(\beta)$ 或 $(\gamma)$。取
$$
A=k[x,y,z]_{(x,y,z)}/(x^2),\qquad I=(xy,xz),\qquad
E=A/(x)\oplus A/I.
$$
这里 $r=2$，由习题 10(e) 得 $d_1(E)=(x)$、$d_0(E)=(x)I=0$，两者均主。但 $d'_0(E)=\operatorname{Ann}E=I$ 非主：$I/\mathfrak m I$ 以 $xy,xz$ 的像为基，维数二。

仍可证明 $(\beta)\Leftrightarrow(\gamma)$，以及 $(\gamma)\Rightarrow(\alpha)$。若满足 $(\gamma)$，其第 $h+1$ 外幂是各个 $h+1$ 元下标组合对应张量的直和。每个张量的零化理想是所选 $(\lambda_i)$ 的和，因这些理想全序，这个和等于所选最大下标对应的理想。再取所有这些和的交，得 $d'_h(E)=(\lambda_h)$。取呈示的对角子式又得 $d_h(E)=(\lambda_h\cdots\lambda_{r-1})$。

反向若满足 $(\beta)$，由 (b) 有 $e(E)=d'_{r-1}(E)$ 主生成，设为 $(\alpha_0)$。按 (c) 写 $E\simeq A/(\alpha_0)\oplus E'$，其中 $E'$ 的一个最小呈示的所有关系坐标都属于 $(\alpha_0)$。对 $0\le h<r-1$，有
$$
\bigwedge^{h+1}E\simeq\bigwedge^{h+1}E'\oplus
\bigl(A/(\alpha_0)\otimes_A\bigwedge^hE'\bigr).
$$
后一项是非零秩自由 $A/(\alpha_0)$ 模，因为 $E'/\alpha_0 E'$ 自由秩 $r-1$。前一项的零化理想包含于 $(\alpha_0)$，同样因为模 $(\alpha_0)$ 后为非零秩自由模。因此 $d'_h(E)=d'_h(E')$。对 $E'$ 归纳，且其各循环因子的零化理想都包含于 $(\alpha_0)$，得到 $(\gamma)$ 所需的整除顺序。

若再假设 $A$ 为整环，则 $(\alpha)$ 也足以推出 $(\gamma)$。由 (c) 同样分裂出 $A/(\alpha_0)$，$\alpha_0=0$ 时 $E$ 已自由。否则用习题 10(e) 的直和子式公式计算 $d_h(E)=\alpha_0 d_h(E')$ 对 $h<r-1$ 成立：较高一阶的 $E'$ 关系子式因展开且每个关系坐标在 $(\alpha_0)$ 中，已包含于该积。整环中乘以非零 $\alpha_0$ 可消去，故各 $d_h(E')$ 主生成。归纳完成。

**(e)** $E/\mathfrak p E$ 自由，其秩由模 $\mathfrak m$ 后可知为 $r$。进一步局部化到 $A_{\mathfrak p}$ 的剩余域，得 $\gamma(E_{\mathfrak p})=r$。于是 $e(E)A_{\mathfrak p}=e(E_{\mathfrak p})=0$，后一个等号来自 $E_{\mathfrak p}$ 自由。由于 $A$ 是整环，$e(E)=0$，由 (b) 知 $E$ 自由。

---
