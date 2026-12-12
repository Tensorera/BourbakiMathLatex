## 题面

**第 26 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

将习题25的记号和结果应用于 a = g 的情形（分裂情形）。

**a)** 令 $x \in G$，令 $\sigma = v(x)$ 为它在 $\operatorname{Aut}(\mathfrak{g})$ 中的像。若 $\rho$ 是 g 的一个表示，则 $\rho$ 与 $\rho \circ \sigma$ 等价。推出（参见~第2节，注1）$\sigma$ 属于 $\operatorname{Aut}_{0}(\mathfrak{g})$。将此结果推广到任意半单代数。

**b)** 令 $\varphi \in \mathrm{T}_{\mathrm{P}} = \mathrm{Hom}(\mathrm{P}, k^{*})$，其中 $\mathrm{P} = \mathrm{P}(\mathrm{R})$。若 $\mathrm{E}$ 是 $\mathfrak{g}$-模，令 $\varphi_{\mathrm{E}}$ 为 $\mathrm{E}$ 的自同态，其在每个 $\mathrm{E}^{\lambda}$（$\lambda \in \mathrm{P}$）上的限制是比值为 $\varphi(\lambda)$ 的伸缩。证明存在唯一的元素 $t(\varphi) \in \mathrm{G}$，使得对所有 $t(\varphi)_{\mathrm{E}} = \varphi_{\mathrm{E}}$ 都有 $\mathrm{E}$（使用习题24 c) 以及习题25的刻画 (ii) 和 (vi)）。这给出同态 $t: \mathrm{T}_{\mathrm{P}} \to \mathrm{G}$。证明 $t$ 是单射。利用这一点将 $\mathrm{T}_{\mathrm{P}}$ 与 $\mathrm{G}$ 的一个子群相识别。复合映射 $\mathrm{T}_{\mathrm{P}} \to \mathrm{G} \to \mathrm{Aut}(\mathfrak{g})$ 是§5第2节中记为 $f \circ q$ 的同态。

**c)** 令 $x \in G$ 满足 $\sigma = v(x)$ 属于 $f(\mathrm{T}_{\mathrm{Q}})$ 的子群 $\mathrm{Aut}_{0}(\mathfrak{g})$（§5第2节），换言之，它在 h 上作用平凡；以 $T_{Q} = \mathrm{Hom}(Q, k^{*})$ 表示与 x 对应的 $\psi$ 中的元素。我们将证明 x 属于 $T_{P}$。依次证明：

$c_{1}$ ) 若 E 是 $\mathfrak{g}$-模，则 $x_{\mathrm{E}}$ 是 E 的 $\mathfrak{h}$-自同态。

（使用 $g \otimes E \to E$ 的 g-同态，以及 x 在 h 上作用平凡这一事实。）特别地，各 $E^{\mu}$ 在 $x_{E}$ 下稳定。

$c_{2}$ ) 存在 $\varphi \in \mathrm{T}_{\mathrm{P}}$，使得对于每个 $\mathfrak{g}$-模 E 以及 E 中每个权为 $e$ 的本原元 $\lambda$，都有 $x_{\mathrm{E}}e = \varphi (\lambda)e$。

（选取 $\varphi$，使得当 E 是基本模 $\mathrm{E}(\varpi_{\alpha})$ 时该关系成立。利用将这类模嵌入若干 $\mathrm{E}(\lambda)$ 的张量积，推出 $\lambda \in \mathrm{P}_{++}$、$\mathrm{E}(\varpi_{\alpha})$ 的情形。再由此推广到一般情形。）

$c_{3}$ ) 按 $\varphi$ ) 选取 $c_{2}$。令 E 为最高权为 $\lambda$ 的单 g-模，令 $\mu$ 为 E 的一个权；则 $\lambda - \mu \in Q$。证明 $x_{E}$ 在 $E^{\mu}$ 上的限制是比值为 $\varphi(\lambda)\psi(\mu - \lambda)$ 的伸缩。（方法同 $c_{1}$ )。）

$c_{4}$ ) 若 $\lambda, \mu \in P_{++}$，且 $\alpha \in B$ 不与 $\lambda$ 或 $\mu$ 中任一个正交，则

$$
\varphi (\lambda + \mu - \alpha) = \varphi (\lambda + \mu) \psi (- \alpha),
$$

