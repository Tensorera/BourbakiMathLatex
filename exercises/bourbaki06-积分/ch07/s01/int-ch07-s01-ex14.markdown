## 题面

设 T 为局部紧空间，U 为 T 上的一致结构，且存在一个围道 $V_{0}$，使得 $V_{0}(t)$ 对所有 $t \in T$ 都是紧的（GT, II, §4, Exer. 9）。另一方面，令 $\Gamma$ 为 T 的同胚群，它关于一致结构 U 一致等度连续，并且存在 $a \in T$，其在 $\Gamma$ 下的轨道稠密。证明 T 上存在一个正测度 $\neq 0$，它在 $\Gamma$ 下不变，并且除一个常数因子外唯一。可按如下方式进行：

$1^{\circ}$ 关于不变测度的存在性，采用第 2 号定理 1 的方法；先证明：若 K 是 T 的一个紧子集，U 是 $a$ 的一个开邻域，则存在有限个元素 $\sigma_{i} \in \Gamma$，使得 $\mathrm{K} \subset \bigcup \sigma_{i}(\mathrm{U})$。

$2^{\circ}$ 关于唯一性，首先注意，$\mathcal{U}$ 的围道中在每个 $\sigma \times \sigma$（$\sigma \in \Gamma$）这个 T × T 的同胚下不变者，构成围道的一个基本系 $\mathfrak{S}$。对于 T 的每个相对紧集 A ⊂ T，以及每个具有非空内点的相对紧集 B ⊂ T，令 (A : B) 为用形如 $\sigma$ B（$\sigma \in \Gamma$）的集合覆盖 A 所需的最少集合数；若 C ⊂ T 是第三个具有非空内点的相对紧集，则 (A : C) ≤ (A : B)(B : C)。令 K 为 T 的一个紧子集，令 L ⊃ K 为相对紧开集，令 V ∈ $\mathfrak{S}$ 为包含于 V0 中的对称开围道，使得 V(K) ⊂ L，并令 W ∈ $\mathfrak{S}$ 为包含于 V 中的对称闭围道。对每个满足 UW ⊂ V 且 WU ⊂ V 的对称围道 U ∈ $\mathfrak{S}$，以及每个 T 上的正测度 $\nu$，它在 $\Gamma$ 下不变，有

**(1)**

$$
\big (\mathrm{W} (a): \mathrm{U} (a) \big) \nu (\mathrm{K}) \leqslant \big (\mathrm{L}: \mathrm{U} (a) \big) \nu \big (\mathrm{V} (a) \big)\tag{2}
$$

$$
\bigl (\mathrm{K}: \mathrm{U} (a) \bigr) \nu \bigl (\mathrm{W} (a) \bigr) \leqslant \bigl (\mathrm{V} (a): \mathrm{U} (a) \bigr) \nu (\mathrm{L}).
$$

为此，证明：若 $(\sigma_i(\mathrm{U}(a)))$ 是由 $(\mathrm{L}:\mathrm{U}(a))$ 个集合构成的 L 的一个覆盖，则每个 $x\in \mathbf{K}$ 至少属于 $(\mathrm{W}(a):\mathrm{U}(a))$ 个形如 $\sigma_{i}(\mathrm{V}(a))$ 的集合，并且每个 $y\in \mathrm{L}$ 至多属于 $(\mathrm{V}(a):\mathrm{U}(a))$ 个形如 $\sigma_{i}(\mathrm{W}(a))$ 的集合（注意，若 $y\in \sigma_i(\mathrm{W}(a))$，则 $\sigma_{i}(\mathrm{U}(a))$ 包含于 $\mathrm{V}(x)$ 中）。

令 $\mathfrak{F}$ 为一个比 $\mathfrak{S}$ 的截面滤子更细的超滤；令 $A_0$ 为 T 中一个非空的相对紧开集，并置 $\lambda_U(A) = (A: U(a)) / (A_0: U(a))$，其中 $U \in \mathfrak{S}$ 为对称围道，A 为 T 的相对紧子集。令 $\lambda(A) = \lim_{\mathfrak{F}} \lambda_U(A)$；对 T 的每个紧子集 K，置 $\lambda'(K) = \inf \lambda(B)$，其中 B 遍历 K 的相对紧开邻域的集合。由 (1) 和 (2) 推出

$$
\begin{array}{r} \lambda^ {\prime} \big (\mathrm{W} (a) \big) \nu (\mathrm{K}) \leqslant \lambda (\mathrm{L}) \nu \big (\mathrm{W} (a) \big) \\ \lambda^ {\prime} (\mathrm{K}) \nu \big (\mathrm{W} (a) \big) \leqslant \lambda^ {\prime} \big (\mathrm{W} (a) \big) \nu (\mathrm{L}). \end{array}
$$

由此可知，若 $K_{1}, K_{2}$ 是 T 的两个紧子集，且 $L_{1} \supset K_{1}$、$L_{2} \supset K_{2}$ 是两个相对紧开集，则

$$
\lambda^ {\prime} (\mathrm{K} _ {1}) \nu (\mathrm{K} _ {2}) \leqslant \lambda (\mathrm{L} _ {2}) \nu (\mathrm{L} _ {1}),
$$

最后得到 $\lambda^{\prime}(\mathrm{K}_{1})\nu (\mathrm{K}_{2}) = \lambda^{\prime}(\mathrm{K}_{2})\nu (\mathrm{K}_{1})$

## 解答

