## 题面

对每个群 G，记 $\varepsilon_{\mathbf{G}}: \mathbf{Z}^{(\mathbf{G})} \to \mathbf{Z}$ 为满足 $\varepsilon_{\mathbf{G}}(e_g) = 1$ （对所有 $g \in \mathbf{G}$ ）的环同态；令 $\mathrm{I}_{\mathbf{G}} = \operatorname{Ker}(\varepsilon_{\mathbf{G}})$ 。

a) 证明群 $\mathbf{H}_{1}(\mathbf{G},\mathbf{Z})$ 同构于 $\mathrm{I}_{\mathrm{G}} / \mathrm{I}_{\mathrm{G}}^{2}$ 。

b) 设 $(g_{\iota})_{\iota \in \mathrm{I}}$ 是 G 的一个生成族；证明元素 $(e_{g_{\iota}} - 1)$ ，对于 $\iota \in \mathrm{I}$ ，生成理想 $\mathbf{I}_{\mathbf{G}}$ .

c) 假设族 $(g_{t})_{t\in I}$ 是基本的（I，第 86 页）。证明 $(e_{g_t} - 1)_{t\in I}$ 是左 $\mathbf{Z}^{(G)}$ -模 $I_G$ 的一个基。

## 解答

写 $A=\mathbb Z[G]$、$I=I_G$。

**(a)** 对 $0\to I\to A\to\mathbb Z\to0$ 用 $\mathbb Z\otimes_A-$ 的长列。因 $A$ 自由而 $I\to A\to\mathbb Z$ 为零，得到
$$
H_1(G,\mathbb Z)=\operatorname{Tor}_1^A(\mathbb Z,\mathbb Z)
\simeq \mathbb Z\otimes_A I=I/I^2.
$$
它也等同于 $G_{\rm ab}$：$g\mapsto g-1\bmod I^2$ 为同态，其逆由 $\sum a_g g\mapsto\sum a_g[g]$ 在 $I$ 上给出，因 $(g-1)(h-1)$ 映为零。

**(b)** $I$ 由全部 $g-1$ 在加法上生成。恒等式 $gh-1=(g-1)+g(h-1)$ 和 $g^{-1}-1=-g^{-1}(g-1)$ 表明，题给元素已生成 $I$ 作为左理想，因此也生成它作为双侧理想。

**(c)** 以 $G$ 为顶点，取从 $g$ 到 $gg_t$ 的定向边。自由基的约化字性质说明其无向图连通且为树：约化的非空边路不能返回起点。有限支撑的边链边界映射到 $\mathbb Z[G]$，把这条边送到 $g(g_t-1)$。若有限支撑边链非零，其支撑森林有叶顶点，此点处的边界系数非零，故边界映射单射。其像按 (b) 是 $I$。边链是以从 $1$ 出发的这些边为基的自由左 $A$-模，得到所求。

---
