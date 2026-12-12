## 题面

设 A 与 B 为拓扑空间，$u\colon\mathrm{A}\to\mathrm{B}$ 为连续映射。对 B 上每个层 $\mathcal{F}$ 与每个元素 $s\in\mathcal{F}(\mathrm{B})$ ，以 $s_{\mathrm{A}}$ 表示 $(u^{*}\mathcal{F})(\mathrm{A})$ 中由 $s$ 得到的元素。

**a)** 设 $\mathcal{F}$ 为 B 上的层，$s$ 与 $s'$ 为 $\mathcal{F}$ 在 B 上的截面。我们假设对 B 的开子集的每对 $(\mathrm{U},\mathrm{U}')$ ，若 $u^{-1}(\mathrm{U}) = u^{-1}(\mathrm{U}')$ ，则有 $\mathrm{U} = \mathrm{U}'$ 。证明 $s = s'$ （若 $s_{\mathrm{A}} = s_{\mathrm{A}}'$ ）。

**b)** 证明 $s = s'$ （若 $u$ 满射且 $s_{\mathrm{A}} = s_{\mathrm{A}}'$ ）。

我们现在假设：对 B 上每个层 $\mathcal{F}$ 与每对截面 $(s,s')$ （$\mathcal{F}$ 在 B 上的，满足 $s_{\mathrm{A}} = s_{\mathrm{A}}^{\prime}$ ），有 $s = s'$ 。

**c)** 假设 B 是 T1 拓扑空间（即 B 的单点子集是闭集，参见 TG, I, 第 100 页, §8, 习题 1）。证明 u 是满射。

$d)$ 证明对 B 的开子集的每对 $(\mathrm{U},\mathrm{U}^{\prime})$ ，若 $u^{-1}(\mathrm{U}) = u^{-1}(\mathrm{U}^{\prime})$ ，则有 $\mathrm{U} = \mathrm{U}^{\prime}$ 。

**e)** 我们取 B 为拓扑空间 $\{1,2\}$ ，其开集为 $\varnothing$ 、$\{1\}$ 与 $\{1,2\}$ 。证明若 s 与 $s'$ 是 B 上层 F 的截面且 $s_{2}=s_{2}'$ ，则 $s=s'$ 。

## 解答

**a)** 截面 $s,s'$ 的芽相等集 $W$ 是 $B$ 的开集。拉回截面相等说明 $u(A)\subset W$，故 $u^{-1}(W)=u^{-1}(B)$。由假设 $W=B$，所以 $s=s'$。

**b)** 当 $u$ 满射，开集逆像的单射性显然，或直接从 $u(A)\subset W$ 得 $W=B$。

**c)** 对任意开集 $W\subset B$，把两份 $B$ 沿 $W$ 粘合，所得到 $B$ 的局部同胚有两个全局截面，它们的相等芽集恰为 $W$。因此题设的全局截面检验恰等价于 $u(A)$ 不包含在任何真开集内。如果 $B$ 为 $T_1$，漏掉一点 $b$ 就会使 $u(A)$ 含于真开集 $B\setminus\{b\}$，故必满射。

**d)** 一般空间中，断言不成立。用 (e) 的 $B$，令 $u$ 为闭点 $2$ 的包含；$2$ 不落在任何真开集，故仍满足任意层的截面检验。但 $\varnothing,\{1\}$ 在该单点上的逆像均为空。

**e)** $2$ 的唯一开邻域为 $B$，故 $s_2=s_2'$ 意味着它们作为 $B$ 上的截面已相等。

---
