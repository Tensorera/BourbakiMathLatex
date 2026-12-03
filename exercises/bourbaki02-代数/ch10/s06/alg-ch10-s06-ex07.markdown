## 题面

设 G 是 n 阶循环群，M 是一个 $\mathbf{Z}^{(G)}$ -模， $\sigma$ 是 G 的一个生成元。记 N 为 M 中由元素 $\sum_{g\in G}e_{g}$ 的 $\mathbf{Z}^{(G)}$ 给出的乘法。证明 Z-模 $\mathrm{H}^{0}(\mathrm{G},\mathrm{M})$ （相应地， $\mathrm{H}_{0}(\mathrm{G},\mathrm{M})$ ）同构于 Ker

于 $(1 - \sigma_{\mathbf{M}})$ （相应地，Coker $(1 - \sigma_{\mathbf{M}})$ ）；对奇数的 $q$ ，群 $\mathrm{H}^q (\mathrm{G},\mathrm{M})$ 和 $\mathrm{H}_{q + 1}(\mathrm{G},\mathrm{M})$ 同构于 Ker N/Im $(1 - \sigma_{\mathbf{M}})$ ；对偶数的 $q$ $\geqslant 2$ ， $\mathrm{H}^q (\mathrm{G},\mathrm{M})$ 和 $\mathrm{H}_{q - 1}(\mathrm{G},\mathrm{M})$ 同构于 Ker $(1 - \sigma_{\mathbf{M}}) / \mathrm{Im}$ N。（利用第 178 页练习 1。）

## 解答

令 $A=\mathbb Z[G]$，$D=1-\sigma$，$S=\sum_{g\in G}g$。在基 $1,\sigma,\ldots,\sigma^{n-1}$ 上，$\ker D=\mathbb Z S=\operatorname{im}S$，而 $Sa=\varepsilon(a)S$，从而 $\ker S=\ker\varepsilon=\operatorname{im}D$（任意和为零的系数向量是循环相邻差的和）。故
$$
\cdots\xrightarrow{D} A\xrightarrow{S}A\xrightarrow{D}A
\xrightarrow{\varepsilon}\mathbb Z\to0
$$
是标准的交替自由分解，其中 $d_1=D,\ d_2=S$。它同时可作为左右分解。应用 Hom 后得到 $M\xrightarrow{D}M\xrightarrow{N}M\to\cdots$；应用张量后，$d_1=D,d_2=N$ 且交替。于是零次上同调是 $\ker D$、零次同调是 $\operatorname{coker}D$。奇数上次数及正偶数同调次数给 $\ker N/\operatorname{im}D$；正偶数上次数及奇数同调次数给 $\ker D/\operatorname{im}N$，即题列各式。

---
