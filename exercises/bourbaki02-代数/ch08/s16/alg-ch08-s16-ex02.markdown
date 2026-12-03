## 题面

设 $\varphi : \mathrm{H} \to \mathrm{G}$ 是一个群同态，M 是一个 Z[G]-模，N 是一个 Z[H]-模，并设 $u : \mathrm{M} \to \mathrm{N}$ 是交换群的一个同态。我们说 $\varphi$ 与 $u$ 是相容的，如果我们有 $u(\varphi(h)x) = hu(x)$（对每个 $h \in \mathrm{H}$ 与每个 $x \in \mathrm{M}$）。

a) 对 $n \geqslant 0$，设 $\varphi^{n}: H^{n} \to G^{n}$ 是由 $\varphi$ 诱导的映射；若 $\varphi$ 与 u 相容，则同态 $c \mapsto u \circ c \circ \varphi^{n}$（从 $C^{n}(G, M)$ 到 $C^{n}(H, N)$ 的）把 $Z^{n}(G, M)$ 映入 $Z^{n}(H, N)$，把 $B^{n}(G, M)$ 映入 $B^{n}(H, N)$，从而诱导一个同态 $H^{n}(\varphi, u)$（从 $H^{n}(G, M)$ 到 $H^{n}(H, N)$ 的）。

b) 设 $\psi : \mathrm{K} \to \mathrm{H}$ 是另一个群同态，P 是一个 Z[K]-模，并设 $v: \mathrm{N} \to \mathrm{P}$ 是交换群的一个同态。若 $\varphi$ 与 $u$ 相容，且 $\psi$ 与 $v$ 也相容，则我们有 $\mathrm{H}^n(\varphi \circ \psi, v \circ u) = \mathrm{H}^n(\psi, v) \circ \mathrm{H}^n(\varphi, u)$。

c) 考虑一个交换图

![题图](../../../../ConvertedLatex%28CH%29/02Algebra_ch8/images/part002_92bb4337.jpg)

其中第一行（相应地，第二行）是 Z[G]-模（相应地，Z[H]-模）的一个正合列，且 $u', u, u''$ 与 $\varphi$ 相容。证明图

$$
\begin{array}{l} \dots \longrightarrow \mathrm{H} ^ {n} (\mathrm{G}, \mathrm{M} ^ {\prime}) \longrightarrow \mathrm{H} ^ {n} (\mathrm{G}, \mathrm{M}) \longrightarrow \mathrm{H} ^ {n} (\mathrm{G}, \mathrm{M} ^ {\prime \prime}) \longrightarrow \mathrm{H} ^ {n + 1} (\mathrm{G}, \mathrm{M} ^ {\prime}) \longrightarrow \dots \\ \Biggl \downarrow_ {\mathrm{H} ^ {n} (\varphi , u ^ {\prime})} \qquad \Biggl \downarrow_ {\mathrm{H} ^ {n} (\varphi , u)} \qquad \Biggl \downarrow_ {\mathrm{H} ^ {n} (\varphi , u ^ {\prime \prime})} \qquad \Biggl \downarrow_ {\mathrm{H} ^ {n + 1} (\varphi , u)} \\ \dots \longrightarrow \mathrm{H} ^ {n} (\mathrm{H}, \mathrm{N} ^ {\prime}) \longrightarrow \mathrm{H} ^ {n} (\mathrm{H}, \mathrm{N}) \longrightarrow \mathrm{H} ^ {n} (\mathrm{H}, \mathrm{N} ^ {\prime \prime}) \longrightarrow \mathrm{H} ^ {n + 1} (\mathrm{H}, \mathrm{N} ^ {\prime}) \longrightarrow \dots \end{array}
$$

（其水平各行是习题 1, c) 中定义的长正合列）是交换的。

d) 例：若 H = G，则映射 u 与 $Id_{G}$ 相容当且仅当它是 Z[G]-线性的，且我们有 $\mathrm{H}^{n}(\mathrm{Id}_{\mathrm{G}}, u) = \mathrm{H}^{n}(\mathrm{G}, u)$。若 N 等于 M（赋予一个 Z[G]-模结构，即由 $\varphi$ 诱导的那一个），则同态 $\varphi$ 与 $1_{M}$ 相容；我们用 $\operatorname{Res}^{q} : \mathrm{H}^{q}(\mathrm{G}, \mathrm{M}) \to \mathrm{H}^{q}(\mathrm{H}, \mathrm{M})$ 表示同态 $\mathrm{H}^{q}(\varphi, 1_{\mathrm{M}})$（“限制同态”）。

