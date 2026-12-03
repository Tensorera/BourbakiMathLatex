## 题面

\* 假设体 K 对一个离散赋值 $v$（设为赋值的）是完备的（参看 VIII, 第 272 页的习题 12）；用 A 表示 $v$ 的环，用 $\kappa$ 表示它的剩余域。同态 $r_{\kappa / \mathrm{A}}: \mathrm{Br}(\mathrm{A}) \to \mathrm{Br}(\kappa)$ 是双射（习题 14）；用 $\iota: \mathrm{Br}(\kappa) \to \mathrm{Br}(\mathrm{K})$ 表示同态 $r_{\mathrm{A / K}} \circ r_{\kappa / \mathrm{A}}^{-1}$。

a) 设 L 是 K 的一个有限次非分歧伽罗瓦扩张（伽罗瓦群为 G）。设 B 是扩张 v 的赋值 $v_{L}$ 的赋值环，并设 $\kappa_{L}$ 是它的剩余域。同态 $\iota$ 诱导一个同态 $\iota_{\mathrm{L}} : \mathrm{Br}(\kappa_{\mathrm{L}}/\kappa) \to \mathrm{Br}(\mathrm{L}/\mathrm{K})$。构造一个分裂正合列

$$
0 \to \mathrm{Br} (\kappa_ {\mathrm{L}} / \kappa) \xrightarrow {\iota_ {\mathrm{L}}} \mathrm{Br} (\mathrm{L} / \mathrm{K}) \to \mathrm{H} ^ {2} (\mathrm{G}, \mathbf {Z}) \to 0,
$$

其中 Z 赋予 G 的平凡作用（注意 Z[G]-模的正合列 $0 \rightarrow B^{*} \rightarrow L^{*} \xrightarrow{v_{L}} Z$ 是分裂的，并利用习题 14）。

b) 设 G 是一个群。利用正合列 $0 \rightarrow Z \rightarrow Q \rightarrow Q/Z \rightarrow 0$，证明习题 1 的连接同态诱导一个从 $\operatorname{Hom}(G, \mathbf{Q}/\mathbf{Z})$ 到 $\mathrm{H}^{2}(\mathrm{G}, \mathbf{Z})$ 的同构。

c) 由此得出我们有一个分裂正合列

$$
0 \to \mathrm{Br} (\kappa) \stackrel {\iota} {\to} \mathrm{Br} (\mathrm{K}) \to \Xi (\mathfrak {g}, \mathbf {Q} / \mathbf {Z}) \to 0,
$$

其中 g 是 $\kappa$ 的一个可分闭包在 $\kappa$ 上的伽罗瓦群，而 $\Xi(\mathfrak{g})$ 是从 g 到 Q/Z（赋予离散拓扑）的连续同态所成的群（利用 VIII, 第 272 页的习题 12 以及每个 $\kappa$ 的有限伽罗瓦扩张都是 K 的一个非分歧有限伽罗瓦扩张的剩余域扩张（在相差一个同构的意义下唯一）这一事实，过渡到正向极限）。

$d$ ) 由此推出 $\operatorname {Br}(\mathrm{K}) = \{0\}$（若 $\kappa$ 是代数闭的）。

e) 假设体 $\kappa$ 是有限的，换句话说，K 是一个 p-adic 体或一个有限域上的形式幂级数体的有限扩张。构造一个从 $\mathrm{Br}(\mathrm{K})$ 到 $Q/Z$ 的同构。\*

## 解答

a) 用 $r_{K/A}$（原题 $\iota$ 中的分子分母应调换）。非分歧 Galois 扩张中 $G\simeq\operatorname{Gal}(\kappa_L/\kappa)$，且 $A$ 的同一个单值化元 $\varpi$ 仍为 $B$ 的单值化元。故 $L^\times\simeq B^\times\times\mathbf Z$ 为 $G$-模同构，分裂由 $n\mapsto\varpi^n$ 给出。用习题 7、13(c)、14(e)，其二次同调分别识别为 $\operatorname{Br}(L/K)$、$\operatorname{Br}(\kappa_L/\kappa)$ 和 $H^2(G,\mathbf Z)$，包含对应 $\iota_L$。这给所述分裂列。

b) 此处应假设 $G$ 有限（本习题所用的群都有限）。有限群在平凡系数 $\mathbf Q$ 上的正次数同调为零，由除以 $|G|$ 取平均（或习题 4(f)）。故连接同构为 $H^1(G,\mathbf Q/\mathbf Z)=\operatorname{Hom}(G,\mathbf Q/\mathbf Z)\simeq H^2(G,\mathbf Z)$。任意群的说法不成立：$G=\mathbf Z$ 有长度一的自由分解，$H^2(G,\mathbf Z)=0$，但同态群非零。

c) 按题引 §14 习题 12(c)、(d)，这里须有剩余域 $\kappa$ **完美**，或将中项限制为由有限非分歧扩张分裂的类。对该子群，有限 Galois 剩余扩张与有限非分歧 Galois 扩张对应。对 a) 取正向极限，同一个 $\varpi$ 给出相容分裂。左边极限为 $\operatorname{Br}(\kappa)$，右边由 b) 识别为连续特征群，因为每个到离散 $\mathbf Q/\mathbf Z$ 的连续同态由有限商给出。若 $\kappa$ 完美，§14 习题 12(d) 保证每个中心除代数有非分歧极大子域，将其放入有限非分歧 Galois 扩张即可分裂，故中项为整个 $\operatorname{Br}(K)$。

若无完美性，取 $\kappa=\mathbf F_p(u)$、$K=\kappa((t))$，取 $y^p-y=t^{-1}$ 的循环扩张及循环代数参数 $u$。在任何有限非分歧扩张中，方程仍给全分歧扩张（根的赋值为 $-1/p$），而剩余域是 $\kappa$ 的可分扩张，$u$ 在其中仍无 $p$ 次根。单位范数的剩余必为 $p$ 次幂，所以循环代数从未分裂，不能纳入上述极限。

d) 代数闭的 $\kappa$ 完美，其 Brauer 群及绝对 Galois 群皆为零，故由 c) 得 $\operatorname{Br}(K)=0$。

e) 有限 $\kappa$ 的 Brauer 群为零（习题 10），绝对 Galois 群由算术 Frobenius 拓扑生成，等同于 $\widehat{\mathbf Z}$。连续特征在此生成元上求值与 $\mathbf Q/\mathbf Z$ 同构，因为每个值都有有限阶并唯一延拓。配合 c) 给所求同构。

---
