## 题面

**第 12 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{h}$ 为 $\mathfrak{g}$ 的分裂嘉当子代数，A 为 $\mathfrak{h}$ 的子集，且 $s \in \operatorname{Aut}(\mathfrak{g})$ 满足 $s\mathrm{A} = \mathrm{A}$。证明存在 $t \in \operatorname{Aut}(\mathfrak{g}, \mathfrak{h})$，使得 $t|\mathrm{A} = s|\mathrm{A}$ 且 $ts^{-1} \in \operatorname{Aut}_e(\mathfrak{g})$。（令 $\mathfrak{a}$ 为 A 在 $\mathfrak{g}$ 中的交换子；这是 $\mathfrak{g}$ 的约化子代数，其中 $sh$ 和 $\mathfrak{h}$ 是分裂嘉当子代数；推出存在 $u \in \operatorname{Aut}_e(\mathfrak{a})$，使得 $ush = \mathfrak{h}$；证明存在 $v \in \operatorname{Aut}_e(\mathfrak{g})$ 延拓 $u$，使得 $v|\mathrm{A} = \mathrm{Id}_{\mathrm{A}}$；取 $t = vs.$）推出，如果 $s \in \operatorname{Aut}_0(\mathfrak{g})$，则存在 $w \in \mathrm{W}(\mathrm{R})$，使得 $w|\mathrm{A} = s|\mathrm{A}$。

## 解答

交换子为
$$
\mathfrak a=\mathfrak h\oplus\bigoplus_{\alpha(A)=0}\mathfrak g^\alpha.
$$
消掉 $A$ 的根构成闭根子系，其根子代数半单，中心为 $\mathfrak h$ 中被这些根消掉的子空间。因此 $\mathfrak a$ 分裂约化。$\mathfrak h$、$s\mathfrak h$ 在其中都是分裂嘉当子代数，取 $u\in\operatorname{Aut}_e(\mathfrak a)$ 使 $us\mathfrak h=\mathfrak h$。可在其导出半单因子内选择生成 $u$ 的各幂零指数。对每个这样的幂零元 $x$，$\operatorname{ad}_{\mathfrak g}x$ 仍幂零，因为 $\mathfrak g$ 是该半单因子的有限维模。把各指数在 $\mathfrak g$ 上计算便得到延拓 $v$。每一因子都固定 $A$，所以 $t=vs$ 满足要求。如果 $s$ 为内型，则 $t$ 为内型且稳定 $\mathfrak h$，故其在 $\mathfrak h$ 上的作用属于 Weyl 群。

---
