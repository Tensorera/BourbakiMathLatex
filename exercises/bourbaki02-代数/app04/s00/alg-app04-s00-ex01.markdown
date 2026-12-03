## 题面

设 K 是一个交换域，E 是 K 上的一个向量空间。我们用 $\operatorname{End}_{\mathrm{K}}^{\mathrm{pf}}(\mathrm{E})$ 表示 $\operatorname{End}_{\mathrm{K}}(\mathrm{E})$ 中由某个幂属于 $\operatorname{End}_{\mathrm{K}}^{\mathrm{f}}(\mathrm{E})$ 的自同态组成的子集。若 $u \in \operatorname{End}_{\mathrm{K}}^{\mathrm{pf}}(\mathrm{E})$，则置 $I_{u} = \bigcap_{n \geqslant 0} Im u^{n}$ 与 $\operatorname{Tr} u = \operatorname{Tr}(u | I_{u})$；对有限秩自同态，这个概念与第 2 目中定义的一致。a) 设 $u \in \operatorname{End}_{\mathrm{K}}^{\mathrm{pf}}(\mathrm{E})$；设 V 是 E 的一个在 u 下稳定的子空间，$u_{V}$ 与 $u_{E/V}$ 是由 u 诱导的 V 与 E/V 的自同态。证明等式 $\operatorname{Tr} u = \operatorname{Tr} u_{V} + \operatorname{Tr} u_{E/V}$。

b) 设 U 是 $\operatorname{End}_{\mathbf{K}}(\operatorname{E})$ 的一个子空间。假设存在一个整数 n，使得 U 中 n 个元素的每个乘积都有有限秩。证明映射 $Tr: U \to K$ 是线性的。

c) 设 F 是 K 上的一个向量空间，$u: E \to F$ 与 $v: F \to E$ 是使得 $u \circ v \in \operatorname{End}_{\mathrm{K}}^{\mathrm{pf}}(\mathrm{F})$ 的同态。我们有 $v \circ u \in \operatorname{End}_{\mathrm{K}}^{\mathrm{pf}}(\mathrm{E})$ 与 $\operatorname{Tr} v \circ u = \operatorname{Tr} u \circ v$。

## 解答

若 $u^r$ 有限秩，之后的像是有限维递减列，最终稳定为 $I_u$。取充分大 $r$ 使稳定，$u$ 在 $I_u$ 上可逆，而 $E=I_u\oplus\ker u^r$：对任意 $x$，取 $y\in I_u$ 使 $u^ry=u^rx$ 即可。

a) 这个分解的投影可以写作 $u$ 的多项式，由 $u$ 在 $I_u$ 的首一最小多项式与 $X^r$ 互素取 Bézout 式。因此任何 $u$-稳定的 $V$ 都相应分解，商也相应分解；其中幂零部分贡献零迹，可逆部分为有限维正合列 $0\to V\cap I_u\to I_u\to I_u/(V\cap I_u)\to0$，用有限维迹可加性得到结论。

b) 要证有限线性组合，取涉及的有限族 $u_1,\ldots,u_m\in U$。令 $W$ 为所有长 $n$ 的词的像之和，有限维。左乘任一 $u_i$ 后每个词成为长 $n+1$ 的词，像包含于其最左 $n$ 项的像，所以 $W$ 稳定。商上每个长度 $n$ 的词为零，故所有线性组合诱导幂零，迹都可在 $W$ 上计算，由 a) 得线性。

c) $(vu)^{r+1}=v(uv)^r u$，故前者某幂有限秩。$v$ 交织 $uv$ 与 $vu$，将其稳定像映到稳定像；其限制是单射，因为 $uv$ 在自己的稳定像上可逆。反过来，任意 $x$ 在 $vu$ 的稳定像，写 $x=vu\,y$，其中 $y$ 仍在该像。$u y$ 在 $uv$ 的稳定像，故 $x=v(uy)$。所以有限维的可逆限制相似，从而迹相等。

---
