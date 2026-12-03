## 题面

**第 10 题**

设 $\rho: A \to B$ 为环同态。对于每个 $\mathfrak{p} \in \operatorname{Spec}(B)$，置

$$
\mathrm{d} (\mathfrak {p}) = \dim_ {\mathfrak {p}} \left(\mathbf {B} \otimes_ {\mathbf {A}} \kappa \left(\rho^ {- 1} (\mathfrak {p})\right)\right).
$$

本习题旨在证明，当 B 是有限生成的 A-代数时，映射 $p \mapsto d(p)$ 从 $\operatorname{Spec}(B)$ 到 $\mathbf{R}$ 是上半连续的（“Chevalley 定理”）。

记 $\delta \subset \mathbf{B} \otimes_{\mathbf{A}} \mathbf{B}$ 为典范 A-同态 $\mathbf{B} \otimes_{\mathbf{A}} \mathbf{B} \to \mathbf{B}$ 的核。对于每个整数 $r$，置

$$
\mathrm{P} _ {\mathbf {B} / \mathbf {A}} ^ {r} = (\mathbf {B} \otimes_ {\mathbf {A}} \mathbf {B}) / \delta^ {r}.
$$

称 B ⊗\_A B-代数 P $_{B/A}^{r}$ 为 r 阶主部代数。通过同态 b ↦ b ⊗ 1 将 B ⊗\_A B 看作 B-代数，于是对于每个 r，P $_{B/A}^{r}$ 是 B-代数，且典范商同态 P $_{B/A}^{r+1}$ → P $_{B/A}^{r}$ 定义出 B-代数的射影系统。

$^{1}$ 这是作为 $\kappa(\mathfrak{p})$ 上向量空间的维数。

**a)** 设 $p: \mathbf{A} \to \mathbf{A}'$ 为环同态。置 $\mathbf{B}' = \mathbf{B} \otimes_{\mathbf{A}} \mathbf{A}'$，并以 $q: \mathbf{B} \to \mathbf{B}'$ 表示典范同态。设 $r$ 为整数。证明唯一的 $\mathbf{B}'$-代数同态

$$
\mathbf {P} _ {\mathbf {B} / \mathbf {A}} ^ {r} \otimes_ {\mathbf {B}} \mathbf {B} ^ {\prime} \rightarrow \mathbf {P} _ {\mathbf {B} ^ {\prime} / \mathbf {A} ^ {\prime}} ^ {r}
$$

它将 $(b_{1} \otimes b_{2}) \otimes 1$ 的类（$b_{i} \in \mathbf{B}$）对应到 $q(b_{1}) \otimes q(b_{2})$ 的类，是一个同构。b) 设 S 为 B 的一个乘法子集。证明典范同态

$$
\mathrm{S} ^ {- 1} \mathrm{P} _ {\mathrm{B/A}} ^ {r} \rightarrow \mathrm{P} _ {\mathrm{S} ^ {- 1} \mathrm{B/A}} ^ {r}
$$

是一个同构。

**c)** 假设 B 是有限表示的 A-代数，即同构于 $\mathrm{A}[\mathrm{T}_{1},\ldots,\mathrm{T}_{n}]$ 对某个有限生成理想的商。证明对于每个 $r\in\mathbf{N}$，$\mathbf{P}_{\mathrm{B}/\mathrm{A}}^{r}$ 是有限表示的 B-模。对于每个 $\mathfrak{p}\in\operatorname{Spec}(\mathbf{B})$，置 $\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{\infty}[\mathfrak{p}]=\lim_{r}\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{r}\otimes_{\mathrm{B}}\kappa(\mathfrak{p})$。证明 $\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{\infty}[\mathfrak{p}]$ 是一个 $\kappa(\mathfrak{p})$-代数，它是局部且完备的，剩余域为 $\kappa(\mathfrak{p})$。令 $k\in\mathbf{N}$。证明集合 $\mathfrak{p}\in\operatorname{Spec}(\mathbf{B})$ 中满足 $\dim(\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{\infty}[\mathfrak{p}])\geqslant k$ 的元素构成 $\operatorname{Spec}(\mathbf{B})$ 的闭子集。（对于每个 $r\in\mathbf{N}$，令 $\mathrm{F}_{r,k}$ 为 $\mathfrak{p}$ 中满足 $\dim_{\kappa(\mathfrak{p})}(\mathrm{P}_{\mathrm{B}/\mathrm{A}}^{r}\otimes\kappa(\mathfrak{p}))\geqslant\binom{r+k-1}{r-1}$ 的元素集合。我们将证明 $\mathrm{F}_{r,k}$ 是闭集（习题 9），从而 $\Phi_{k}=\bigcap_{r}\mathrm{F}_{r,k}$ 是闭集。然后应用 § 6, no. 3, 命题 6 的推论 2。）

**d)** 设 m 为 B 的一个理想，$\mu\subset(\mathrm{B/m})\otimes_{\mathrm{A}}\mathrm{B}$ 为典范映射 $(\mathrm{B/m})\otimes_{\mathrm{A}}\mathrm{B}\to\mathrm{B/m}$ 的核。证明有典范同构

