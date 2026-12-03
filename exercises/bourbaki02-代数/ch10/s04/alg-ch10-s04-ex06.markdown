## 题面

设 P 为右 A-模的平坦复形。对每个 A-模 M 及每个整数 i，我们令

$$
\mathrm{T} _ {i} ^ {\mathbf {P}} (\mathrm{M}) = \mathrm{H} _ {i} (\mathrm{P} \otimes_ {\mathbf {A}} \mathrm{M});
$$

如果 $u:M\to N$ 是一个 A-同态，我们用 $\mathbf{T}_{i}^{\mathbb{P}}(u)$ 表示 $k$ -同态 $\mathbf{H}_{i}(1_{\mathbb{P}}\otimes u)$ 。

a) 设r为整数。证明以下条件等价：

α) 对每个单射 $u: \mathbf{M}' \to \mathbf{M}$ ，映射 $\mathbf{T}_{r}^{\mathbb{P}}(u)$ 是单射。

β) 对每个满射 $v: \mathbf{M} \to \mathbf{M}''$ ，映射 $\mathbf{T}_{r+1}^{\mathbf{P}}(v)$ 是满射。

$\gamma)$ 右 A-模 $\mathbf{P}_{r}/\mathbf{B}_{r}(\mathbf{P})$ 是平坦的。

δ) 存在一个右 A-模的平坦复形 P'，其微分 $d_{r+1}$ 为零，并且对每个 A-模 M 和每个整数 i，存在 k-同构 $\varphi_{i}^{\mathrm{M}} : \mathrm{T}_{i}^{\mathrm{P}}(\mathrm{M}) \to \mathrm{T}_{i}^{\mathrm{P}'}(\mathrm{M})$ ，使得

$$
\mathrm{T} _ {i} ^ {\mathrm{P} ^ {\prime}} (u) \circ \varphi_ {i} ^ {\mathrm{M}} = \varphi_ {i} ^ {\mathrm{N}} \circ \mathrm{T} _ {i} ^ {\mathrm{P}} (u)
$$

对每个A-同态 $u:M\to N$

（为了证明 $\gamma$ ）蕴含 $\delta$ ），定义 $\mathbf{P}'$ 如下：令 $\mathbf{P}_{r+1}' = \mathbf{Z}_{r+1}(\mathbf{P})$ ， $\mathbf{P}_r' = \mathbf{P}_r / \mathbf{B}_r(\mathbf{P})$ 。）

b) 我们还假设A是诺特环，且A-模 $P_{i}$ 是有限生成的。证明a)中的条件等价于以下条件：

e) 存在一个A-模Q，并且对每个A-模M，有一个k-同构 $\psi^{M}: T_{r}^{P}(M) \to \text{Hom}_{A}(Q, M)$ 使得 $\psi^{N} \circ T_{r}^{P}(u) = \text{Hom}(1, u) \circ \psi^{M}$ 对每个A-同态 $u: M \to N$ .

(为证明δ)蕴含ε)，可化简为以下情形： $d_{r+1} = 0$ 并取Q为 $Z_{r}(\mathbf{P})$ 的对偶。) c) 证明在A是诺特环的假设下，b)的结果仍然成立， $H_{i}(\mathbf{P})$ 对每个 i 都是有限生成的，并且 $H_{i}(\mathbf{P}) = 0$ 当 $i < i_{0}$ （利用命题 10，第 56 页）。

## 解答

**(a)** 逐项平坦性给出短正合列张量后的同调长列。因此 $T_{r+1}(M)\to T_{r+1}(M'')$ 满射恰当且仅当 $T_r(M')\to T_r(M)$ 单射，即 $\alpha\Leftrightarrow\beta$。

令 $U=P_r/B_r(P)$。张量的右正合性给出自然等式
$$
T_r^P(M)=\ker(U\otimes_A M\longrightarrow P_{r-1}\otimes_A M).
$$
故 $U$ 平坦蕴含 $\alpha$。反之，若 $u:M'\to M$ 为单射，则 $\ker(U\otimes u)$ 中的元素在 $P_{r-1}\otimes M'$ 中的像为零，因为 $P_{r-1}$ 平坦。于是该核包含在 $T_r^P(M')$ 中，并由 $\alpha$ 为零。这证明 $\alpha\Leftrightarrow\gamma$。

假设 $\gamma$，两个短正合列
$$
0\to B_r\to P_r\to U\to0,\qquad
0\to Z_{r+1}\to P_{r+1}\to B_r\to0
$$
的各项都平坦，且张量后仍正合。取 $P'_r=U,\ P'_{r+1}=Z_{r+1}$，其余项不变。$d_r$ 下降到 $U$，$d_{r+2}$ 的像落在 $Z_{r+1}$，新 $d_{r+1}$ 为零。张量后，在 $r$ 次的边界因取商消掉，在 $r+1$ 次的循环恰由限制到 $Z_{r+1}\otimes M$ 给出；相邻次数的像和核由上述满射和单射保持。因此得到各次自然同构所需的 $\delta$。反过来，$\delta$ 将 $T_r^P$ 写成平坦模张量两个函子的映射的核，故有 $\alpha$。

**(b)** 在诺特条件下，$P'_r,P'_{r-1}$ 均为有限生成平坦右模，因而是有限生成投射模。令 $V^*=\operatorname{Hom}_{A^{\rm op}}(V,A)$，取
$$
Q=\operatorname{coker}\big((d'_r)^*:(P'_{r-1})^*\to(P'_r)^*\big).
$$
有限投射模的张量—对偶同构把上面的核等同于 $\operatorname{Hom}_A(Q,M)$。反向是 $\operatorname{Hom}_A(Q,-)$ 保持单射。题中提示直接取 $Z_r(P)^*$ 一般不成立。例取两项复形 $\mathbb Z\xrightarrow{2}\mathbb Z$ 于 $r,r-1$ 次，$Z_r(P)=0$，而 $T_r^P(M)=M[2]$，其代表模是 $\mathbb Z/2\mathbb Z$。

**(c)** 用题引的有限自由近似，存在右有界、逐项有限自由的 $L$ 和拟同构 $L\to P$。若 $P$ 也右有界，映射锥是右有界平坦无同调复形，因而对任意 $M$ 张量后仍无同调（下一节第 1 题），这给出 $T_r^L\simeq T_r^P$，所以 (b) 立即适用。若 $A$ 的弱整体维数有限，无界情形也可化到刚才的情形。取 $j<i_0$。对所有低于 $i_0$ 的次数，$0\to Z_i(P)\to P_i\to Z_{i-1}(P)\to0$ 正合。沿这些列向低次作 Tor 的维数移位，由弱整体维数有限得所有这些 $Z_i(P)$ 平坦。选择子复形 $P^{\ge j}$，在次数 $>j$ 与 $P$ 相同，在 $j$ 次取 $Z_j(P)$，更低次数为零。商在 $j$ 次为 $P_j/Z_j(P)\simeq Z_{j-1}(P)$，其余各次的循环短正合列均因循环与商平坦而在任意张量后仍正合。故 $P/P^{\ge j}$ 是纯无同调的，且该商各次平坦，包含 $P^{\ge j}\to P$ 因而在任意张量后都诱导同调同构。此时对 $P^{\ge j}$ 应用右有界的证明。

一般无界情形仍缺证明或反例。逐项平坦的无同调映射锥未必张量后仍无同调（§5 习题 1），因此拟同构本身不足以完成这一步。

---
