## 题面

¶ 我们保留前一习题的记号。设 H 是 G 的一个子群。

(a) 设 $R_{H}$ 为 G 中满足 $hT \cap T = \varnothing$ （若 $h \in H, h \neq e$ ）的 S-连通子集 T 组成的集合。证明 $R_{H}$ 按包含关系是归纳的。

(b) 设 Y 为 $R_{H}$ 的一个极大元。证明 $G = \bigcup_{h \in H} hY$ ，换言之，Y 是模 H 的右陪集的一个代表系。（若 $G' = \bigcup hY$ 不同于 G，证明存在 $x \in G'$ 与 $y \in Y$ ，二者是 S-邻元，并由此推出 $Y \cup \{x\}$ 属于 $R_{H}$ 。）

(c) 设 $S_{H}$ 为由使 Y 与 hY 相邻的元素 $h \in H$ 组成的集合。它是 H 的一个对称子集。证明元素 $h \in H$ 属于 $S_{H}$ 当且仅当 $h \neq e$ 且存在 $y, y' \in Y, s \in S$ 使得 $ys = hy'$ 。

证明 $S_{H}$ 生成 H。（若 $H'$ 是由 $S_{H}$

生成的 H 的子群，证明 $\bigcup_{h\in H'}hY$ 是 G 的一个连通 S-分量。）通过 § 4 习题 14 得到这一结果。

(d) 设 $X_{H}$ 为 $S_{H}$ 的一个子集，使得 $S_{H}$ 是 $X_{H}$ 与 $X_{H}^{-1}$ 的不交并（证明这样的子集存在）。

证明 $X_{H}$ 是 H 的一个基本族，特别地，H 是自由群（“尼尔森–施赖尔定理”）。（将习题 18(c) 的判据应用于 H 及 $S_{H}$ ，注意 H 的两个元素 h 与 $h'$ 是 $S_{H}$ -邻元当且仅当 hY 与 $h'Y$ 是 G 的相邻子集。利用习题 19(d) 证明 $S_{H}$ 满足习题 18(c) 中的条件 (ii)。）

(e) 设 $d = (\mathbf{G}:\mathbf{H}) = \operatorname{Card}(\mathbf{Y})$ 。假设 $d$ 是有限的。证明：

$$
\begin{array}{l l} \operatorname{Card} (\mathbf {X} _ {\mathrm{H}}) = \operatorname{Card} (\mathbf {X}) = \operatorname{Card} (\mathbf {G}) & \text { if } \operatorname{Card} (\mathbf {X}) \text { is   infinite } \\ \operatorname{Card} (\mathbf {X} _ {\mathrm{H}}) = 1 + d (\operatorname{Card} (\mathbf {X}) - 1) & \text { if } \operatorname{Card} (\mathbf {X}) \text { is   finite }. \end{array}
$$

（设 T 是 G 的一个非空 S-连通有限子集，T'（相应地 T''）是其第一个元素（相应地两个元素）属于（相应地都属于）T 的 S-相邻元素的有序对组成的集合。Card(T') = 2Card(X)Card(T)，且应通过对 Card(T) 作归纳证明

$$
\operatorname{Card} \left(\mathrm{T} ^ {\prime \prime}\right) = 2 \operatorname{Card} (\mathrm{T}) - 2.
$$

将结果应用于 T = Y，注意 $S_{H}$ 与 $T' - T''$ 等势。

## 解答

记 $S$ 的邻接图为 $\mathcal T$，它由习题 19 是树。左平移保持邻接关系。

**(a)** 若 $\mathcal C\subseteq R_H$ 是包含链，任何两点属于其中同一个集合，因而并集连通。若 $T=\bigcup_{U\in\mathcal C}U$ 且 $z,hz\in T$，它们也在同一个 $U$，所以必有 $h=e$。该并集属于 $R_H$。空链可以用任一单点集作上界。由 Zorn 引理，极大元存在且非空。

**(b)** 各 $hY$ 两两不交。若 $G'=\bigcup_{h\in H}hY\ne G$，连通性给出一条边从 $hy\in G'$ 到 $z\notin G'$，其中 $h\in H,y\in Y$。左乘 $h^{-1}$ 得 $y$ 邻接 $x=h^{-1}z$，且 $x\notin G'$，因为 $G'$ 在 $H$ 下稳定。题面提示中的 $x$ 应取在 $G'$ 之外。新点 $x$ 所在的右陪集 $Hx$ 未被 $Y$ 代表，故 $Y\cup\{x\}$ 仍属于 $R_H$，与极大性矛盾。因此各 $hY$ 划分 $G$，亦即每个右陪集恰有一个 $Y$ 中的代表。

**(c)** 若 $h\ne e$，$Y$ 和 $hY$ 相邻恰在有边 $y\longleftrightarrow hy'$ 时成立，等价于有 $s\in S$ 使 $ys=hy'$。左乘 $h^{-1}$ 得相邻性关于 $h\mapsto h^{-1}$ 对称，所以 $S_H=S_H^{-1}$。设 $K=\langle S_H\rangle$。从 $kY$ 出发的边若离开该块，则另一端在 $khY$，其中 $h\in S_H$，由左乘 $k^{-1}$ 和刚证的判据可见。因此 $\bigcup_{k\in K}kY$ 不存在通向其补集的边，且非空。$\mathcal T$ 连通，所以它就是全群。由划分知 $K=H$。等价的 Schreier 生成公式是沿任一从 $Y$ 中一点到其 $h$ 倍的链依次取右陪集代表 $y_i$，将每一步写成 $y_i s_i=h_i y_{i+1}$。相乘后 $h$ 就是各 $h_i$ 的积，且每个 $h_i$ 属于 $S_H\cup\{e\}$。

**(d)** 自由群无非平凡有限阶元素。事实上，非空既约字可逐次去掉互逆的首尾字母而写成 $v w v^{-1}$，其中 $w$ 非空且首尾不互逆，故其正次幂连接后仍是非空既约字。因此 $S_H$ 没有阶 $2$ 元素，可以从每一对 $\{h,h^{-1}\}$ 选一个得到 $X_H$。对不同的 $h,h'\in H$，$h,h'$ 是 $S_H$ 邻元恰当 $hY,h'Y$ 相邻。若 $S_H$ 邻接图有由互异顶点形成的闭圈，相应相邻连通块在 $\mathcal T$ 中形成习题 19(d) 所禁止的圈。习题 18(c) 因此给出 $X_H$ 自由，由 (c) 知它生成 $H$，即为自由基。

**(e)** 有限连通子树 $T$ 有 $|T|-1$ 条内部边。可从只有一个顶点的情形开始，每次去掉一个叶子，叶子可取为一条最长简单路径的端点，进行归纳。于是内部有向边有 $2|T|-2$ 条，而从 $T$ 出发的有向边共有 $2|X||T|$ 条。令 $T=Y$。由 (c)，每条从 $Y$ 指向外面的边指定一个 $h\in S_H$，每个这样的 $h$ 都出现，且由习题 19(c) 两块间至多一条边，所以这是双射。

若 $|X|$ 有限，$2|X_H|=|S_H|=2d|X|-2(d-1)$，即所求公式。若 $|X|$ 无限，减掉有限条内部边不改变基数，得 $|S_H|=|X|$，再由成对取代表得 $|X_H|=|X|$。习题 14(a) 给出 $|G|=|X|$。

---
