## 题面

设 K 是可度量化紧空间，μ 是 K 上的正测度，f 是 K 到 Hausdorff 拓扑空间 E 中的 μ-可测映射。用 I（相应地 U）表示 E 中由这样的 y 组成的子集：$\stackrel{-1}{f(y)}$ 是无限集（相应地不可数集）。

**a)** 证明 K 中存在 $\mu$ -可测集 H，使得 $f(\mathrm{H}) = \mathrm{I}$ ，且对每个 $y \in \mathrm{E}$ ，$\stackrel{-1}{f(y)} \cap \mathbb{C}\mathrm{H}$ 是有限集。（设 $(\mathrm{K}_n)$ 是 K 中紧子集的递增序列，使得 $f$ 在每个 $\mathrm{K}_n$ 上的限制连续，且诸 $\mathrm{K}_n$ 之并 F 的余集 N 是 $\mu$ -可忽略的；对每个 $k > 1$ ，设 $\mathrm{B}_k$ 是 E 中由这样的 $y$ 组成的子集：$\mathrm{F} \cap \stackrel{-1}{f(y)}$ 至少含 $k$ 个不同的点，并设 $\mathrm{A}_k = \mathrm{F} \cap \stackrel{-1}{f(\mathrm{B}_k)}$ ；取 H 为集合 $\mathrm{A} = \bigcap_k \mathrm{A}_k$ 与集合 $\mathrm{N} \cap \stackrel{-1}{f(\mathrm{I})}$ 之并，并利用习题 9。）

**b)** 设 $\mathfrak{F}$ 是由这样的 $\mu$ -可测集 $M \subset H$ 组成的集：$M \cap f(y)$ 对每个 $y \in E$ 都是有限集；设 $\alpha$ 是测度 $\mu(M)$ ( $M \in \mathfrak{F}$ )的上确界；存在集合的递增序列 $(\mathrm{M}_n)$ （ $\mathfrak{F}$ 中的），使得 $\lim_{n\to \infty}\mu (\mathrm{M}_n) = \alpha$ 。设 $\mathrm{P} = \bigcup_{n}\mathrm{M}_{n}$

并设 $S$ 是 $H \cap \mathbb{C}P$ 关于等价关系 $f(x) = f(y)$ 的可测截面（定理 3）；证明 $\mu(S) = 0$ 。

**c)** 证明存在 $\mu$ -可忽略集 $Z \subset K$ ，使得 $f(Z) = U$ ，且对每个 $\varepsilon > 0$ ，存在 $\mu$ -可测集 $L \subset K$ ，使得 $\mu(L) \leqslant \varepsilon$ 且 $f(L) = I$ （注意 $f(H \cap \mathbb{C}M_n) = I$ 对每个 $n$ 成立，且 $U \subset f(S)$ ）。

## 解答

**a)** 取递增的 Lusin 紧片 $K_n$，其并 $F$ 的余集 $N$ 为零测。对 $k\ge1$，$F$ 内至少有 $k$ 个原像点的标签集 $B_k$ 是在各 $K_n$ 作同样定义所得集合的并，依习题 9 为可数紧集并。于是 $A=F\cap f^{-1}(\bigcap_kB_k)$ 可测。取 $H=A\cup(N\cap f^{-1}(I))$。若纤维在 $F$ 内已无穷，所有 $F$ 内的点都在 $A$；若其在 $F$ 内有限而纤维无穷，$N$ 内的点都由第二项收集。故 $f(H)=I$，且每个纤维在 $K\setminus H$ 中仅余有限点。

**b)** 以集合的有限并使逼近上确界的序列 $M_n$ 递增，令 $P=\bigcup_n M_n$。$H\setminus P$ 的截面可由定理 3（用该子集中的可数 Lusin 紧片，再在零测余集内补遗漏的类）取得。设为 $S$。$S$ 每个纤维至多取一点，故 $M_n\cup S$ 仍属于 $\mathfrak F$，且 $\mu(M_n)+\mu(S)\le\alpha$，取极限得 $\mu(S)=0$。

**c)** $K\setminus H$ 在各纤维内有限，$P$ 在各纤维内至多可数。因此每个不可数纤维都与 $H\setminus P$ 交，取 $Z=S\cap f^{-1}(U)$ 即得 $f(Z)=U$，且 $Z$ 零测。给定 $\varepsilon$，取 $n$ 使 $\mu(P\setminus M_n)\le\varepsilon$，并令 $L=S\cup(P\setminus M_n)$。每个无穷纤维若与 $H\setminus P$ 相交则已由 $S$ 代表；其余纤维在 $H$ 中仍无穷且全在 $P$ 中，去掉有限个 $M_n$ 点后仍有代表。因此 $f(L)=I$。

---
