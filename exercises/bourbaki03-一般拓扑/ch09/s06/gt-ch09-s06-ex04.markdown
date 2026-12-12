## 题面

设 $\mathbf{X}$ 是可度量化空间。

a) 试证 X 的波莱尔子集的集是 $\mathfrak{P}(X)$ 中最小的子集 F，它包含 X 的所有闭子集，且 F 中集合的可数并与可数交仍属于 F。（考察 F 的由所有 $A \in F$ 中使 $X - A \in F$ 者组成的子集 G。）

b) 试证 X 的波莱尔子集的集是 $\mathfrak{P}(X)$ 中最小的子集 F，它包含 X 的所有开子集，且 F 中集合的每个可数交属于 F，F 中互不相交集合的序列的每个并属于 F（同样的方法）。

c) 每个序数 $\alpha$ 都可唯一地写成形式 $\alpha = \omega\beta + n$，其中 $n < \omega$（《集合论》第 III 章，§ 2，习题 15）；$\alpha$ 称为偶的或奇的，视 $n$ 是偶数或奇数而定。对每个可数序数 $\alpha$，用超限归纳定义子集的集 $\mathfrak{F}_{\alpha}(\mathbf{X})$、$\mathfrak{G}_{\alpha}(\mathbf{X})$（或简记为 $\mathfrak{F}_{\alpha}$、$\mathfrak{G}_{\alpha}$）如下：$\mathfrak{F}_0$（相应地，$\mathfrak{G}_0$）是 X 的所有闭（相应地，开）子集组成的集；若 $\alpha$ 是偶的且 $>0$，则 $\mathfrak{F}_{\alpha}$（相应地，$\mathfrak{G}_{\alpha}$）是由属于 $\bigcup_{\xi < \alpha} \mathfrak{F}_{\xi}$（相应地，$\bigcup_{\xi < \alpha} \mathfrak{G}_{\xi}$）的集合的可数交（相应地，可数并）组成的 X 的子集的集；若 $\alpha$ 是奇的，则 $\mathfrak{F}_{\alpha}$（相应地，$\mathfrak{G}_{\alpha}$）是由属于 $\bigcup_{\xi < \alpha} \mathfrak{F}_{\xi}$（相应地，$\bigcup_{\xi < \alpha} \mathfrak{G}_{\xi}$）的集合的可数并（相应地，可数交）组成的 X 的子集的集。试证诸 $\mathfrak{F}_{\alpha}$（相应地，$\mathfrak{G}_{\alpha}$）的并就是 X 的波莱尔子集的集[利用 $a$]。由此推出：若 X 是可数型的，则 X 的波莱尔子集的集的势至多等于连续统的势。

$d$ ) 关系 $\mathbf{A}\in\mathfrak{F}_{\alpha}$ 等价于 $\mathbb{C}\mathbf{A}\in\mathfrak{G}_{\alpha}$。$\mathfrak{F}_{\alpha}$（相应地，$\mathfrak{G}_{\alpha}$）中集合的每个有限并（相应地，交）属于 $\mathfrak{F}_{\alpha}$（相应地，$\mathfrak{G}_{\alpha}$）。我们有 $\mathfrak{F}_{\alpha}\subset\mathfrak{F}_{\alpha+1}\cap\mathfrak{G}_{\alpha+1}$ 与 $\mathfrak{G}_{\alpha}\subset\mathfrak{F}_{\alpha+1}\cap\mathfrak{G}_{\alpha+1}$（用超限归纳）。

e) 设 $f$ 是 $\mathbf{X}$ 到可度量化空间 $\mathbf{Y}$ 的连续映射。试证 $f^{-1}(\mathfrak{F}_{\alpha}(\mathbf{Y})) \subset \mathfrak{F}_{\alpha}(\mathbf{X})$ 且 $f^{-1}(\mathfrak{G}_{\alpha}(\mathbf{Y})) \subset \mathfrak{G}_{\alpha}(\mathbf{X})$。

$f)$ 若 $\mathbf{X}$ 与 $\mathbf{Y}$ 是两个可度量化空间，且 $\mathbf{A} \in \mathfrak{F}_{\alpha}(\mathbf{X}), \mathbf{B} \in \mathfrak{F}_{\alpha}(\mathbf{Y})$，[相应地，$\mathbf{A} \in \mathfrak{G}_{\alpha}(\mathbf{X}), \mathbf{B} \in \mathfrak{G}_{\alpha}(\mathbf{Y})$]，则 $\mathbf{A} \times \mathbf{B} \in \mathfrak{F}_{\alpha}(\mathbf{X} \times \mathbf{Y})$[相应地，$\mathbf{A} \times \mathbf{B} \in \mathfrak{G}_{\alpha}(\mathbf{X} \times \mathbf{Y})$]。

g) 设 $(\mathbf{X}_n)$ 是可度量化空间的序列。试证：若 $\mathbf{A}_n$ 是 $\mathbf{X}_n$ 中的波莱尔集（对每个 $n$），则 $\prod_{n} \mathbf{A}_n$ 是 $\prod_{n} \mathbf{X}_n$ 中的波莱尔集。

