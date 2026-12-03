## 题面

¶ 设 A 是一个阿廷环，r 是它的根，$\overline{A}$ 是环 A/r。设 l 是一个非幂零的不可分解左理想；我们有 l = Ae，其中 e 是 A 的一个幂等元。

a) 证明理想 $\mathfrak{n} = \mathfrak{l} \cap \mathfrak{r}$ 是 $\mathfrak{l}$ 的唯一的极大子模。A-模 $\mathfrak{l} / \mathfrak{n}$ 是单的，且同构于 $\overline{\mathrm{A}}\overline{e}$，其中 $\overline{e}$ 是 $e$ 在 $\overline{\mathrm{A}}$ 中的像。

b) 设 M 是一个 A-模。则 $(Ae)M$ 是 M 的一个子模，且 $e\big((Ae)M\big)=eM$ 是一个 eAe-模。若 N 是 M 的一个 A-子模，则 eAe-模 $e(M/N)$ 与 eM/eN 同构。若 A-模 M 是单的，则或者我们有 eM=0，或者 M 同构于 $\overline{A}\overline{e}$ 且 eM 是一个单 eAe-模。

c) 证明 eAe-模 eM 的长度等于 A-模 M 的若尔当–赫尔德列中同构于 $\overline{A}\overline{e}$ 的商的个数。

d) 设 M 具有有限长度且具有唯一的极大子模 N，并且 M/N 同构于 $l/n$。证明 M 同构于 Ae 的一个商模（注意 eM 中不属于 N 的一个元素 x 生成 M）。

## 解答

**(a)** $Ae$ 不可分解，故 $e$ 是不可分解幂等元。角环 $eAe$ 模其幂零理想 $eJe$ 等于 $\bar e\bar A\bar e$，其中 $J=\mathfrak r$。若 $\bar e$ 在 $\bar A$ 中能分成非零正交幂等元之和，则取其中一个，在角环内提升为幂等元，与其补元一起分解 $e$，矛盾。因而 $\bar e$ 在半单环 $\bar A$ 中不可分解，$\bar A\bar e$ 是单模。自然映射 $Ae\to\bar A\bar e$ 的核是 $Ae\cap J=Je$，等于 $J(Ae)$。任一极大子模的单商均被 $J$ 消灭，故极大子模都含 $Je$。已知 $Ae/Je$ 为单模，所以 $Je$ 是唯一极大子模。

**(b)** $(Ae)M=A(eM)$ 是子模，且 $e(Ae)M=eAe(eM)\subset eM$；由 $e(em)=em$ 又有反向包含。$eM$ 自然是 $eAe$ 左模。映射 $eM\to e(M/N)$ 满射，核为 $eM\cap N=eN$，故有题述同构。若 $M$ 单且 $eM\ne0$，取 $x\in eM$ 非零，则 $x=ex$，映射 $Ae\to M,\ ae\mapsto ax$ 满射。由 (a) 的唯一极大子模，其核是 $Je$，所以 $M\simeq\bar A\bar e$。而 $e(\bar A\bar e)=\bar e\bar A\bar e$ 是除环上的一维左模，因而为单 $eAe$ 模。

**(c)** 对 $A$ 模 $M$ 的组成列逐项施加 $e$。由 (b)，各步商是对应组成因子的 $e$ 像，恰在组成因子同构于 $\bar A\bar e$ 时为非零，此时为单模。去掉重复项便是 $eM$ 的组成列，所以长度等于所述重数。

**(d)** 因 $e(M/N)\ne0$，可取 $x\in eM\setminus N$。若 $Ax$ 为真子模，由有限长度便包含于某个极大子模，只能是 $N$，矛盾。故 $Ax=M$。于是 $Ae\to M,\ ae\mapsto ax$ 满射，得所求商模。

---
