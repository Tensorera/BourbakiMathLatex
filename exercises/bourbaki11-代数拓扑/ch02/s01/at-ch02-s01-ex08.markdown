## 题面

对 $s \in \operatorname{Som}(Q)$，令 $\mathrm{P}(s) = x_s\mathrm{A}_{\mathrm{Q}}$。设 M 是一个 $\mathrm{A}_{\mathrm{Q}}$-模。

**a)** 设 $f \in \mathrm{Fl}(\mathbf{Q})$，令 $u = o(f)$，$v = t(f)$。证明存在唯一的一对 $(\varphi_f', \varphi_f'')$（$\mathrm{A}_{\mathrm{Q}}$-模同态）

$$
\varphi_ {f} ^ {\prime} \colon \mathrm{M} x _ {u} \otimes_ {k} \mathrm{P} (v) \to \mathrm{M} x _ {u} \otimes_ {k} \mathrm{P} (u), \quad \varphi_ {f} ^ {\prime \prime} \colon \mathrm{M} x _ {u} \otimes_ {k} \mathrm{P} (v) \to \mathrm{M} x _ {v} \otimes_ {k} \mathrm{P} (v),
$$

使得 $\varphi_f'(m \otimes p) = m \otimes x_f p$ 且 $\varphi_f''(m \otimes p) = mx_f \otimes p$（对一切 $m \in \mathrm{M}x_u$ 及每个 $p \in \mathrm{P}(v)$）。

**b)** 设 $s \in \text{Som}(Q)$。证明存在唯一的 $A_{Q}$-模同态 $\psi_{s}: Mx_{s} \otimes_{k} P(s) \to M$，使得 $\psi_{s}(m \otimes p) = mp$（对 $p \in P(s)$ 与 $m \in Mx_{s}$）。

**c)** 令 $\varphi = \bigoplus \varphi_f' - \bigoplus \varphi_f''$，$\psi = \sum \psi_s$。证明有 $\mathrm{A}_{\mathrm{Q}}$-模的正合列

$$
0 \to \bigoplus_ {f \in \operatorname{Fl} (\mathrm{Q})} \operatorname{M} x _ {o (f)} \otimes_ {k} \operatorname{P} (t (f)) \xrightarrow {\varphi} \bigoplus_ {s \in \operatorname{Som} (\mathrm{Q})} \operatorname{M} x _ {s} \otimes_ {k} \operatorname{P} (s) \xrightarrow {\psi} \operatorname{M} \to 0.
$$

$d$) 证明代数 $\mathrm{A_Q}$ 的每个右理想都是投射的。

## 解答

用标准道路代数。无限顶点时，同样考虑有局部单位的模。

**a)** $x_f p$ 的起点是 $u$，而 $mx_f\in Mx_v$。两公式分别对两个变量 $k$-双线性，且对右侧的道路作用交换，故由张量积泛性质给唯一的右模态射。

**b)** 乘法 $(m,p)\mapsto mp$ 双线性且与右作用交换，同样给所求唯一态射。

**c)** $\psi\varphi=0$ 来自结合律；$\psi$ 满射因为 $m\in Mx_s$ 为 $m\otimes x_s$ 的像。以道路为 $P(s)$ 的 $k$-基，目标是按道路 $c$ 分解的向量直和，每条道路的系数在 $Mx_{o(c)}$。$\varphi$ 的第一项把 $(f,c)$ 送到道路 $fc$ 的同系数，第二项把对应系数右乘 $f$ 放到短一阶的道路 $c$。每条非零长道路的首箭分解唯一，所以有限非零元素的最高道路长度项不能抵消，得 $\varphi$ 单射。模去像后，可用这些关系将每个系数逐步沿道路移动到末顶点的零长项；在那里 $\psi$ 就是顶点分量的直和识别。因此 $\ker\psi=\operatorname{im}\varphi$。

**d)** 若 $k$ 是域，左右两项都是投射模的直和，因此每个模有长度至多一的投射分解。对 $0\to I\to A_Q\to A_Q/I\to0$ 用维数转移（$A_Q$ 也投射），得任一右理想 $I$ 投射。任意交换环下原说法不成立：取 $k=\mathbf Z/4\mathbf Z$、单顶点无箭，$A_Q=k$，理想 $2k$ 不是投射，否则满射 $k\to2k$ 会分裂，使其为非平凡幂等元的像，而 $k$ 没有这种幂等元。

---
