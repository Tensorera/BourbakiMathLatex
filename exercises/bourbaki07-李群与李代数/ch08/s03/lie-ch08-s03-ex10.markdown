## 题面

**第 10 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 a 是半单李代数，且 x 是 a 的一个元素。如果 ad x 可对角化（《代数》第 VII 章），换言之，如果存在一个由 ad x 的特征向量组成的 a 的基，则称 x 是可对角化的。

**a)** 设 $\mathfrak{c}$ 是 $\mathfrak{a}$ 的一个交换子代数，由可对角化元素组成，且 L 是 $\mathfrak{c}$ 在表示 $\mathrm{ad}_{\mathfrak{a}}$ 中的权集。集合 L 是 $\mathfrak{c}^*$ 的一个有限子集，包含 0（除非 $\mathfrak{a} = 0$），且 $\mathfrak{a} = \bigoplus_{\lambda \in L} \mathfrak{a}^{\lambda}(\mathfrak{c})$。证明存在 L 的子集 M，使得 $L - \{0\}$ 是 M 与 $-M$ 的不交并，且 $(M + M) \cap L \subset M$。如果 M 具有这些性质，置 $\mathfrak{a}^{M} = \bigoplus_{\lambda \in M} \mathfrak{a}^{\lambda}(\mathfrak{c})$，并置 $\mathfrak{p}^{M} = \mathfrak{a}^{0}(\mathfrak{c}) \oplus \mathfrak{a}^{M}$。代数 $\mathfrak{a}^{0}(\mathfrak{c})$ 是 $\mathfrak{c}$ 在 $\mathfrak{a}$ 中的交换子；它在 $\mathfrak{a}$ 中是约化的（第 VII 章，§1，第 5 节），且其嘉当子代数就是 $\mathfrak{a}$ 的嘉当子代数（第 VII 章，§2，第 3 节）。证明 $\mathfrak{p}^{M}$ 是 a 的抛物子代数，且 $a^{M}$ 是 $p^{M}$ 的根基的幂零元素集合。（利用 c 包含于 a 的一个嘉当子代数这一事实，并通过扩张标量归约到这个子代数是分裂的情形。）

**b)** 保留 a) 的假设和记号，并进一步假设 a 可分裂。证明 c 包含于 a 的一个分裂嘉当子代数中。（取 a 的一个包含于 $p^{M}$ 中的分裂嘉当子代数 h；则存在唯一的 $h'$，它是 $\mathfrak{a}^{0}(\mathfrak{c})$ 的嘉当子代数，使 h 包含于 $h' \oplus a^{M}$ 中；证明 $h'$ 是 a 的分裂嘉当子代数，且 $h'$ 包含 c。）

## 解答

**a)** 交换的可对角化算子可同时对角化，且 $\mathfrak c$ 自身在零权空间。若 $\mathfrak c=0$ 且 $\mathfrak a\ne0$ 结论也显然。Killing 配对把权 $\lambda$ 与 $-\lambda$ 配对，故权集对称。取权集的有限维有理线性张成上的实线性判别（先选有理基），使每个非零权的值不为零。取正值权给 $M$，满足两项条件。

对任一这样的 $M$，先扩到代数闭域，取包含 $\mathfrak c$ 的 Cartan $\mathfrak h$，其根系记为 $R$。零权空间为
$$
\mathfrak l=\mathfrak h+\sum_{\alpha|_{\mathfrak c}=0}\mathfrak a^\alpha .
$$
零限制根构成闭对称子系，因此 $\mathfrak l$ 在大代数中约化。它含大代数的一个 Cartan，其所有 Cartan 可以在 $\mathfrak l$ 的相应约化子群中共轭，故仍为大代数 Cartan；反向包含在 $\mathfrak l$ 中的大代数 Cartan 当然也是它的 Cartan。令 $P$ 为根的限制落在 $M\cup\{0\}$ 的集合。由 $M$ 的两项性质，$P$ 闭且 $P\cup(-P)=R$，故是抛物根集。其不与负根成对的部分恰给 $\mathfrak a^M$，因此这是 $\mathfrak p^M$ 的幂零根基。Levi 中心的非零元素在某个正向根空间有非零特征值，故根基内的幂零元素正是此幂零根基；也可用抛物根基的 Levi 分解直接看出。诸结论均由扩标量下降。

**b)** 分裂情形，过 $\mathfrak p^M$ 取一个分裂 Cartan $\mathfrak h$。记 $\mathfrak u=\mathfrak a^M$，投影 $\mathfrak p^M=\mathfrak l\oplus\mathfrak u\to\mathfrak l$ 给 $\mathfrak h'$。说明它同 $\mathfrak h$ 在大代数中共轭：取 $x\in\mathfrak h$ 在大代数中正则，记 $x=x'+v$。由于 $\mathfrak h\cap\mathfrak u=0$，$\operatorname{ad}x$ 在 $\mathfrak u$ 各下中心列商上可逆。$\operatorname{ad}v$ 在这些商上为零，故 $\operatorname{ad}x'$ 也可逆。先在 $\mathfrak u/[\mathfrak u,\mathfrak u]$ 选择 $b$ 使 $[b,x']$ 消去 $v$ 的投影，用 $\exp(\operatorname{ad}b)$ 共轭；继而在下一层重复。这些指数有限，最终把 $x$ 送到 $x'$，且整个过程在 $\mathfrak l$ 投影上恒等。共轭后的 $\mathfrak h$ 中心化 $x'$，因 $x'$ 在 $\mathfrak u$ 上无零特征值，故它落在 $\mathfrak l$，恰为 $\mathfrak h'$。所以 $\mathfrak h'$ 是大代数的分裂 Cartan。$\mathfrak c$ 中心化 $\mathfrak l$，遂在 $\mathfrak h'$ 中。任一满足题给包含式的 $\mathfrak l$ 的 Cartan 必包含投影 $\mathfrak h'$，而 Cartan 自中心化，故唯一。

---
