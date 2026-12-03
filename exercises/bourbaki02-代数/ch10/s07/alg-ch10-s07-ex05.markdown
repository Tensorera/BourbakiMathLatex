## 题面

¶ 设G、F为两个群。

a) 对于每个扩张 $\mathcal{E}: F \to E \to G$ （即 $G$ 被 $F$ 的扩张）(I，第 62 页)， $E$ 借助内自同构对 $F$ 的作用定义了一个同态 $E \to \text{Aut}(F)$ ，从而通过取商得到一个群同态 $\theta: G \to \text{Aut}(F)/\text{Int}(F)$ ，称为与扩张 $\mathcal{E}$ 相伴的同态。 $G$ 被 $F$ 的两个同构的扩张具有相同的相伴同态。

b) 反之，我们考虑一个群同态 $\theta: G \to \text{Aut} (F)/\text{Int} (F)$ 。设

$$
p: \operatorname{Aut} (\mathbf {F}) \rightarrow \operatorname{Aut} (\mathbf {F}) / \operatorname{Int} (\mathbf {F})
$$

商映射。我们选择一个从 G 到 Aut(F) 的映射 $\sigma$ ，使得 $p \circ \sigma = \theta$ ，以及一个映射 $f$ ，从 G $\times$ G 到 F，使得 $\sigma(x)\, \sigma(y)\, (\sigma(xy))^{-1} = \text{Int}(f(x,y))$ 对 $x,y \in G$ 成立；令 $c(x,y,z) = \sigma(x)\, (f(y,z)).f(x,yz).(f(xy,z))^{-1}.(f(x,y))^{-1}$ 。证明 $c(x,y,z)$ 属于 F 的中心 Z。

c) 我们通过令 $g . z = \sigma(g) (z)$ （$g \in G, z \in Z$ ）而将 Z 视为 G-模；此定义与 $\sigma$ 的选择无关。映射 c 定义了 $C^{3}(G, Z)$ 的一个元素；证明 c 是一个 3-上循环，且它在 $H^{3}(G, Z)$ 中的类与 $\sigma$ 以及 f 的选择无关。我们将其记作 $\omega(G, F, \theta)$ 。d) 证明 $\omega(G, F, \theta)$ 的消失是存在 G 被 F 的扩张且其相伴同态为 $\theta$ 的充分必要条件。若 $\omega(G, F, \theta) = 0$ ，证明可以选择 f 使得上循环 c 为零，然后在 $G \times F$ 上定义一个群法则。

d) 假设 $\omega(G, F, \theta) = 0$ 。证明 $G$ 被 $F$ 的、相伴同态为 $\theta$ 的扩张的同构类集合是群 H $^{2}$ (G, Z) 作用下的一个主齐性集合。

e) 设 H 为一个群，M 为一个 $\mathbf{Z}^{(H)}$ -模， $x$ 为 $\mathrm{H}^3 (\mathrm{H},\mathrm{M})$ 的一个元素。证明存在一个以 M 为中心的群 E 以及一个同态 $\varphi :\mathrm{H}\to \mathrm{Aut}(\mathrm{E}) / \mathrm{Int}(\mathrm{E})$ ，它在 M 上诱导出给定的 H-模结构，使得 $\omega (\mathrm{H},\mathrm{E},\varphi) = x$ （取 $\mathbf{E} = \mathbf{M}\times \mathbf{L}$ ，其中 L 是以 $\mathrm{H}\times \mathrm{H}$ 为生成集的自由群）.

## 解答

写 $\operatorname{Int}(a)(b)=aba^{-1}$，中心用乘法记。在最后一问改用加法记其模结构。

**a)** $F$ 为正规子群，$E$ 的共轭作用限制到 $F$ 构成同态到 $\operatorname{Aut}(F)$。任一 $F$ 中元素的作用为内自同构，故模内自同构后因子化为 $G$ 的同态。扩张同构保持核的标识及商映射，所以保持这个同态。

**b)** 利用 $\sigma_g\operatorname{Int}(a)\sigma_g^{-1}=\operatorname{Int}(\sigma_g(a))$，分别对 $(\sigma_g\sigma_h)\sigma_k$ 和 $\sigma_g(\sigma_h\sigma_k)$ 应用定义。它们分别给出相同的 $\sigma_{ghk}$ 前的内自同构，其代表是 $f(g,h)f(gh,k)$ 和 $\sigma_g(f(h,k))f(g,hk)$。两者之商在 $Z$ 中，恰为题示 $c(g,h,k)$。

