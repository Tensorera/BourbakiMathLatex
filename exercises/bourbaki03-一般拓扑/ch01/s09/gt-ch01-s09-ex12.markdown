## 题面

设 X 为拓扑空间，$\mathfrak{F}(X)$ 为 X 的非空闭子集所成之集，$\mathfrak{K}(X)$ 为 X 的非空拟紧子集所成之集；

给这些集中的每一个赋以 $\mathfrak{C}_{\Omega}$（$\mathfrak{P}_{0}(\mathbf{X})$ 上的拓扑）所诱导的拓扑（§ 2，习题 7）。

a) 证明：若 $\mathfrak{B} \subset \mathfrak{F}(\mathbf{X})$ 关于 $\mathcal{C}_{\Omega}$ 是拟紧的，且 $\mathbf{X}$ 是正则的，则诸集 $\mathbf{M} \in \mathfrak{B}$ 的并在 $\mathbf{X}$ 中是闭的。\\

b) 证明：若 $\mathfrak{B} \subset \mathfrak{K}(\mathbf{X})$ 关于 $\mathcal{C}_{\Omega}$ 是拟紧的，则诸集 $\mathbf{M} \in \mathfrak{B}$ 的并是拟紧的。

## 解答

**(a)** 若 $x$ 不在该并内，对每个闭集 $M\in\mathfrak B$，用正则性取不交开集 $V_M,U_M$ 分别含 $x,M$。$\Box U_M$ 覆盖拟紧的 $\mathfrak B$，故有限多个即覆盖。相应的 $V_M$ 的交是 $x$ 的开邻域，并与所有 $M$ 不交，故该并闭。

**(b)** 给并集的一个开覆盖，视为 $X$ 中开集的迹。每个拟紧 $M$ 被其中有限个覆盖，令这几个开集之并为 $U_M$。$\Box U_M$ 构成 $\mathfrak B$ 的开覆盖，故有限多个足够。对每个所选 $U_M$ 再取原有限子族，总共有限个便覆盖并集。

---