所以 $\varphi (\alpha) = \psi (\alpha)$。（使用 $c_{2}$ )、$c_{3}$ ) 以及 $\operatorname {E}(\lambda +\mu -\alpha)$ 到 $\operatorname {E}(\lambda)\otimes \operatorname {E}(\mu)$ 中的嵌入，参见~习题17。）

$c_{5})$ 由 $c_{4})$ 推出 $\varphi|\mathbf{Q}=\psi$，并使用 $c_{3})$ 推出 $x=t(\varphi)$。$d)$ 通过 $\mathrm{T}_{\mathrm{Q}}$ 将 $\mathrm{Aut}_{0}(\mathfrak{g})$ 与 $f$ 的一个子群相识别。由 $a)$，有

$$
\operatorname{Aut} _ {e} (\mathfrak {g}) \subset v (\mathrm{G}) \subset \operatorname{Aut} _ {0} (\mathfrak {g})
$$

且由 $c$ )，$v(\mathrm{G}) \cap \mathrm{T}_{\mathrm{Q}} = \mathrm{Im}(\mathrm{T}_{\mathrm{P}})$。推出（参见~§5第3节）$\mathrm{Aut}_e(\mathfrak{g}) \cap \mathrm{T}_{\mathrm{Q}} = \mathrm{Im}(\mathrm{T}_{\mathrm{P}})$，且 $f(\mathrm{G}) = \mathrm{Aut}_e(\mathfrak{g})$。典则映射

$$
\iota : \mathrm{T} _ {\mathrm{Q}} / \operatorname{Im} (\mathrm{T} _ {\mathrm{P}}) \to \operatorname{Aut} _ {0} (\mathfrak {g}) / \operatorname{Aut} _ {e} (\mathfrak {g})
$$

因此是同构。

**e)** $v: \mathrm{G} \to \mathrm{Aut}_e(\mathfrak{g})$ 的核等于 $\mathrm{T}_{\mathrm{P}} \to \mathrm{T}_{\mathrm{Q}}$ 的核；它同构于

$$
\operatorname{Hom} (\mathrm{P} / \mathrm{Q}, k ^ {*});
$$

这是包含于 G 中心的有限阿贝尔群，其阶整除 $(P:Q)$；若 k 是代数闭的，则它同构于 P/Q 的对偶（《代数》第VII章§4第8节）。

$f)$ 令 $\alpha \in \mathrm{R}$，$X_{\alpha} \in \mathfrak{g}^{\alpha}$ 和 $X_{-\alpha} \in \mathfrak{g}^{-\alpha}$ 满足 $[X_{\alpha}, X_{-\alpha}] = -H_{\alpha}$，并令 $\rho_{\alpha}$ 为 $\mathfrak{sl}(2, k)$ 上相应的 $\mathfrak{g}$ 表示。若 E 是 $\mathfrak{g}$-模，则由§1第4节得到 $\mathbf{SL}(2, k)$ 在 E 上的表示，因而（由习题25 b)、c)）得到同态

$$
\varphi_ {\alpha}: \mathbf {SL} (2, k) \to \mathrm{G}.
$$

证明 $\operatorname{Im}(\varphi_{\alpha})$ 包含 $T_{P}$ 中形如 $\lambda \mapsto t^{\lambda(H_{\alpha})}, t \in k^{*}$ 的元素。推出各个 $\operatorname{Im}(\varphi_{\alpha}), \alpha \in B$ 生成 G（并因而生成 $T_{P}$）。特别地，G 由 $e^{n}$ 生成，其中 $n \in g^{\alpha}, \alpha \in B \cup -B$。

$g$ ) 若 $\mathbf{G}'$ 是 $\mathbf{G}$ 的一个子群，满足 $v(\mathrm{G}') = \mathrm{Aut}_e(\mathfrak{g})$，则 $\mathrm{G}' = \mathrm{G}$（使用 $f$）。$h$ ) 令 $\mathrm{E}$ 为忠实的 $\mathfrak{g}$-模，令 $\Gamma$ 为 $\mathrm{P}$ 的权生成的 $\mathrm{E}$ 的子群。则 $\mathrm{P} \supset \Gamma \supset \mathrm{Q}$，参见~习题5。证明典则同态 $\mathrm{G} \to \mathbf{GL}(\mathrm{E})$ 的核等于 $T_{P}$ 的子群，该子群由限制在 $\varphi$ 上为平凡的元素 $\varGamma$ 组成。特别地，若 $\varGamma = P$，同态 $\mathrm{G} \to \mathbf{GL}(\mathrm{E})$ 是单射。若 $\varGamma = Q$，该同态分解为 $\mathrm{G} \stackrel{v}{\longrightarrow} \operatorname{Aut}_{e}(\mathfrak{g}) \longrightarrow \mathbf{GL}(\mathrm{E})$，且同态 $\operatorname{Aut}_{e}(\mathfrak{g}) \to \mathbf{GL}(\mathrm{E})$ 是单射。

