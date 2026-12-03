## 题面

¶ 设 G 是一个群，H 是 G 的一个子群。对任何 Z[H]-模 N，用 $\widetilde{N}$ 表示群 $\operatorname{Hom}_{\mathbf{Z}[H]}(\mathbf{Z}[G], N)$（赋予由 Z[G] 上的右 Z[G]-模结构诱导的一个 Z[G]-模结构）。

a) 证明 $\widetilde{\mathbf{N}}$ 可与一个 $\mathbf{Z}[\mathrm{G}]$-子模等同起来，即 $\mathcal{F}(\mathrm{G},\mathrm{N})$（习题 3）中由映射 $f$ 所组成的、满足 $f(hg) = hf(g)$（对每个 $h\in \mathrm{H}$ 与每个 $g\in \mathrm{G}$）的那个子模。若 $\mathrm{A}$ 是一个交换群，则 $\mathbf{Z}[\mathrm{G}]$-模 $\widetilde{\mathcal{F}(\mathrm{H},\mathrm{A})}$ 典范同构于 $\mathcal{F}(\mathrm{G},\mathrm{A})$。

b) 设 $0 \rightarrow N' \stackrel{i}{\rightarrow} N \stackrel{p}{\rightarrow} N'' \rightarrow 0$ 是 Z[H]-模的一个正合列；序列

$$
0 \longrightarrow \widetilde {\mathrm{N}} ^ {\prime} \xrightarrow {\operatorname{Hom} (1 , i)} \widetilde {\mathrm{N}} \xrightarrow {\operatorname{Hom} (1 , p)} \widetilde {\mathrm{N}} ^ {\prime \prime} \longrightarrow 0
$$

是正合的（注意 $\mathbf{Z}[\mathrm{H}]$-模 $\mathbf{Z}[\mathrm{G}]$ 是自由的）。

c) 设 $u_{N} : \widetilde{N} \to N$ 是映射 $f \mapsto f(1)$；它与典范单射 $i : H \to G$ 相容（习题 2）。证明同态

$$
\mathrm{H} ^ {q} (i, u _ {\mathrm{N}}): \mathrm{H} ^ {q} (\mathrm{G}, \widetilde {\mathrm{N}}) \to \mathrm{H} ^ {q} (\mathrm{H}, \mathrm{N})
$$

对每个 $q \geqslant 0$ 是双射（先处理 q = 0 的情形，然后利用上述结果、习题 3, c) 以及习题 2, c)，对 q 作归纳法推理）。

d) 假设 H 在 G 中有有限指标 n。设 M 是一个 Z[G]-模，我们通过限制标量把它看作一个 Z[H]-模。设 $f \in \widetilde{M}$；元素 $g^{-1}f(g)$ 只依赖于 g 的右陪集 Hg。令 $\pi(f) = \sum_{Hg \in H \setminus G} g^{-1}f(g)$。证明 $\pi$ 是一个 Z[G]-线性同态（从 $\widetilde{M}$ 到 M 的）。对任何整数 $q \geqslant 0$，用 $\operatorname{Cor}^{q}: \mathrm{H}^{q}(\mathrm{H}, \mathrm{M}) \to \mathrm{H}^{q}(\mathrm{G}, \mathrm{M})$ 表示同态 $\mathrm{H}^{q}(\pi) \circ \mathrm{H}^{q}(i, u_{\mathrm{M}})^{-1}$（“余限制同态”）。

e) 证明自同态 $Cor^{q} \circ Res^{q}$（$H^{q}(G, M)$ 的）是乘以 n 的映射（先处理 q = 0 的情形，然后按 c) 的证明中的做法处理一般情形）。

f) 假设 G 是有限的；证明对每个 Z[G]-模 M 与每个整数 $q \geqslant 1$，群 $\mathrm{H}^{q}(\mathrm{G}, \mathrm{M})$ 被 G 的阶零化。

## 解答

a) 同态由对 $G$ 中基元的值决定，$H$-线性恰是 $f(hg)=hf(g)$，作用为 $(kf)(g)=f(gk)$。当 $N=\mathcal F(H,A)$，令 $F(g)=f(g)(1)$；反向令 $f(g)(h)=F(hg)$，即得 $G$-同构。

b) $\mathbf Z[G]$ 作为左 $\mathbf Z[H]$-模，以各 $Hg$ 的代表为自由基，故 $\operatorname{Hom}(\mathbf Z[G],-)$ 正合。

c) $G$-不变的 $f$ 必为常值，其值在 $N^H$，故 $q=0$ 得同构。用习题 3 的嵌入 $N\to\mathcal F(H,N)$，余核记为 $N_1$。中间模在 $H$ 上正次数无上同调；共诱导后，a) 表明也在 $G$ 上正次数无上同调。比较两条自然的长正合列，$q=1$ 的映射识别为两个零次余核之间的同构；$q>1$ 的映射经连接同构识别为 $N_1$ 的 $q-1$ 次映射。归纳即得。

d) 由 $f(hg)=hf(g)$，$g^{-1}f(g)$ 与陪集代表无关。对 $k\in G$，取 $g'=gk$ 置换陪集，有 $\pi(kf)=\sum g^{-1}f(gk)=k\sum (g')^{-1}f(g')=k\pi(f)$。

e) 令 $j(m)(g)=gm$，则 $j$ 为 $G$-线性，且 $u_Mj=1$。故限制可写成先 $H^q(j)$ 再用 c) 的同构，余限制复合后为 $H^q(\pi j)=H^q(n\,1)=n\,1$。

f) 取 $H$ 为平凡群，其正次数上同调为零，故由 e) 得乘 $|G|$ 为零。

---