e) 设 H 是 G 的一个正规子群，并设 $M^{H}$ 是 M 中在 H 下不变的元素所成的子群（赋予由 G 的作用通过取商而诱导的 G/H 的作用）。典范满射 $p: G \rightarrow G/H$ 与典范单射 $j: M^{H} \rightarrow M$ 是相容的；我们用 $\operatorname{Inf}^{q}: \operatorname{H}^{q}(\operatorname{G}/\operatorname{H}, \operatorname{M}^{\operatorname{H}}) \to \operatorname{H}^{q}(\operatorname{G}, \operatorname{M})$ 表示同态 $\operatorname{H}^{q}(p, j)$（“膨胀同态”）。证明序列

$$
0 \to \mathrm{H} ^ {1} (\mathrm{G} / \mathrm{H}, \mathrm{M} ^ {\mathrm{H}}) \xrightarrow {\operatorname{Inf} ^ {1}} \mathrm{H} ^ {1} (\mathrm{G}, \mathrm{M}) \xrightarrow {\operatorname{Res} ^ {1}} \mathrm{H} ^ {1} (\mathrm{H}, \mathrm{M})
$$

是正合的。此外，若 $\mathrm{H}^1 (\mathrm{H},\mathrm{M})$ 为零，则序列

$$
0 \to \mathrm{H} ^ {2} (\mathrm{G} / \mathrm{H}, \mathrm{M} ^ {\mathrm{H}}) \xrightarrow {\operatorname{Inf} ^ {2}} \mathrm{H} ^ {2} (\mathrm{G}, \mathrm{M}) \xrightarrow {\operatorname{Res} ^ {2}} \mathrm{H} ^ {2} (\mathrm{H}, \mathrm{M})
$$

是正合的。

## 解答

a) 令 $T(c)=u\circ c\circ\varphi^n$。在微分第一项用相容性，合并项用 $\varphi(hh')=\varphi(h)\varphi(h')$，得 $dT=Td$，故诱导上同调映射。

b) 上链上先后应用两次预合成及后合成，即预合成 $\varphi\psi$、后合成 $vu$。

c) 横向系数映射在上链层面即交换。若 $c$ 提升 $c''$ 且 $dc=\iota c'$，则 $T(c)$ 提升 $T(c'')$，其微分是 $T(c')$ 在第二行的包含像，故连接箭头亦交换。图的最右竖箭头应使用 $u'$。

d) $\varphi=1$ 时与 $u$ 相容正是 $G$-线性，所得映射与习题 1 相同。第二种把目标 $M$ 看作沿 $\varphi$ 限制的 $\mathbf Z[H]$-模，恒等映射相容，所得上链映射是在所有变元上预合成 $\varphi$。

e) 对一次闭链，若限制是边界，减去同一个全局边界令它在 $H$ 上为零。$f(gh)=f(g)$ 使其因子化到 $G/H$，而正规性及 $f(hg)=hf(g)$ 使其值被 $H$ 固定。若某膨胀闭链为 $(g-1)m$，限制到 $H$ 即得 $m\in M^H$，故膨胀单射。

二次同调描述诱导给定作用的扩张：正规化闭链给出乘法 $(m,g)(n,h)=(m+gn+c(g,h),gh)$，反向取截面得到闭链，换截面加边界。故限制为零恰当扩张 $E\to G$ 在 $H$ 上有截面，令像为 $\widehat H$。由 $H^1(H,M)=0$，任意两个 $H$-截面都被 $M$ 中元素共轭，因为其差是一次闭链。于是正规化子 $J=N_E(\widehat H)$ 映满 $G$（将每个提升用 $M$ 调整），且 $J\cap M=M^H$。商 $J/\widehat H$ 是 $G/H$ 被 $M^H$ 扩张。为每个陪集选该商扩张的截面，再对每个 $g\in G$ 取截面元素在 $J$ 中唯一投到 $g$ 的提升。所得乘法因子正是该商扩张因子的膨胀。这证明限制核等于膨胀像。若某膨胀扩张分裂，用 $M$ 中元素共轭其全局截面使其在 $H$ 上等于典范截面。该截面取值于 $J$，再模 $\widehat H$ 给出原商扩张的截面，故膨胀单射。

---
