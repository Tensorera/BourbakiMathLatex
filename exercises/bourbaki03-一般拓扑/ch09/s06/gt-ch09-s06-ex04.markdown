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

---
