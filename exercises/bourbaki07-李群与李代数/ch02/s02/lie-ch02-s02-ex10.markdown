## 题面

**第 10 题**

设 $t$ 是具有一个含 $n$ 个元素的有限基本族的自由李代数，并令 $u$ 是 $l$ 的满射自同态。证明 $u$ 是同构。（写出 $\mathrm{gr}^n(l) = \mathcal{C}^n / \mathcal{C}^{n+1}l$，并以 $\mathrm{gr}^n(u)$ 表示 $\mathrm{gr}^n(l)$ 中由 $u$ 导出的自同态；注意 $\mathrm{gr}^n(u)$ 是满射；由于 $\mathrm{gr}^n(l)$ 是有限秩自由 K-模，推出 $\mathrm{gr}^n(u)$ 是双射，因为 $u$ 的核包含于 $\bigcap_{n} \mathcal{C}^n l$，而该交为 $\{0\}$。）

若 $(y_{1},\ldots ,y_{m})$ 是 l 的生成族，证明 $m\geqslant n$，并证明等号成立当且仅当 $(y_{1},\ldots ,y_{m})$ 是基本族。

## 解答

令 $L$ 为该自由李代数。按括号长度写 $L=\bigoplus_{d\ge1}L_d$，其中 $L_d$ 有有限个 Hall 基元素，因为基本族有限。又 $\mathcal C^rL=\bigoplus_{d\ge r+1}L_d$：一向由括号次数相加，另一向可用 Jacobi 恒等式把括号字写成右嵌套的长度 $d$ 括号和。故 $\operatorname{gr}^r(L)$ 是有限秩自由模，且全体 $\mathcal C^rL$ 的交为零。

满射 $u$ 将每个 $\mathcal C^rL$ 映到自身，因为这些项逐级由括号生成，故它诱导这些分次项上的满射。有限秩自由模上满自同态有右逆，取行列式知其可逆。若 $u(v)=0$，分次注入性先给 $v\in\mathcal C^1L$，再逐级给 $v\in\mathcal C^rL$，从而 $v=0$。故 $u$ 是同构。

若有 $m$ 个生成元，交换化 $L/[L,L]\simeq K^n$ 也由它们生成。对 $K$ 的任一极大理想取剩余域，由维数得 $m\ge n$。若 $m=n$，将原基本族依次送到给定生成元，得到满自同态，由上论为同构，所以新族也是基本族。若该族本来是基本族，同样比较交换化的自由秩得 $m=n$。

---
