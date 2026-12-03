## 题面

设 A 为 C 上的幺 Banach 代数，$x \in A$，且 $S = \mathrm{Sp}_{\mathrm{A}}(x)$。假设存在从 $\varphi$ 到 A 中的一个态射 $\mathcal{C}(\mathrm{S})$，它把 1 映为 1、把 z 映为 x（z 表示 S 上的恒等映射）。则对每个 $\|\varphi(f)\| \geqslant \|f\|$，有 $f \in \mathcal{C}(\mathrm{S})$。特别地，若态射 $\varphi$ 连续，则 $\varphi$ 是到其像上的一个同胚。（可以假设 A 交换。设 $\lambda \in S$。存在 $\chi \in \mathrm{X}(\mathrm{A})$ 使 $\lambda = \chi(x) = \chi(\varphi(z)) = (\mathrm{X}(\varphi)(\chi))(z)$。于是 $\mathrm{X}(\varphi)(\chi)$ 就是 $f \mapsto f(\lambda)$ 的特征标 $\mathcal{C}(\mathrm{S})$。设 $f \in \mathcal{C}(\mathrm{S})$。由前所证，存在 $\chi \in \mathrm{X}(\mathrm{A})$ 使 $|f|$ 在 $\mathrm{X}(\varphi)(\chi)$ 处达到其最大值。于是 $|\chi(\varphi(f))| = \|f\|$，从而 $\|\varphi(f)\| \geqslant \|f\|$。）

## 解答

令 $B$ 为 $\varphi(C(S))$ 在 $A$ 中的闭包，它是交换幺 Banach 子代数。$x$ 在 $A$ 中的谱包含于在 $B$ 中的谱；反方向，因为 $\lambda\notin S$ 时 $\lambda-z$ 在 $C(S)$ 中可逆，其像 $\lambda-x$ 已在 $B$ 中可逆。故两谱都是 $S$。

任取 $\lambda\in S$，有 $B$ 的特征 $\chi$ 使 $\chi(x)=\lambda$。则 $\chi\varphi$ 是 $C(S)$ 的幺代数特征，即某点评价；它将坐标送到 $\lambda$，故恰为在 $\lambda$ 的评价。因此对 $f\in C(S)$，
$$
|f(\lambda)|=|\chi(\varphi(f))|\le\|\varphi(f)\|.
$$
取上确界即得范数下界。于是 $\varphi$ 单射，且在其像上的逆压缩范数；若 $\varphi$ 连续，便得到所求同胚。

---
