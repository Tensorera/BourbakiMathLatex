## 题面

**第 4 题** ¶

设 A 是 Noether 环，M 是有限生成 A-模。设 p 是 Ass(M) 的元素，$\mathfrak{G}_{\mathfrak{p}}$ 是 M 中满足 $\operatorname{Ass}(M/Q) = \{\mathfrak{p}\}$ 且 $\operatorname{Ass}(Q) = \operatorname{Ass}(M) - \{\mathfrak{p}\}$ 的子模 Q 组成的集（由 § 1 第 1 节命题 4，这个集非空）。我们写 $e_{\mathfrak{p}}(M) = \inf_{\mathbf{Q} \in \mathfrak{G}_{\mathfrak{p}}} e(M/Q)$ （习题 3）。

**(a)** 设 $n_{\mathfrak{p}}$ 是整数 $\geqslant e_{\mathfrak{p}}(\mathbf{M})$ ，$\mathfrak{F}(n_{\mathfrak{p}})$ 是 $\mathfrak{G}_{\mathfrak{p}}$ 中由子模 $\mathbf{Q}$ 之使 $e(\mathbf{M} / \mathbf{Q}) \leqslant n_{\mathfrak{p}}$ 者组成的子集。证明 $\mathfrak{F}(n_{\mathfrak{p}})$ 有最小元 $\mathbf{Q}(\mathfrak{p}, n_{\mathfrak{p}})$ 。