先说明题中的有限覆盖。由一致等度连续性，对任何围道可取较小围道，使其所有 $\gamma\times\gamma$ 的像都在原围道中。取这些像的并得到 $\Gamma$-不变的围道。若从开对称围道开始，得到的也是开对称围道。因此这种围道构成基本系。对 $a$ 的任一开邻域 $U$，取不变对称围道 $R$ 使 $R(a)\subset U$。每个 $x\in T$ 有某轨道点 $\gamma a\in R(x)$，于是 $x\in R(\gamma a)=\gamma R(a)\subset\gamma U$。故紧集可由有限个这样的像覆盖。一般相对紧的 $B$ 若有内点，可先取 $\gamma a\in\operatorname{int}B$，同样给出有限覆盖数。逐个替换有限覆盖的成员还得到 $(A:C)\le(A:B)(B:C)$。

以下用等度连续变换群的闭包构造测度并证明唯一性。取一个固定的开对称不变围道 $R$，使 $R^2\subset V_0$。用有限 $R$-链分割 $T$ 为开闭类，令 $T_a$ 为 $a$ 所在的类，$\Gamma_a$ 为保持 $T_a$ 的 $\Gamma$ 元素所成的子群。其在 $a$ 的轨道在 $T_a$ 稠密，因为原轨道中凡落在 $T_a$ 的点必由 $\Gamma_a$ 送来。对任何紧集 $K\subset T_a$，$R(K)$ 相对紧：用有限个 $R(x_i)$ 覆盖 $K$，再用 $R(K)\subset\bigcup_i V_0(x_i)$。由归纳，$R^m(K)$ 都相对紧。

把 $\Gamma_a$ 的元素记成映射对 $(\gamma,\gamma^{-1})$，在 $(T_a^{T_a})^2$ 的逐点收敛拓扑中取闭包 $L$。这些对的两个坐标族均一致等度连续，故任一逐点极限仍连续并保持一致等度连续性。具体地，可先选闭围道控制极限，再用公共的更小围道控制各近似映射；闭性使控制传到极限。若 $(\gamma_i,\gamma_i^{-1})\to(g,h)$，由等度连续性，$\gamma_i(\gamma_i^{-1}x)$ 的极限为 $g(hx)$，故 $gh=\operatorname{id}$；同理 $hg=\operatorname{id}$。同一个论证说明在此逐点拓扑上，映射对的乘法连续，反演交换两坐标因而也连续。由于 $\Gamma_a$ 稠密，$L$ 由此是一个拓扑群，其作用 $(g,x)\mapsto gx$ 联合连续。

若 $K\subset T_a$ 紧，考察满足 $\gamma a\in K$ 的 $\gamma\in\Gamma_a$。对固定的 $x\in T_a$，若 $x\in R^m(a)$，则 $\gamma x\in R^m(K)$。又因增大的开集 $R^j(a)$ 覆盖 $T_a$，$K\subset R^j(a)$ 对某固定 $j$ 成立，因此 $\gamma^{-1}a\in R^j(a)$，从而 $\gamma^{-1}x\in R^{j+m}(a)$。两坐标族在每点的像都相对紧。由乘积紧性，这些映射对的闭包紧。对于 $K$ 的一个紧邻域 $K'$，任一 $g\in L$ 满足 $ga\in K$ 时，可用最终满足 $\gamma a\in K'$ 的 $\Gamma_a$ 网逼近。因此 $L\to T_a$ 的轨道映射 $p:g\mapsto ga$ 的 $p^{-1}(K)$ 是上述紧闭包中的闭集，故紧。

所以 $L$ 局部紧（取 $a$ 的紧邻域的逆像），且 $p$ 是真映射。$p$ 的像闭而含稠密轨道，故满射。它又是闭商映射，纤维是紧稳定子 $N=p^{-1}(a)$ 的右陪集 $gN$。$L$ 的左 Haar 测度沿 $p$ 推前给出 $T_a$ 上的非零不变正测度，因为 $p$ 真，紧支函数的拉回仍紧支，且非空开集的原像为非空开集。

任一 $\Gamma_a$-不变 Radon 测度实际上 $L$-不变。若 $\gamma_i\to g$，对 $u\in C_c(T_a)$，$u(\gamma_i x)$ 最终有共同紧支集：逆作用联合连续，在固定紧 $\operatorname{supp}u$ 上用紧性把其逆像限制到 $g^{-1}(\operatorname{supp}u)$ 的一个相对紧开邻域。前向作用联合连续又给这紧集上一致收敛，故积分不变性传到 $g$。

为证唯一性，将 $N$ 的 Haar 测度归一。对 $f\in C_c(L)$ 定义
\[
f^{\,b}(ga)=\int_N f(gn)\,dn .
\]
这个值与代表无关，连续且紧支（利用轨道商映射），并且对所有左作用相容。任意 $L$-不变正测度 $\lambda$ 在 $T_a$ 上经 $f\mapsto\lambda(f^{\,b})$ 提升为左 Haar 测度；非零性由 $f=u\circ p$ 时 $f^{\,b}=u$ 与 $p$ 真得到。同一公式说明平均映射覆盖所有 $C_c(T_a)$，故 Haar 唯一性也给出 $\lambda$ 的比例唯一。

最后，各链类由 $\Gamma$ 传递地作用，因为类开而原轨道稠密。把 $T_a$ 上的测度搬运到各类，选择搬运元素的差在 $\Gamma_a$，所以定义无关。每个紧集只遇有限个类（类是互不相交的开覆盖），可对紧支测试函数按类作有限求和，得到全 $T$ 上的不变 Radon 测度。任一不变测度由其在一个类上的限制决定，故全空间也有比例唯一性。

---
