## 题面

**第 7 题**

设 A 为交换 Noether 环，E 为 A-模。赋予 A 拓扑 $\mathcal{T}_{m}(\mathrm{A})$（§ 2，习题 24），并令 $\mathcal{T}_{m}(\mathrm{E})$ 表示 E 上如下线性拓扑：其 0 的邻域基本系由子模 a.E 组成，其中 a 遍历 $\mathcal{T}_{m}(\mathrm{A})$ 的 0 的邻域基本系，且这些邻域是 A 的理想。证明若 E 有限生成，则 E 是 Hausdorff 拓扑 A-模（带拓扑 $\mathcal{T}_{m}(\mathrm{A})$ 和 $\mathcal{T}_{m}(\mathrm{E})$），其中每个子模都是闭的。$\mathcal{T}_{m}(\mathrm{E})$ 的 0 的邻域基本系于是由 E 中使 E/F 成为有限长度模的子模 F 组成，并且对 E 的每个子模 M，拓扑 $\mathcal{T}_{m}(\mathbf{M})$ 由 $\mathcal{T}_{m}(\mathbf{E})$ 诱导。

## 解答

乘积幂理想的模邻域给出线性拓扑，且对固定 $x\in E$，$a\in\mathfrak a$ 时 $ax\in\mathfrak a E$，故标量作用连续。若 $x\ne0$，选极大理想 $\mathfrak m$ 包含 $\operatorname{Ann}(x)$，则 $x/1\ne0$ 在 $E_{\mathfrak m}$ 中。Krull 交定理在那里排除 $x/1$ 属于所有 $\mathfrak m^nE_{\mathfrak m}$，故某个 $\mathfrak m^n E$ 排除 $x$，证明分离。任意子模的商仍有限生成，且其商拓扑由同样的 $\mathfrak a$ 生成，故商分离，即子模闭。

每个基子模 $\mathfrak a E$ 的商有限长度，因为 $A/\mathfrak a$ 由 §2 第 24 题为 Artin。反向，若 $E/F$ 有限长度，则其各合成因子由各自的极大理想消去，乘积这些极大理想即消去全商，从而 $F$ 包含某个基邻域。这给出所称开基。

对 $M\subseteq E$，它也是有限生成。若 $E/U$ 有限长度，则 $M/(M\cap U)$ 有限长度，故诱导拓扑比 $\mathcal T_m(M)$ 粗。若 $V\subset M$ 且 $M/V$ 有限长度，则 $E/V$ 是上述的分离线性模，$M/V$ 的诱导拓扑因 Artin 性离散（§2 第 14 题 (c)）。故存在 $E/V$ 的开邻域与它只交于零，拉回 $E$ 即给诱导于 $M$ 的开邻域 $V$，从而两拓扑相同。

---
