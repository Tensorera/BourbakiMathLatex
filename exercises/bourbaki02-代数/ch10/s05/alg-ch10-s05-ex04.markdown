## 题面

设 P 为右零的投射 A-模复形，且 n 为满足 $H_{i}(P)=0$ （i&lt; n ）的整数。设 M 为左 A-模，N 为右 A-模。证明我们有 $H^{i}(\mathrm{Homgr}_{\mathbf{A}}(\mathbf{P},\mathbf{M}))=0$ 和 $H_{i}(\mathbf{N}\otimes_{\mathbf{A}}\mathbf{P})=0$ （i&lt; n ），且典范同态

$$
\lambda^ {n}: \mathrm{H} ^ {n} (\operatorname{Homgr} _ {\mathbf {A}} (\mathrm{P}, \mathrm{M})) \rightarrow \operatorname{Hom} _ {\mathbf {A}} \left(\mathrm{H} _ {n} (\mathrm{P}), \mathrm{M}\right), \quad \gamma^ {n}: \mathrm{N} \otimes_ {\mathbf {A}} \mathrm{H} _ {n} (\mathrm{P}) \rightarrow \mathrm{H} _ {n} (\mathrm{N} \otimes_ {\mathbf {A}} \mathrm{P})
$$

都是双射的。

## 解答

从 $P$ 的最低非零次数开始，若该次数 $j<n$，则 $d_{j+1}:P_{j+1}\to P_j$ 满射。因 $P_j$ 投射，该满射分裂，从 $P$ 分出两个相邻次数以恒等为微分的可缩直因子。剩余复形在 $j$ 次为零且逐项投射。重复到 $n$ 次，得与 $P$ 同伦等价的复形 $P''$，其低于 $n$ 的各项为零。若 $P$ 已在低于 $n$ 的各次为零，无需分拆。所给两种构造都保持同伦等价，故低于 $n$ 的同调或上同调为零。

在 $P''$ 中，$H_n(P'')=\operatorname{coker}(P''_{n+1}\to P''_n)$。$\operatorname{Hom}_A(-,M)$ 将这一余核变成核，故给出 $\lambda^n$；$N\otimes_A-$ 的右正合性给出 $\gamma^n$。链同伦等价与循环上限制和张量循环的映射相容，因此是原题所列的典范同态。

---
