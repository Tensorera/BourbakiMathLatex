## 题面

设 H 与 K 是 $R^{n}$ 的两个闭子群，使得 $H + K$ 是闭子群。

a) 证明：若 V（相应地 W）是包含在 H（相应地 K）中的最大向量子空间，则 $V + W$ 是包含在 G 中的最大向量子空间，因而 $d(\mathrm{H}) + d(\mathrm{K}) = d(\mathrm{H} \cap \mathrm{K}) + d(\mathrm{H} + \mathrm{K})$ [注意 $\mathrm{G}/(\mathrm{V} + \mathrm{W})$ 的有理秩有限，因而 G 不能包含一条不含于 $V + W$ 中的直线]。

b) 设 U 是与 $V + W$ 互补的一个子空间，使得 G 是 $V + W$ 与 $M = G \cap U$ 的直和，并且 $H \cap K$ 是 $(V + W) \cap (H \cap K)$ 与 $L = H \cap K \cap U$ 的直和（习题 5）。设 $H'$ （相应地 $K'$ ）是 M 中由 H（相应地 K）的点在 G 分解为 $V + W$ 与 M 的直和中的分量所组成的子群。证明 $M = H' + K'$ ，并且 $H' \cap K' = L$ 。

c) 若令 $H'' = H \cap (V + W)$ ，$K'' = K \cap (V + W)$ ，证明 $r(H'') + r(K'') = r(H'' \cap K'') + r(H'' + K'')$ （化归为 $V \cap W = \{o\}$ 的情形，并证明此时 $H'' \cap K''$ 是 $V \cap K''$ 与 $W \cap H''$ 的直和。

$d$ ) 证明

$$
r (\mathrm{H}) + r (\mathrm{K}) = r (\mathrm{H} \cap \mathrm{K}) + r (\mathrm{H} + \mathrm{K})
$$

[利用 c) 与习题 4，注意 $r(\mathbf{H}) = r(\mathbf{H}') + r(\mathbf{H}'')$ 以及 $r(\mathbf{K}) = r(\mathbf{K}') + r(\mathbf{K}'' )$ ]。

## 解答

记 $G=H+K$、$L_0=H\cap K$，并如题取向量部分 $V,W$。

**(a)** $G/(V+W)$ 由 $H/V$ 与 $K/W$ 的像生成，故有限生成，特别是可数。若 $G$ 含某不在 $V+W$ 内的向量直线，其在该商中的像是实直线，矛盾。因此 $V+W$ 是 $G$ 的最大向量部分。$H\cap K$ 的最大向量部分显然为 $V\cap W$，由向量维数公式得 $d$ 的等式。

**(b)** 以第 5 题选 $U$，令 $\pi$ 为沿 $V+W$ 到 $U$ 的投影。$M=\pi G=H'+K'$。若 $m=\pi h=\pi k$，则 $h-k=v+w$，取 $v\in V\subset H$、$w\in W\subset K$。于是 $h-v=k+w\in L_0$，其投影是 $m$。因此 $H'\cap K'=\pi L_0=L$。

**(c)** 在 $(V+W)/(V\cap W)$ 中证明即可，因为 $V\cap W$ 包含于所有相关子群中，商掉它使各秩减少同一维数。因而假设 $V\cap W=0$。由各自包含 $V$、$W$，
\[
H''=V\oplus(H''\cap W),\qquad
K''=(K''\cap V)\oplus W.
\]
其交是 $(K''\cap V)\oplus(H''\cap W)$，其和是 $V+W$，比较秩即得式子。

**(d)** 对 $H'$ 的一个整基任取 $H$ 中的提升。$H$ 是 $H''$ 与由这些提升生成的群之和，而投影后基实线性无关，因此取实跨度时该和仍直，给出 $r(H)=r(H'')+r(H')$。对 $K$ 同理。第 5 题选出的分解还给出 $r(L_0)=r(H''\cap K'')+r(L)$ 和 $r(G)=\dim(V+W)+r(M)$。由第 4 题应用于 $H',K'$ 得 $r(H')+r(K')=r(L)+r(M)$，加上 (c) 即得结论。

---
