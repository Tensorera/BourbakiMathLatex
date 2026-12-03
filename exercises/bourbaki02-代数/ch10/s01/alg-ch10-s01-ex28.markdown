## 题面

设 A 为诺特环，M 为 A-模，I 为 M 的内射包络，它是某个族 $(I_{\alpha})_{\alpha \in J}$ 的不可分解子模的直和。我们用 Ass(M) 表示素双边理想 $\mathfrak{U}(I_{\alpha})$ （ $\alpha \in J$ ）组成的集合（习题 27）；若 $p \in \operatorname{Ass}(M)$ ，则称 p 与 M 相伴。

a) 若 M ≠ 0，则 Ass (M) ≠ ∅；若 M 是有限生成的，则集合 Ass (M) 是有限的。

b) 证明：素双边理想 p 与 M 相伴当且仅当 M 包含一个子模 N，使得对 N 的每个非零子模 N'，都有 Ann (N') = p。若 A 是交换的，则 p 与 M 相伴当且仅当 M 包含一个与 A/p 同构的子模。

c) 设 M' 是 M 的一个子模。证明我们有

$$
\operatorname{Ass} \left(\mathbf {M} ^ {\prime}\right) \subset \operatorname{Ass} (\mathbf {M}) \subset \operatorname{Ass} \left(\mathbf {M} ^ {\prime}\right) \cup \operatorname{Ass} \left(\mathbf {M} / \mathbf {M} ^ {\prime}\right).
$$

d) 我们设 $J_{p} = \sum_{\mathfrak{M}(I_{\alpha}) = p} I_{\alpha}$ 与 $Q(p) = \left( \sum_{q \neq p} J_{q} \right) \cap M$ 。证明我们有 $\bigcap_{p \in \operatorname{Ass}(M)} Q(p) = 0$ ，并且对 Ass(M) 的每个异于 Ass(M) 的子集 E，有 $\bigcap_{p \in E} Q(p) \neq 0$ 。对每个 $p \in \operatorname{Ass}(M)$ ，我们有

Ass $(\mathbf{M} / \mathbf{Q}(\mathfrak{p})) = \{\mathfrak{p}\}$ .

e) 设 a 为 A 的中心的一个元素。证明：以 a 为比率的位似变换在 M 中是单射的，其必要且充分条件是 a 不属于与 M 相伴的任何一个素理想。

## 解答

a) 非零内射包络至少有一个非零因子。若 $M$ 有限生成，选生成元的所有支撑构成有限集，故 $M$ 在一个有限部分直和中；本质性迫使其他因子为零。因此集合有限。

b) 对于给出 $p$ 的某个 $I_\alpha$，按习题 27(a) 取非零子模 $U$，使其各非零子模都有零化子 $p$。$U\cap M$ 非零，保持该性质。反向，若 $M$ 含这样的 $N$，在 $N$ 的一个非零循环子模中取非零均匀子模 $U$（该循环模诺特，故存在）。其内射包络 $H$ 不可分解，且 $p$ 是其最大零化子，因为每个非零子模与 $U$ 非零相交。将 $H$ 嵌入 $I$ 并分裂。$H$ 内任取非零 $x$，$Ax$ 位于 $I$ 的某个有限部分直和内；$H$ 是 $Ax$ 的包络，所以也嵌入并分裂于该有限和。由 Krull–Schmidt，$H$ 同构于其中某个 $I_\alpha$，故 $p$ 相伴。这给出与所选分解无关的判据。交换情形取 $U$ 中任一非零元素的循环子模就有 $A/p$；反向，$A/p$ 的每个非零子模的零化子恰为 $p$，因为 $A/p$ 是整环。

c) 第一个包含由 b) 显然。若 $p\in\operatorname{Ass}(M)$，取 b) 的见证 $N$。若 $N\cap M'\ne0$，就是 $M'$ 的见证；否则 $N$ 嵌入商，给该商的见证。

d) $Q(p)$ 是投影 $M\to J_p$ 的核。所有这样的核之交为零；若少了某个 $p$，$M\cap J_p\ne0$（本质性），且包含在其余核中。投影像非零且嵌在 $J_p$ 中，而 $\operatorname{Ass}(J_p)=\{p\}$，由 c) 及 a) 得 $\operatorname{Ass}(M/Q(p))=\{p\}$。

e) 若 $a\in p$ 相伴，它在 b) 的见证子模上为零，故不单射。若乘 $a$ 有非零核，因 $a$ 中心，这是子模，取其一个相伴素理想（a)），由 b) 它含 $a$，又由 c) 相伴于 $M$。

---
