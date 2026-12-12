## 题面

设 I 是一个预序集，$(\mathrm{G}_{i})_{i\in\mathrm{I}}$ 是一族群胚。对 I 中每对元素 $(i,j)$（满足 $i\leqslant j$），设 $\varphi_{ji}$ 是从 $G_{i}$ 到 $G_{j}$ 的群胚态射。假设诸 $\varphi_{ji}$ 满足下列条件（参见 E, III, p. 61）：

**(i)** 关系 $i \leqslant j \leqslant k$ 蕴含 $\varphi_{ki} = \varphi_{kj} \circ \varphi_{ji}$；

**(ii)** 对每个 $i \in \mathrm{I}$，$f_{ii}$ 是 $\mathbf{G}_i$ 的恒同态射。

设 G 是族 $(\mathrm{G}_{i})$ 的和群胚；设 H 是族 $(\mathrm{H}_{ji})_{i\leqslant j}$ 的和群胚，其中已令 $H_{ji} = G_{i}$（对每对 $(i,j)$）。设 $\varphi$（相应地，$\psi$）是由族 $(\varphi_{ji})_{i\leqslant j}$（相应地，$(\mathrm{Id}_{\mathrm{G}_{i}})_{i\leqslant j}$）诱导的从 H 到 G 的态射，并设 C 是对 $(\varphi,\psi)$ 的余均衡子。对 $i \in I$，设 $\varphi_{i}$ 是从 $G_{i}$ 到 C 的、由 $G_{i}$ 到 G 的典范态射与 G 到 C 的典范态射复合而成的态射。

**a)** 证明有 $\varphi_j \circ \varphi_{ji} = \varphi_i$（对每对 $(i,j)$，满足 $i \leqslant j$）。b) 证明对每个群胚 D 及每个族 $(g_i)$（其中 $g_i$ 是从 $\mathrm{G}_i$ 到 D 的态射，使得有 $g_j \circ \varphi_{ji} = g_i$（对每对 $(i,j)$，$i \leqslant j$）），存在唯一的群胚态射 $g: \mathrm{C} \to \mathrm{D}$ 使得 $g \circ \varphi_i = g_i$（对所有 $i \in \mathrm{I}$）。

## 解答

记 $j_i:G_i\to G$ 为和群胚包含，$q:G\to C$ 为余均衡子。

**a)** 在 $H$ 的 $(i,j)$ 分量上，$q\varphi=q\psi$ 写成 $qj_j\varphi_{ji}=qj_i$，恰为所求。

**b)** 由和的泛性质，$g_i$ 唯一拼成 $\widetilde g:G\to D$。其相容式逐分量说明 $\widetilde g\varphi=\widetilde g\psi$，故经 $q$ 唯一因子化为 $g:C\to D$，并且 $g\varphi_i=g_i$。任何满足这些式的 $g$ 与 $q$ 复合都须为 $\widetilde g$，因此唯一。此即给定群胚图表的直极限泛性质。

---