## 解答

**a)** 习题 25(d) 中 $x_E$ 给表示等价。对分裂代数，图自同构对所有基本最高权作用平凡才可能保持所有单模，故 $v(x)$ 属于 $\operatorname{Aut}_0$。任意半单代数情形可先扩到代数闭包：各绝对单模出现在某个有理模的扩张中，由习题 8 的相应有限商可见。扩张后的 $x$ 来自相应的包络代数有限商，保持其中每个子模并与各互联算子交换。故同样保持每个绝对单模的类型，得到内型。

**b)** 权相加说明该族保张量。由权空间的自然性，它与互联算子交换。习题 24(c) 与 25 给唯一群元素。基本最高权检出 $\varphi$ 的各基元值，所以 $t$ 单射。伴随模中的根空间给 $v(t(\varphi))=f(\varphi|_Q)$。

**c)** (1) 用作用的自然性与 $\sigma|_{\mathfrak h}=1$，得各权空间稳定；正根算子的自然性还使最高权线稳定。(2) 以基本最高权线的标量定义 $\varphi$，嵌入各基本模的适当张量积可得到所有单模的最高权线标量，再取直和。(3) 对根算子逐次使用 $x_E X_\alpha=\psi(\alpha) X_\alpha x_E$，即可得到 $\varphi(\lambda)\psi(\mu-\lambda)$，因为同一权的字总下降为同一格元。(4) 在习题 17 的子模上从 (2) 得 $\varphi(\lambda+\mu-\alpha)$，在张量两分量处从 (3) 都得 $\varphi(\lambda+\mu)\psi(-\alpha)$，故两者相同。(5) 取 $\lambda=\mu=\omega_\alpha$ 检验每个单根，证 $\varphi|_Q=\psi$，(3) 于是恰是 $t(\varphi)$ 的作用。

**d)** $v(G)$ 包含 $\operatorname{Aut}_e$，且在 $\operatorname{Aut}_0$ 内。§5 把 $\operatorname{Aut}_0$ 写成 $\operatorname{Aut}_e f(T_Q)$。由 c)，$v(G)$ 对角部分恰为 $\operatorname{Im}T_P$。反过来，$T_P$ 由 $\lambda\mapsto t^{\lambda(H_\alpha)}$ 生成，因为简单逆根是 $P$ 的对偶基。它们对应秩一 $\mathrm{SL}_2(k)$ 的对角矩阵。该群由上下初等幺幂矩阵生成，故它们的伴随像已在 $\operatorname{Aut}_e$。两边相等，再取商即得 $\iota$。

**e)** 由 c) 核恰为平凡于 $Q$ 的特征。每个单模的权同属一个陪集，故核在每个单模上作标量，因而在 $G$ 中中心。分解有限群 $P/Q$ 为循环直和，各阶为 $d$ 的因子贡献 $k$ 中的 $d$ 次单位根，其数目整除 $d$，代数闭时恰为 $d$。

**f)** 秩一作用积分为代数 $\mathrm{SL}_2$ 作用，与张量和互联一致，所以由习题 24–25 得 $\varphi_\alpha$。对角矩阵作用如 d)。分裂半单的初等内群由正负单根指数生成（§5 的分裂分解），故这些秩一群生成的子群在 $v$ 下满射。它还含 $T_P$，所以含核，已是 $G$。上下根子群生成每个秩一群。各根元都是根元与合适对角元的交换子，因为对角共轭把参数乘 $t^{\pm2}$，取 $t^2\ne1$ 便可得到任意参数。故 $G$ 完美。

**g)** 由满射有 $G=G'\ker v$，核中心，故 $[G,G]\subset G'$。f) 给 $G'=G$。

**h)** 由习题 5，每个根为权差，所以 $\Gamma\supset Q$。若 $x_E=1$，用 25(d) 和忠实性得 $v(x)=1$。由 e) 它来自 $T_P$，在 $E$ 上平凡恰当对所有权取值一，即杀掉 $\Gamma$。取 $\Gamma=P,Q$ 分别给两个结论。

---
