## 题面

给定一个 A-模 E，对于 E 的每个子模 M（相应地，E\* 的每个子模 M'），令 M°（相应地，M'°）表示 M 在 E\* 中的正交补（相应地，M' 在 E 中的正交补）。考虑以下四个性质：

(A) 典范同态 $c_{\mathbf{E}}: \mathbf{E} \to \mathbf{E}^{**}$ 是双射。

(B) 对于 E 的每个子模 M，典范同态 $E^{*}/M^{\circ} \rightarrow M^{*}$ 是双射。

(C) 对于 E 的每个子模 M， $M^{\circ\circ} = M$ .

(D) 对于 E 的每一对有序子模 M、N，

$$
(\mathbf {M} \cap \mathbf {N}) ^ {\circ} = \mathbf {M} ^ {\circ} + \mathbf {N} ^ {\circ}.
$$

(a) 证明条件 (B) 蕴含 (D)（证明对于 $x^{*} \in (\mathbf{M} \cap \mathbf{N})^{\circ}$ ，存在 $y^{*} \in \mathbf{E}^{*}$ ，使得 $\langle x + y, y^{*} \rangle = \langle x, x^{*} \rangle$ 对于 $x \in \mathbf{M}$ 和 $y \in \mathbf{N}$ 成立）。

(b) 设 A 是一个无零因子的环，但不具有左分式域 $*$ （例如，一个维数 \textgreater1 的向量空间的张量代数，参见 III，§5，习题 5） $^{*}$ 。若取 $E = A_{s}$ ，则条件 (A) 成立，但条件 (B)、(C)、(D) 均不成立（关于 (B)、(C)、(D) 成立而 (A) 不成立的例子，参见 §7，第 5 号，定理 6）。

(c) 取 A 为乘积环 $\mathbf{K}^{\mathrm{I}}$ ，其中 $\mathbf{K}$ 是一个交换域，且 I 是无限集。证明 A-模 $\mathbf{E} = \mathbf{A}$ 满足条件 (A) 和 (B)，但不满足 (C)（注意， $\mathbf{A}$ 的理想的零化子都具有 $\mathbf{K}^{\mathrm{J}}$ 的形式，其中 $\mathbf{J} \subset \mathbf{I}$ ）。

(d) 假设对于两个子模 $\mathbf{M},\mathbf{N}$ （ $\mathbf{E}$ 的），满足 $\mathbf{N} \subset \mathbf{M}$ 和 $\mathbf{N} \neq \mathbf{M}$ ，对偶 $(\mathbf{M} / \mathbf{N})^*$ 非零；证明条件 (B) 蕴含 (C)。

(e) $c_{\mathbf{E}}$ 的核是正交 $(\mathbf{E}^{*})^{\circ}$ （ $\mathbf{E}^{*}$ 在 $\mathbf{E}$ 中的）。给出一个例子，其中 $\mathbf{E}^{*}$ 与 $(\mathbf{E}^{*})^{\circ}$ 都不为 0（考虑一个模，它包含一个元素，该元素的零化子含有一个非零因子的元素）。

(f) 设 $\mathbf{M}$ 是 $\mathbf{E}$ 的一个直因子；证明 $\mathbf{M}^{\circ \circ} = \mathbf{M} + (\mathbf{E}^{*})^{\circ}$ 。

## 解答

**(a)** 给定 $x^*\in(M\cap N)^\circ$，在 $M+N$ 上定义 $f(x+y)=x^*(x)$。两个分解的第一项之差在 $M\cap N$，故此式良定义且线性。由 (B) 延拓为 $y^*\in E^*$，则 $y^*\in N^\circ$ 且 $x^*-y^*\in M^\circ$。反向包含由定义立即得到。

**(b)** $A_s$ 是自由秩一模，故满足 (A)。不具备左分式域意味着左 Ore 条件失败，故存在非零 $a,b$ 使 $Aa\cap Ab=0$。$A_s$ 的线性形式是右乘某个元素。由无零因子知每个非零左理想的正交补均为零。因此给 $M,N$ 取 $Aa,Ab$ 时，$(M\cap N)^\circ=E^*$ 而 $M^\circ+N^\circ=0$，(D) 不成立。由 (a)，(B) 也不成立。$Aa$ 是非零真左理想，但其双正交补为全模，(C) 不成立。

**(c)** (A) 仍由自由秩一性得出。设 $M$ 为 $A=K^I$ 的理想，$J$ 为 $M$ 中元素支撑的并。对 $j\in J$ 有 $e_j\in M$，因为可将具有非零第 $j$ 坐标的元素乘以适当的单坐标元素。对线性 $f:M\to A$，$e_j f(x)=f(e_jx)$。故在 $j\in J$ 时 $f(x)_j=f(e_j)_j x_j$，在 $j\notin J$ 时 $f(x)_j=0$。逐坐标选取乘子，便得到延拓至 $A$ 的线性形式，故 (B) 成立。有限支撑理想含所有 $e_j$，所以正交补为零，但它是真理想，故其双正交补为全模，(C) 不成立。

**(d)** 若 $x\notin M$，$N=M+Ax$ 的商 $N/M$ 非零，由 $x+M$ 生成。按所给条件，它有一个非零线性形式，因而该形式在生成元上非零。拉回到 $N$ 后由 (B) 延拓至 $E$，得到消去 $M$ 却不消去 $x$ 的形式。故 $x\notin M^{\circ\circ}$，结合显然的另一包含得 (C)。

**(e)** $c_E(x)=0$ 当且仅当 $f(x)=0$ 对每个 $f\in E^*$ 成立。例取 $E=\mathbb Z\oplus\mathbb Z/2\mathbb Z$。第一坐标给出非零对偶元素，第二因子为挠模，故被所有到 $\mathbb Z$ 的线性形式消去。

**(f)** 写 $E=M\oplus P$，则 $M^\circ$ 恰是由 $P^*$ 延拓为在 $M$ 上为零的形式，故 $M^{\circ\circ}=M\oplus(P^*)^\circ$。另一方面 $(E^*)^\circ=(M^*)^\circ\oplus(P^*)^\circ$，各正交补在相应因子内取。于是得到等式。

---
