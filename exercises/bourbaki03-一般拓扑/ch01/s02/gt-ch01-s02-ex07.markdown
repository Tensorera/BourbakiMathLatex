## 题面

若 X 是任一集合，用 $\mathfrak{P}_{0}(\mathbf{X})$ 表示 X 的非空子集所成的集。

a) 设 X 是一个非空拓扑空间。用 $\mathcal{G}_{\Omega}$（相应地，$\mathcal{G}_{\Phi}$）表示 $\mathfrak{P}_{0}(\mathbf{X})$ 上使下列条件成立的最粗拓扑：对 X 的每个非空开（相应地，闭）子集 A，$\mathfrak{P}_{0}(\mathbf{A})$ 在 $\mathfrak{P}_{0}(\mathbf{X})$ 中是开的（相应地，闭的）。证明这两个拓扑一般不可比较，且映射 $x \to \{x\}$ 是 X 到 $\mathfrak{P}_{0}(\mathbf{X})$ 的一个子空间上的同胚，只要后一集合带有拓扑 $\mathcal{G}_{\Omega}, \mathcal{G}_{\Phi}$ 之一。

b) 设 D 是 X 的一个稠密子集。证明 D 的有限非空子集所成的集 $\mathfrak{E}(D)$ 在 $\mathfrak{P}_{0}(X)$ 中对于拓扑 $C_{\Omega}, C_{\Phi}$ 中的每一个都是稠密的。

c) 若 $\mathfrak{P}_{0}(\mathbf{X})$ 按包含关系排序，证明拓扑 $\mathcal{C}_{\Omega}$ 比 $\mathfrak{P}_{0}(\mathbf{X})$ 上的左拓扑（$\S$ 1，习题 2）粗；$\mathbf{A} \in \mathfrak{P}_{0}(\mathbf{X})$ 在拓扑 $\mathcal{C}_{\Omega}$ 中是孤立点，当且仅当 $\mathbf{A} = \{x\}$（其中 $x$ 是 $\mathbf{X}$ 的一个孤立点）；且 $\mathbf{A} \in \mathfrak{P}_{0}(\mathbf{X})$ 在拓扑 $\mathcal{C}_{\Phi}$ 中是孤立点，当且仅当 $\mathbf{X}$ 是有限离散空间且 $\mathbf{A} = \mathbf{X}$。

d) 证明：若 $\mathfrak{P}_0(\mathbf{X})$ 带有拓扑 $\mathcal{C}_{\Omega}$（相应地，$\mathcal{C}_{\Phi}$）且

$$
\mathfrak {P} _ {\mathbf {0}} (\mathbf {X}) \times \mathfrak {P} _ {\mathbf {0}} (\mathbf {X})
$$

带有 $\mathcal{C}_{\Omega}$（相应地，$\mathcal{C}_{\Phi}$）与其自身的积拓扑，则映射 $(\mathbf{M}, \mathbf{N}) \to \mathbf{M} \cup \mathbf{N}$（$\mathfrak{P}_0(\mathbf{X}) \times \mathfrak{P}_0(\mathbf{X})$ 到 $\mathfrak{P}_0(\mathbf{X})$ 中的映射）是连续的。

e) 证明：若 $\mathfrak{P}_{0}(\mathbf{X})$ 带有拓扑 $\mathfrak{T}_{\Phi}$，则映射 $\mathbf{M} \to \overline{\mathbf{M}}$ 是连续的。

$f)$ 设 $\mathbf{X}$, $\mathbf{Y}$ 是两个拓扑空间，$f: \mathbf{X} \to \mathbf{Y}$ 是连续映射。证明：若 $\mathfrak{P}_{0}(\mathbf{X})$ 与 $\mathfrak{P}_{0}(\mathbf{Y})$ 都带有拓扑 $\mathcal{G}_{\Omega}$，且都带有拓扑 $\mathcal{G}_{\Phi}$，则映射 $\mathbf{M} \to f(\mathbf{M})$（$\mathfrak{P}_{0}(\mathbf{X})$ 到 $\mathfrak{P}_{0}(\mathbf{Y})$ 中的映射）是连续的。

g) 设 X, Z 是两个拓扑空间。证明：映射 $f: Z \to \mathfrak{P}_{0}(X)$ 当 $\mathfrak{P}_{0}(X)$ 带有拓扑 $C_{\Omega}$（相应地，$C_{\Phi}$）时连续的必要充分条件是：对 X 的每个闭（相应地，开）子集 A，由 $z \in Z$（满足 $f(z) \cap A \neq \emptyset$ 者）全体所成的集在 Z 中是闭的（相应地，开的）。

## 解答

记 $\Box U=\{M\ne\varnothing:M\subset U\}$、$\Diamond U=\{M:M\cap U\ne\varnothing\}$。于是 $\Omega$ 以 $\Box U$ 为基，$\Phi$ 以 $\Diamond U$ 为子基，其中 $U$ 遍历开集。

**(a)** 在两点离散空间中，$\Box\{x\}$ 非上集，故在 $\Phi$ 中不开；$\Diamond\{x\}$ 非下集，故在 $\Omega$ 中不开。两种基或子基沿 $x\mapsto\{x\}$ 拉回都正好得到 $U$，给所述嵌入。

**(b)** 每个非空 $\Box U$ 含一个 $D$ 的单点。每个非空 $\bigcap_{i=1}^n\Diamond U_i$ 则可从各 $D\cap U_i$ 取一点组成有限集；空交时任取 $D$ 中一点。

**(c)** $\Omega$ 的基元是包含序的下集，故比左拓扑粗。$\Box U$ 是单点当且仅当 $U$ 只有一个点，给 $\Omega$ 的孤立性判据。$\Phi$ 的每个非空开集含 $X$，故唯有 $X$ 可能孤立。若 $\bigcap_i\Diamond U_i=\{X\}$，则任一从各 $U_i$ 选一点所得之有限集等于 $X$，故 $X$ 有限。对各 $x\in X$，$X\setminus\{x\}$ 未落入该交，故至少有一个非空 $U_i=\{x\}$；$X$ 只有一点时也显然离散。反之有限离散时对所有 $\{x\}$ 取 $\Diamond$ 并交即得 $\{X\}$。

**(d)** 并映射下 $\Box U$ 的逆像为 $\Box U\times\Box U$，$\Diamond U$ 的逆像为 $(\Diamond U\times\mathfrak P_0(X))\cup(\mathfrak P_0(X)\times\Diamond U)$，故在各自拓扑下连续。

**(e)** 对开 $U$，$\overline M$ 遇 $U$ 当且仅当 $M$ 遇 $U$，故闭包算子拉回 $\Phi$ 子基元为其自身。

**(f)** 像映射分别把 $\Box U,\Diamond U$ 拉回到 $\Box f^{-1}(U),\Diamond f^{-1}(U)$，连续性随之成立。

**(g)** 对 $\Omega$，令 $C=X\setminus U$，条件 $f(z)\cap C\ne\varnothing$ 的否定即 $f(z)\in\Box U$；对 $\Phi$ 直接有 $f(z)\cap U\ne\varnothing\Longleftrightarrow f(z)\in\Diamond U$。因而恰是开基或开子基的逆像判据。

---