$$
\mathrm{P} _ {\mathrm{B/A}} ^ {r} \otimes_ {\mathrm{B}} (\mathrm{B/m}) \rightarrow ((\mathrm{B/m}) \otimes_ {\mathrm{A}} \mathrm{B}) / \mu^ {r}.
$$

假设 A 为域，B 为有限生成的 A-代数，且 m 为 B 的极大理想。证明 $P_{B/A}^{\infty}[m]$ 同构于 $(B/m)\otimes_{A}B$ 在极大理想 $\mu$ 处的完备局部化。推出 $\dim(P_{B/A}^{\infty}[m])=\dim_{m}(B)$。（应用零点定理和 § 2, no. 3 的定理 1。注意 A 的扩张 B/m 包含于 A 的一个有限纯不可分扩张的有限伽罗瓦扩张中。）

**e)** 假设 B 为有限生成的 A-代数。设 $p \in \operatorname{Spec}(B)$。证明有

$$
\dim (\mathrm{P} _ {\mathrm{B/A}} ^ {\infty} [ \mathfrak {p} ]) = \dim \left(\mathrm{B} \otimes_ {\mathrm{A}} \kappa (\rho^ {- 1} (\mathfrak {p}))\right).
$$

首先注意对于每个 $r \in \mathbf{N}$，有 $\mathbf{P}_{\mathbf{B}/\mathbf{A}}^{\mathbf{r}} \otimes_{\mathbf{B}} \kappa(\mathfrak{p}) = (\mathbf{P}_{\mathbf{B}/\mathbf{A}}^{\mathbf{r}} \otimes_{\mathbf{B}} \mathbf{B}') \otimes_{\mathbf{B}'} \kappa(\mathfrak{p})$，这是通过置 $\mathbf{B}' = \mathbf{B} \otimes_{\mathbf{A}} \kappa(\rho^{-1}(\mathfrak{p}))$ 得到的，因而根据 $a$ )，有 $\mathbf{P}_{\mathbf{B}/\mathbf{A}}^{\infty}[\mathfrak{p}] = \mathbf{P}_{\mathbf{B}' / \kappa(\rho^{-1}(\mathfrak{p}))}^{\infty}[\mathfrak{p}\mathbf{B}']$。因此归约到 A 为域时证明等式

$$
\dim \left(P _ {B / A} ^ {\infty} [ p ]\right) = \dim_ {p} (B).
$$

注意当 p 为极大理想时，此等式由 d) 得出。一般地，设 $q_{1}, \ldots, q_{l}$ 为包含于 p 中的 B 的极小素理想。使用 Nullstellensatz 证明，存在 $V(p)$ 的稠密开集 U，使得对于属于 U 的每个极大理想 m，包含于 m 中的极小素理想都包含于 U。使用 c) 证明，缩小 U 后还可以假设对于每个 $p' \in U$，有 $\dim(\mathrm{P}_{\mathrm{B/A}}^{\infty}[\mathfrak{p}]) = \dim(\mathrm{P}_{\mathrm{B/A}}^{\infty}[\mathfrak{p}'])$。得出结论。）

**f)** 假设 B 为有限生成的 A-代数。证明函数 $\mathfrak{p} \mapsto \mathrm{d}(\mathfrak{p}) = \dim_{\mathfrak{p}} (\mathrm{B} \otimes_{\mathbf{A}} \kappa(\rho^{-1}(\mathfrak{p})))$ 是上半连续的。（当 B 有限表示时，使用 $e$ 和 $c$。一般地，B 具有形式 $\mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n]/\mathfrak{J}$。令 $\mathfrak{J}_{\alpha}$ 为 $\mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n]$ 中包含于 $\mathfrak{J}$ 的有限生成理想族，并按包含关系排序，置 $\mathrm{B}_{\alpha} = \mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n]/\mathfrak{J}_{\alpha}$。对于每个 $\alpha$，有 $\operatorname{Spec}(\mathbf{B}) \subset \operatorname{Spec}(\mathrm{B}_{\alpha}) \subset \operatorname{Spec}(\mathrm{A}[\mathrm{T}_1, ..., \mathrm{T}_n])$，且 $\operatorname{Spec}(\mathbf{B}) = \bigcap \operatorname{Spec}(\mathrm{B}_{\alpha})$。对于每个 $\mathfrak{p} \in \operatorname{Spec}(\mathbf{B})$，置

$$
\mathrm{d} _ {\alpha} (\mathfrak {p}) = \dim_ {\mathfrak {p}} \left(\mathrm{B} _ {\alpha} \otimes \kappa \left(\rho^ {- 1} (\mathfrak {p})\right)\right).
$$

证明有 $d_{\alpha}(p) \geqslant d(p)$ 及 $d(p) = \inf_{\alpha} d_{\alpha}(p)$，这是根据 $\text{Spec}(\kappa(\rho^{-1}(p))[T_1, \ldots, T_n])$ 的诺特性。推出 $p \mapsto d(p)$ 是一个递减滤族上半连续函数的下确界。）

## 解答

---