h) 设 $\alpha > 0$ 是可数的偶（相应地，奇）序数，$(\mathbf{A}_n)$ 是 $\mathbf{X}$ 的可数覆盖，由属于 $\mathfrak{G}_{\alpha}$（相应地，$\mathfrak{F}_{\alpha}$）的集组成。试证存在分划 $(\mathbf{B}_n)$（$\mathbf{X}$ 的），使 $\mathbf{B}_n \subset \mathbf{A}_n$ 且 $\mathbf{B}_n \in \mathfrak{F}_{\alpha} \cap \mathfrak{G}_{\alpha}$（对每个 $n$）[利用 $d$]。

## 解答

**a)** 令 $\mathcal F$ 为所述最小族。所有开集是可数个闭集的并（例如用到闭余集的距离的正阈值），故 $\mathcal F$ 同时包含开集和闭集。令 $\mathcal G=\{A\in\mathcal F:X\setminus A\in\mathcal F\}$。由 De Morgan 律，$\mathcal G$ 为 $\sigma$ 代数，含闭集，故含所有 Borel 集。另一方面 Borel 集族满足定义 $\mathcal F$ 的封闭性，所以两者相等。

**b)** 同理闭集均为 $G_\delta$，故原最小族 $\mathcal F$ 含开、闭集。对 $\mathcal G$ 作同一构造。若 $A_n\in\mathcal G$，将其并拆成不交的 $A_n\cap\bigcap_{j<n}(X\setminus A_j)$，各项在 $\mathcal F$ 中，由不交可数并封闭性得并在 $\mathcal F$ 中。其补集则是诸 $X\setminus A_n$ 的可数交，也在 $\mathcal F$。从而 $\mathcal G$ 是含开集的 $\sigma$ 代数，反向包含仍由最小性。

**c)** 各阶集合都是 Borel 集。反过来，$\bigcup_{\alpha<\omega_1}\mathfrak F_\alpha$ 包含闭集，并对可数交与可数并都封闭：给定可数多个秩，选一个严格大于它们且奇偶适合所需运算的可数序数即可。由 a) 得到全部 Borel 集。对 $\mathfrak G_\alpha$ 同理，或用下文 d) 的补集对应。若 $X$ 可数型，度量化给可数基，故开集与闭集的数目至多为 $\mathfrak c=2^{\aleph_0}$。按可数序数递推，每一阶仍至多有 $\mathfrak c$ 个集合，因为可数多个先前族的并至多有 $\mathfrak c$ 个成员，且 $\mathfrak c^{\aleph_0}=\mathfrak c$。最后 $\omega_1$ 的势 $\le\mathfrak c$，故全体 Borel 集数目也至多为 $\mathfrak c$。

**d)** 补集对偶由 De Morgan 律归纳得到。每边的类别随秩递增（把一个低阶集合写成常值序列的并或交）。对有限并、交同时归纳：低于固定正秩的类别之并因单调性对两种有限运算都封闭；对可数并形式，有限交可以分配进各可数并，得到可数个低阶集合的并，而有限并只是并列指标。可数交形式用对偶论证；秩零的开、闭集本身已对两种有限运算封闭。交叉包含 $\mathfrak F_\alpha\subset\mathfrak G_{\alpha+1}$、$\mathfrak G_\alpha\subset\mathfrak F_{\alpha+1}$ 也归纳：秩零时由闭集为 $G_\delta$、开集为 $F_\sigma$；对正秩 $\alpha$，把定义式中每个低秩 $\xi$ 的成员经归纳放入另一侧的 $\xi+1$ 阶，这些阶均 $<\alpha+1$。由于两侧在相邻秩使用同一种运算，得到对应的交叉包含。和同侧单调性合并就是所述式。

**e)** 秩零由连续性；较高秩按定义归纳，因为逆像与任意并、交交换。

**f)** $A\times B=\operatorname{pr}_1^{-1}(A)\cap\operatorname{pr}_2^{-1}(B)$，用 e) 与 d) 的有限交封闭性。

**g)** 每个 $\operatorname{pr}_n^{-1}(A_n)$ 为 Borel 集（连续逆像），其可数交就是 $\prod_n A_n$。

**h)** 记题中使用可数并来定义的 $\alpha$ 阶为加性一侧（偶数时 $\mathfrak G_\alpha$，奇数时 $\mathfrak F_\alpha$）。将每个 $A_n$ 写为低阶同侧成员 $E_{n,k}$ 的可数并；由 d)，每个 $E_{n,k}$ 都属于两侧的 $\alpha$ 阶。枚举所有 $E_{n,k}$ 并从每项去掉前面有限项的并，得到不交的 $D_m$。由有限并、交及补集对偶，每个 $D_m$ 仍在两侧。令 $B_n$ 为所属原指标为 $n$ 的 $D_m$ 之并（未选到时取空集）。其并覆盖 $X$，且 $B_n\subset A_n$。每个 $B_n$ 与其补集都是这些 $D_m$ 的可数并，故都在加性一侧，再由对偶得到 $B_n$ 属于两侧。

---