**c)** 内自同构在中心上恒等，所以各 $\sigma_g$ 的中心限制给出与选择无关的群作用。为看出循环等式，可先在 $F\times G$ 上定义暂不要求结合的乘法
$$
(a,g)(b,h)=(a\,\sigma_g(b)\,f(g,h),gh).
$$
直接代入得 $u(vw)=c(g,h,k)((uv)w)$，其中中心因子乘在第一坐标左侧。当此因子进入第二个乘数时，由 $\sigma_g$ 作用。对四个乘数将 $u(v(wz))$ 通过两路重括号化到 $((uv)w)z$，得到
$$
(g\cdot c(h,k,l))c(g,hk,l)c(g,h,k)=c(gh,k,l)c(g,h,kl),
$$
即循环等式。固定 $\sigma$ 时，$f$ 的另一选择为 $z(g,h)f(g,h)$，$z$ 取值于中心，所产生的 $c$ 乘以 $d z$。若 $\sigma'_g=\operatorname{Int}(a_g)\sigma_g$，则取
$$
f'(g,h)=a_g\sigma_g(a_h)f(g,h)a_{gh}^{-1}.
$$
坐标变换 $(b,g)\mapsto(b a_g,g)$ 将新乘法送到旧乘法，且与各中心因子的左作用相容，故给出同一 $c$。再允许一般的 $f'$，变化仍是边缘。

**存在性。** 若已有扩张，用一个集合截面取共轭作用 $\sigma_g$ 和因子 $f(g,h)=s(g)s(h)s(gh)^{-1}$，结合律使 $c=1$。反过来，若 $[c]=0$，将 $f$ 乘一个中心上链以令 $c=1$。可采用标准化上链：取 $\sigma_1=1,f(1,g)=f(g,1)=1$，并用标准化中心上链消去 $c$（标准化子复形计算同一上同调）。于是所示乘法结合、单位是 $(1,1)$，且对每个元素可分别解出左、右逆，因为 $\sigma_g$ 为自同构。所得群的核、商和外作用均为所需对象。

**主齐性。** 固定上述 $\sigma$。任意给定外作用的扩张都可通过将各截面值左乘 $F$ 的适当元素使其诱导正是这组 $\sigma$。两个可结合的因子系这时相差一个中心二上循环。若两扩张等价，运送截面后还诱导同一 $\sigma$，两截面只能相差中心一上链，故因子系差中心边缘。反过来这样的边缘给出坐标同构。因此乘以任一中心二上循环给出作用，且它在同构类上自由传递。

**e)** 取代表 $x$ 的标准化三上循环 $c:H\times H\times H\to M$，此处 $M$ 用加法记。令 $L$ 为由 $t(g,h)$（$g,h\ne1$）及 $r(h)$（$h\in H$）自由生成的群，约定有单位参数时 $t=1$。可假定 $H\ne1$，否则 $x=0$ 且取 $E=M$ 即可。此时 $L$ 至少二生成而中心为零，故 $E=M\times L$ 的中心正是 $M$。定义 $\sigma_g$ 在 $M$ 上为给定作用，在自由生成元上取
$$
\begin{aligned}
t(h,k)&\longmapsto \bigl(c(g,h,k),\,t(g,h)t(gh,k)t(g,hk)^{-1}\bigr),\\
r(h)&\longmapsto \bigl(0,\,t(g,h)r(gh)t(g,h)^{-1}\bigr).
\end{aligned}
$$
自由性给出自同态。逐个生成元核对，有
$$
\sigma_g\sigma_h=\operatorname{Int}(t(g,h))\sigma_{gh}.
$$
在 $L$ 坐标上，$t$ 的中间两对逆因子相消，$r$ 附近的共轭元也相消到同一式；在 $M$ 坐标上，对 $t(k,l)$ 所需等式是
$$
g c(h,k,l)+c(g,h,k)+c(g,hk,l)-c(g,h,kl)=c(gh,k,l),
$$
正是上循环等式，对 $r$ 则两项都为零。标准化给出 $\sigma_1=1$，因而用 $h=g^{-1}$ 的式子及其反序表明 $\sigma_g$ 可逆。其外类遂定义 $\varphi$。以 $f(g,h)=(0,t(g,h))$ 代入障碍公式，$L$ 部分恰相消，所得中心值正为 $c(g,h,k)$。所以 $\omega(H,E,\varphi)=x$，且中心作用为原作用。

---