**(b)** 设 $(n_{\mathfrak{p}})_{\mathfrak{p} \in \operatorname{Ass}(\mathbf{M})}$ 是一族整数，使 $n_{\mathfrak{p}} \geqslant e_{\mathfrak{p}}(\mathbf{M})$ 对所有 $\mathfrak{p} \in \operatorname{Ass}(\mathbf{M})$ 成立。证明与这个族相应的诸子模 $\mathbf{Q}(\mathfrak{p}, n_{\mathfrak{p}})$ 构成 $\{0\}$ 在 $\mathbf{M}$ 中的一个由族 $(n_{\mathfrak{p}})$ 典范确定的既约准素分解。若取 $n_{\mathfrak{p}} = e_{\mathfrak{p}}(\mathbf{M})$ （对所有 $\mathfrak{p} \in \operatorname{Ass}(\mathbf{M})$ ），则由诸 $\mathbf{Q}(\mathfrak{p}) = \mathbf{Q}(\mathfrak{p}, e_{\mathfrak{p}}(\mathbf{M}))$ 组成的准素分解称为 $\{0\}$ 在 $\mathbf{M}$ 中的典范准素分解。设 $\{0\} = \bigcap_{\mathfrak{p} \in \operatorname{Ass}(\mathbf{M})} \mathbf{Q}'(\mathfrak{p})$ 是 $\{0\}$ 在 $\mathbf{M}$ 中的任意一个既约准素分解。证明 $e(\mathbf{M}/\mathbf{Q}(\mathfrak{p})) \leqslant e(\mathbf{M}/\mathbf{Q}'(\mathfrak{p}))$ 对所有 $\mathfrak{p} \in \operatorname{Ass}(\mathbf{M})$ 成立，且若 $e(\mathbf{M}/\mathbf{Q}(\mathfrak{p})) = e(\mathbf{M}/\mathbf{Q}'(\mathfrak{p}))$ 对某个 $\mathfrak{p}$ 成立，则 $\mathbf{Q}(\mathfrak{p}) \subset \mathbf{Q}'(\mathfrak{p})$ （“Ortiz 定理”）。

**(c)** 证明 $\mathbf{Q}(\mathfrak{p}, n_{\mathfrak{p}})$ 是 $\mathfrak{p}^{n_{\mathfrak{p}}} \mathbf{M}$ 关于 $\mathfrak{p}$ 的饱和（用 § 1 第 2 节命题 6）；$\mathfrak{p}$ 是 $\operatorname{Supp}(\mathbf{M} / \mathfrak{p}^n\mathbf{M})$ 的最小元。

**(d)** 设 S 是 A 的乘性子集，不与素理想 $\mathfrak{p} \in \operatorname{Ass}(M)$ 相交，Q 是 M 的 p-准素子模。证明 $e(\mathrm{M}/\mathrm{Q}) = e(\mathrm{S}^{-1}\mathrm{M}/\mathrm{S}^{-1}\mathrm{Q})$ 。证明：若 S 是 A 的乘性子集，$\Phi$ 是由 $\mathfrak{p} \in \operatorname{Ass}(M)$ 中使 $S \cap \mathfrak{p} = \varnothing$ 者组成的集，N 是 $\{0\}$ 在 M 中关于 S 的饱和，则诸 $\mathrm{Q}(\mathfrak{p}, n_{\mathfrak{p}})$ （其中 $\mathfrak{p} \in \Phi$ ）构成 N 在 M 中由族 $(n_{\mathfrak{p}})_{\mathfrak{p} \in \Phi}$ 典范确定的既约准素分解，而诸 $S^{-1}\mathrm{Q}(\mathfrak{p}, n_{\mathfrak{p}})$ （其中 $\mathfrak{p} \in \Phi$ ）构成 $\{0\}$ 在 $S^{-1}M$ 中由族 $(n_{\mathfrak{p}})_{\mathfrak{p} \in \Phi}$ 典范确定的既约准素分解。考察典范准素分解这一特殊情形。

## 解答

先记：对任何 $\mathfrak p$-准素子模 $Q$，短正合列给
$$
\operatorname{Ass}(M)\setminus\{\mathfrak p\}\subseteq\operatorname{Ass}(Q)
\subseteq\operatorname{Ass}(M).
$$
因此属于 $\mathfrak G_\mathfrak p$ 的额外条件正是 $\mathfrak p\notin\operatorname{Ass}(Q)$。既约准素分解的任一 $\mathfrak p$-分量都满足它，因为该分量嵌入其他准素商的直和。

**(a)、(c)** 记 $R_n$ 为 $\mathfrak p^nM$ 按 $A\setminus\mathfrak p$ 的饱和，即 $M\to M_\mathfrak p/\mathfrak p^nM_\mathfrak p$ 的核。因 $M_\mathfrak p\ne0$，Nakayama 给出目标非零，且 $M/R_n$ 非零（局部化后就是该目标）。它被 $\mathfrak p^n$ 零化，而任何 $\mathfrak p$ 外元素在它上面乘法单射，故 $R_n$ 为 $\mathfrak p$-准素。它包含在任一含 $\mathfrak p^nM$ 的 $\mathfrak p$-准素子模中，因为后者都已对 $A\setminus\mathfrak p$ 饱和。若 $n\ge e_\mathfrak p(M)$，则 $\mathfrak F(n)$ 非空（整数下确界能达到），可取其中的 $Q$；$R_n\subseteq Q$ 说明 $R_n$ 也无伴随素 $\mathfrak p$，故 $R_n\in\mathfrak F(n)$，正是最小元。又 $\operatorname{Supp}(M/\mathfrak p^nM)=\operatorname{Supp}(M)\cap V(\mathfrak p)=V(\mathfrak p)$，第一步由局部 Nakayama，第二步因为 $\mathfrak p\in\operatorname{Supp}M$，故 $\mathfrak p$ 是最小元。

**(b)** 所取各分量属于相应 $\mathfrak G_\mathfrak p$，故其交的伴随素理想包含于所有 $\operatorname{Ass}(M)\setminus\{\mathfrak p\}$ 的交，为空。Noether 环上这迫使交为零。若删去某一分量后交仍为零，则 $M$ 嵌入其余准素商的直和，使被删的 $\mathfrak p$ 不能为 $M$ 的伴随素，矛盾，故分解既约。任一其他既约分解的 $\mathfrak p$-分量 $Q'(\mathfrak p)$ 属于 $\mathfrak G_\mathfrak p$，其指数至少为 $e_\mathfrak p(M)$；而 $R_{e_\mathfrak p(M)}$ 本身达到该指数。若指数相等，最小性给 $Q(\mathfrak p)\subseteq Q'(\mathfrak p)$。

**(d)** 若 $S\cap\mathfrak p=\varnothing$，$M/Q\to S^{-1}(M/Q)$ 单射，所以 $\mathfrak p^n(M/Q)=0$ 恰在局部化后同一条件成立，指数相同。$R_n(\mathfrak p)$ 的构造与该局部化交换，因为在 $S^{-1}\mathfrak p$ 再局部化就是在 $\mathfrak p$ 局部化。对任意 $n$，$\mathfrak p\in\operatorname{Ass}(R_n)$ 恰在其扩张属于 $\operatorname{Ass}(S^{-1}R_n)$，由伴随素局部化。故 $R_n$ 成为合格分量的最小阈值 $e_\mathfrak p$ 在局部化后相同。

将 (b) 的既约分解局部化，交与有限局部化交换；交 $S$ 的素理想所对应的商被 $S$ 的某个元素的幂零化，故该分量局部化为全体，其余分量保留其素理想。保留的分解仍既约（局部化后各该素都伴随于模），且由上面的饱和公式正是给定阈值的典范分解。拉回 $M$ 后其交就是 $N=\ker(M\to S^{-1}M)$，而每个保留分量本已对 $S$ 饱和，故正是原来的 $R_n$。在 $M/N$ 中，若 $\mathfrak p\in\Phi$，有 $N_\mathfrak p=0$，所以同一饱和公式给原分量模 $N$，且同一 $e_\mathfrak p$ 由局部化后的阈值确定。因此对于 $N$ 的分解和取最小指数时的典范分解也得到所述相容性。

---
