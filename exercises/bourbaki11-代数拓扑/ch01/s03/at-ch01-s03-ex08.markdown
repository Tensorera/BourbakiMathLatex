## 题面

设 B 为拓扑空间，$\mathcal{F}$ 为 B 上的预层，$\widetilde{\mathcal{F}}$ 为伴随层，$\sigma_{\mathcal{F}}\colon \mathcal{F}\to \widetilde{\mathcal{F}}$ 为典范态射。

**a)** 我们称两个元素 $s, t \in \mathcal{F}(\mathrm{B})$ 局部相等，如果 B 的每一点都有开邻域 U 使得 $s \mid \mathrm{U} = t \mid \mathrm{U}$ 。证明关系“ $s$ 与 $t$ 局部相等”是 $\mathcal{F}(\mathrm{B})$ 中的一个等价关系。

**b)** 证明对 $s, t \in \mathcal{F}(\mathrm{B})$ ，有 $\sigma_{\mathcal{F}}(s) = \sigma_{\mathcal{F}}(t)$ 当且仅当 $s$ 与 $t$ 局部相等。

**c)** 假设 B 是仿紧的，且对 B 的每个局部有限开覆盖 $(\mathrm{U}_{i})_{i\in\mathrm{I}}$ 与任何族 $(s_{i})_{i\in\mathrm{I}}$ （其中 $s_{i}\in\mathcal{F}(\mathrm{U}_{i})$ 且在 $U_{i}\cap U_{j}$ 上 $s_{i}$ 与 $s_{j}$ 的限制相合），存在 $s\in\mathcal{F}(\mathrm{B})$ 使得对所有 i 有 $s\mid U_{i}=s_{i}$ 。

证明映射 $\sigma_{\mathcal{F}}(\mathrm{B})$ 是满射。

## 解答

**a)** 自反、对称明显；对传递性，在每个点把两次局部相等的开邻域取交。

**b)** 伴随层截面由原截面的芽给出。两个伴随截面相等当且仅当各点芽相等，而芽相等就是在某个邻域中限制相等。

**c)** 给定伴随层截面 $t$，取仿紧开加细 $(U_i)$ 局部有限，并使 $\overline{U_i}$ 落在有原代表 $s_i$ 的开域 $O_i$ 内。对每个 $b$，有一个开邻域 $V_b$ 只遇那些 $b\in\overline{U_i}$ 的 $U_i$（局部有限），而这些指标有限。进一步缩小 $V_b$，使它含于这些 $O_i$，且所有相应 $s_i$ 在整个 $V_b$ 上相等；这由它们在 $b$ 的芽均为 $t_b$ 得到。取开覆盖 $\{V_b\}$ 的开星加细，再取兼加细 $\{U_i\}$ 的局部有限开覆盖 $(W_j)$（仿紧 Hausdorff 空间的星加细定理）。每个 $W_j$ 取所属 $U_{i(j)}$ 的代表。若 $W_j,W_k$ 相交，它们同时包含在某个 $V_b$ 中；两选定的 $U_i$ 均遇 $V_b$，故相应代表在此 $V_b$ 上相等，于是在交上相等。由题设粘合为 $s\in\mathcal F(B)$。其伴随像局部等于 $t$，故全局等于 $t$。

---
