## 题面

¶ 假设双代数 B 允许一个逆 i（参见 III，第 198 页，习题 4）。设 M 和 N 为 B-模。k-模 M ⊗k N（相应地，Homk(M, N)）具有 B ⊗k B-模（相应地，B ⊗k B°-模）的自然结构；我们用由同态 c（相应地，(1B ⊗ i) ∘ c）导出的 B-模结构赋予它。

a) 证明同态 u（习题 10）定义了一个次数为零的分次同态

$$
\cup : \mathrm{H} ^ {*} (\mathbf {B}, \gamma ; \operatorname{Hom} _ {k} (\mathbf {M}, \mathbf {N})) \otimes_ {k} \mathrm{H} ^ {*} (\mathbf {B}, \gamma ; \mathbf {M}) \rightarrow \mathrm{H} ^ {*} (\mathbf {B}, \gamma ; \mathbf {N}).
$$

b) 设 $0 \to M \to R_n \to \cdots \to R_1 \to k \to 0$ 是 B-模的一个正合列，其中 $R_i$ 是投射的（$1 \leqslant i \leqslant n$）；设 $\theta$ 为其在 $\operatorname{Ext}_B^n(k, M) = H^n(B, \gamma; M)$ 中的类。证明对于 $p \geqslant 1$ ，映射 $x \mapsto x \cup \theta$ 是一个 $k$ -同构，从 $H^p(B, \gamma; \operatorname{Hom}_k(M, N))$ 到 $H^{p+n}(B, \gamma; N)$ 上。

（证明这个映射经由

$$
\mathrm{H} ^ {p} (\mathrm{B}, \gamma ; \operatorname{Hom} _ {k} (\mathrm{M}, \mathrm{N})) \rightarrow \operatorname{Ext} _ {\mathrm{B}} ^ {p} (\mathrm{M}, \mathrm{N}) \xrightarrow {\theta} \operatorname{Ext} _ {\mathrm{B}} ^ {p + n} (k, \mathrm{N}).
$$

c) 设 G 为一个群，N 为一个 $\mathbf{Z}^{(G)}$ -模。设 F 为一个自由群， $p: F \to G$ 一个满同态，R = Ker( $p$ ), $\overline{R} = R/(R, R)$ , $\overline{F} = F/(R, R)$ 。该扩张 $\overline{R} \to \overline{F} \to G$ 定义了一个类 $\varepsilon \in H^2(G, \overline{R})$ ；证明映射 $x \mapsto x \cup \varepsilon$ 从 $H^p(G, \operatorname{Hom}_{\mathbf{Z}}(\overline{R}, N))$ 到 $H^{p+2}(G, N)$ 是一个同构（$p \geqslant 1$ ；利用习题 3，d)，第 179 页）。

## 解答

**a)** 记逆映射（antipode）为 $S$，则对角作用写作
$$
b\cdot f(m)=\sum b_{(1)}f(S(b_{(2)})m).
$$
评价映射 $\operatorname{Hom}_k(M,N)\otimes_k M\to N$ 为 $B$-线性。确实对 $b$ 作用展开后得到 $\sum b_{(1)}f(S(b_{(2)})b_{(3)}m)=b f(m)$，由逆与余单位恒等式。先用上一题的杯积再施评价，给出所述分次映射。

**b)** 因 $B$ 在 $k$ 上投射，每个 $R_j$ 亦然。原序列从最右的 $k$ 起逐次在 $k$ 上分裂，每个核因此投射，特别 $M$ 在 $k$ 上投射。若 $P$ 是 $k$ 的 $B$-投射分解，则 $P\otimes_k M$ 对角作用下是 $M$ 的 $B$-投射分解。正合性由 $k$-平坦性。投射性可对自由项检查：$B\otimes M$ 的左正则作用与对角作用由
$$
b\otimes m\longmapsto\sum b_{(1)}\otimes b_{(2)}m
$$
同构，逆为将第二作用换成 $S$。又左正则作用的 $B\otimes M$ 因 $M$ 在 $k$ 上投射而在 $B$ 上投射。对直因子即得一般情形。

由评价伴随，
$$
\operatorname{Hom}_B(P,\operatorname{Hom}_k(M,N))
\simeq\operatorname{Hom}_B(P\otimes_k M,N),
$$
从而左方上同调是 $\operatorname{Ext}_B^\bullet(M,N)$。在此同构下，沿对角作外积、再评价的杯积 $x\cup\theta$ 是先施 $\theta:k\to M[n]$ 再施 $x:M\to N[p]$ 的 Yoneda 复合。可用链提升验证：在第二因子代入 $\theta$ 的代表并保持第一分解，经对角得到到 $(P\otimes M)[n]$ 的链提升；随后用评价伴随的上链正给此式。与原 $n$ 步扩张复合是标准维数移位：拆成 $n$ 个短正合列，每个中项投射，故其长正合列在正度给出连接同构。故 $p\ge1$ 时为所求同构。

**c)** 对自由生成集 $T$，自由群覆盖图的顶点可识别为 $G$、有向边为 $(g,t)$（$t\in T$），边界是 $g\,p(t)-g$。这是一点带 $T$ 条环的图的正规覆盖，基本群为 $R$，所以其第一链同调是 $R_{\rm ab}$。由图连通和边界公式得到 $\mathbf Z[G]$-模正合列
$$
0\to R_{\rm ab}\to\mathbf Z[G]^{(T)}\to\mathbf Z[G]\to\mathbf Z\to0,
$$
中间两项自由。为核对其类，选每个 $g$ 的自由群提升 $s(g)$，令 $C_g$ 为该词在覆盖图中从 $1$ 到 $g$ 的路径链。用 bar 分解比较到该列，度二的缺陷为 $C_g+gC_h-C_{gh}$。它代表 $R_{\rm ab}$ 中 $s(g)s(h)s(gh)^{-1}$ 的类，正是群扩张的因子上循环。因此其类为 $\varepsilon$（若统一改用相反的延拓类符号，连接同构只差一个负号）。应用 b) 于 $n=2$ 即得同构。

---
