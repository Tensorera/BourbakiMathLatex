## 题面

¶ 设 A 为交换环，E、F 为两个 A-代数，M 为左 E-模，N 为左 F-模，G 为代数 $\mathbf{G} = \mathbf{E} \otimes_{\mathbf{A}} \mathbf{F}$ 。对每一对有序的自同态 $u \in \operatorname{End}_{\mathbf{E}}(\mathbf{M})$ , $v \in \operatorname{End}_{\mathbf{F}}(\mathbf{N})$ ，存在唯一的 G-自同态 $w$ （定义在 $\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N}$ 上），使得 $w(x \otimes y) = u(x) \otimes v(y)$ 对所有 $x \in \mathbf{M}$ , $y \in \mathbf{N}$ 成立，并且我们可写 $w = \phi(u \otimes v)$，其中 $\phi$ 是从 $\operatorname{End}_{\mathbf{E}}(\mathbf{M}) \otimes_{\mathbf{A}} \operatorname{End}_{\mathbf{F}}(\mathbf{N})$ 到 $\operatorname{End}_{\mathbf{G}}(\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N})$ 中的 A-线性映射（称为典范映射）。以下设 A 为一个域。

(a) 证明典范映射 $\phi$ 是单射（考虑元素 $z = \sum_{i} u_{i} \otimes v_{i}$ ，其中 $v_{i} \in \operatorname{End}_{\mathbf{F}}(\mathbf{N})$ 在 A 上线性无关，并写出 $(\phi(z))(x_{\alpha} \otimes y) = 0$ ，其中 $x_{\alpha}$ 取遍 M 在 A 上的一个基的元素，而 $y \in \mathbf{N}$ 任意）。

(b) 假设 $\mathbf{M}$ 是有限生成的自由 E-模。证明在下列每种情形映射 $\phi$ 都是双射：（1）E 在域 A 上是有限秩的；（2）N 是有限生成的 F-模。

(c) 假设 $\mathbf{M}$ 是自由 E-模，且存在 $y \in \mathbf{N}$ 与自同态的无限序列 $(v_n)$ （诸自同态定义在 F-模 $\mathbf{N}$ 上），使得 $\mathbf{N}$ 的由诸 $v_n(y)$ 生成的（A 上的）向量子空间在 A 上具有无限秩。证明：若映射 $\phi$ 是双射，则 $\mathbf{M}$ 在 $\mathbf{E}$ 上的每个基都必然是有限的。

(d) 仍设 $\mathbf{M}$ 是自由 E-模。证明：G-模 $\mathbf{M} \otimes_{\mathbf{A}} \mathbf{N}$ 是忠实的，当且仅当 F-模 $\mathbf{N}$ 是忠实的（考虑 $\mathbf{E}$ 在 $\mathbf{A}$ 上的一个基）.

## 解答

给定 $u,v$，其张量 $u\otimes v$ 在底 $A$-模上由张量积的泛性质给出；对 $(a\otimes b)(x\otimes y)$ 计算，$E$、$F$ 线性性分别将 $a,b$ 提出，故此映射 $G$-线性。纯张量生成，给出唯一性，而其对 $u,v$ 的 $A$-双线性给出 $\phi$。

**(a)** 可将任意张量写作 $\sum_i u_i\otimes v_i$，其中 $v_i$ 线性无关。若其像为零，对每个 $x$ 与 $y$ 有 $\sum_i u_i(x)\otimes v_i(y)=0$。对第一因子取任一 $A$-线性形式 $\ell$，得 $\sum_i\ell(u_i(x))v_i(y)=0$ 对全部 $y$ 成立。独立性迫使 $\ell(u_i(x))=0$。线性形式分离点，故各 $u_i=0$。

**(b)** 设 $M$ 的有限 $E$-基有 $m$ 个元素。将同态按此基写成 $m$ 行 $m$ 列的块，化归到 $M=E$。对 $M=E$，$\operatorname{End}_G(E\otimes_A N)$ 自然等同于 $\operatorname{Hom}_F(N,E\otimes_A N)$，通过限制到 $1\otimes N$，逆映射按 $E$-线性延拓。$\operatorname{End}_E(E)\simeq E$ 作为 $A$-模，通过取 $1$ 的像。于是 $\phi$ 化为 $E\otimes_A\operatorname{End}_F(N)\to\operatorname{Hom}_F(N,E\otimes_A N)$。以 $E$ 的 $A$-基展开：若基有限，它是相同有限坐标之间的恒等。即使基无限，只要 $N$ 有限生成，任一右侧同态都仅占用其有限生成元的像所占有限个坐标，故同样满射。

**(c)** 若 $M$ 的基无限，可取不同的基元素 $e_n$。在 $M\otimes N\simeq\bigoplus G\otimes_F N$ 中定义块对角映射 $w$，在第 $n$ 个所选分量上为 $\mathrm{id}_E\otimes v_n$，其余分量为零。它是 $G$-线性的。若 $w=\phi(\sum_{i=1}^r u_i\otimes w_i)$，在 $e_n\otimes y$ 上比较 $e_n$ 坐标，再对该坐标的 $E$ 因子用取 $1$ 为 $1$ 的 $A$-线性形式。所得 $v_n(y)$ 都在有限维空间 $\sum_i A w_i(y)$ 内，矛盾。

**(d)** 须取非零的自由模 $M$，以及通常的非零含幺 $A$-代数 $E$。若允许 $M=0$，取 $E=F=N=A$ 即是反例。此时用 $M$ 的基化归到 $E\otimes_A N$。若有 $g=\sum_i a_i\otimes b_i$ 消去此模，其中 $a_i$ 线性无关，则它在 $1\otimes y$ 上给出 $\sum_i a_i\otimes b_i y=0$，故各 $b_i$ 均消去 $N$。若 $N$ 忠实，则各 $b_i=0$，故 $g=0$。若有 $0\ne b\in F$ 消去 $N$，则 $1\otimes b\ne0$ 且消去全模，证明另一方向。

---
