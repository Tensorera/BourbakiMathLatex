## 题面

¶ 设 A 是一个交换环，E、F 是两个 A-模。称 E 到 F 中的映射 Q 为二次映射，如果它满足下列条件：$1^{\circ} \mathrm{Q}(\alpha x) = \alpha^{2} \mathrm{Q}(x)$（对 $\alpha \in \mathrm{A}$、$x \in \mathrm{E}$）；$2^{\circ}$ 映射 $(x, y) \to \mathrm{Q}(x + y) - \mathrm{Q}(x) - \mathrm{Q}(y)$ （$\mathrm{E} \times \mathrm{E}$ 到 F 中的）是双线性的。若 $f$ 是 A-模 $\mathrm{E}_{1}$ 到 E 中的线性映射，则 $\mathrm{Q} \circ f$ 是 $\mathrm{E}_{1}$ 到 F 中的二次映射。

a) 设 E 是一个 A-模，$\mathrm{A}^{(\mathrm{E})}$ 是 E 的元素以 A 为系数的形式线性组合模（第 II 章，§ 1，第 8 小节），且对每个 $x \in \mathrm{E}$，设 $\varepsilon_x$ 是 $\mathrm{A}^{(\mathrm{E})}$ 的典范基中相应的元素。设 $\Gamma^2(\mathrm{E})$ 是 $\mathrm{A}^{(\mathrm{E})} \times (\mathrm{E} \otimes_{\mathbf{A}} \mathrm{E})$ 关于由形如 ( $\varepsilon_{x+y} - \varepsilon_x - \varepsilon_y, -x \otimes y$ ) 与 ( $\varepsilon_{\lambda x} - \lambda^2\varepsilon_x, 0$ )（对 $x \in \mathrm{E}$、$y \in \mathrm{E}$、$\lambda \in \mathrm{A}$）的元素生成的子模 R 的商。对每个 $x \in \mathrm{E}$，令 $\gamma(x) = \varphi(\varepsilon_x, 0)$，其中 $\varphi$ 表示 $\mathrm{A}^{(\mathrm{E})} \times (\mathrm{E} \otimes \mathrm{E})$ 到 $\Gamma^2(\mathrm{E})$ 上的典范映射；称 $\gamma$ 为 E 到 $\Gamma^2(\mathrm{E})$ 中的典范映射。证明 $\gamma$ 是 E 到 $\Gamma^2(\mathrm{E})$ 的二次映射，且对每个 E 到 A-模 F 中的二次映射 Q，存在唯一的线性映射 $q$ （$\Gamma^2(\mathrm{E})$ 到 F 中的）使 $Q = q \circ \gamma$（换言之，$(\Gamma^2(\mathrm{E}), \gamma)$ 是一个泛映射问题的解；参见集合论，第 IV 章，§ 3）。

对每对 A-模 E, E′ 以及 E 到 E′ 中的每个线性映射 f，证明：若 γ′ 表示 E′ 到 Γ²(E′) 中的典范映射，则存在唯一的 Γ²(E) 到 Γ²(E') 中的线性映射 $\bar{f}$ 使 γ'∘f = $\bar{f} \circ \gamma$。

b) 假设 E 是两个子模 M, N 的直和。定义 $\Gamma^{2}(\mathrm{E})$ 到模 $\Gamma^{2}(\mathrm{M})$、$\Gamma^{2}(\mathrm{N})$ 与 $\mathbf{M} \otimes \mathbf{N}$ 的直和上的一个典范同构（证明此直和是与 $\Gamma^{2}(\mathrm{E})$ 相同的泛映射问题的解）。

c) 设 F 是 E 的一个子模，j 是 F 到 E 中的典范单射。定义 $\Gamma^{2}(\mathrm{E}/\mathrm{F})$ 到

$$
\Gamma^ {2} (\mathrm{E}) / (\bar {j} (\Gamma^ {2} (\mathrm{F})) + \psi (\mathrm{E} \times \mathrm{F})),
$$

其中 $\psi(x, y) = \varphi(0, x \otimes j(y))$（对 $x \in \mathrm{E}, y \in \mathrm{F}$）。（同一方法。）

d) 设 A' 是一个交换环，h 是 A 到 A' 中的一个同态。定义 $\Gamma^{2}(\mathbf{A}'\otimes_{\mathbf{A}}\mathbf{E})$ 到 $\mathbf{A}'\otimes_{\mathbf{A}}\symbf{\Gamma}^{2}(\mathbf{E})$ 上的一个典范同构（同一方法）。

e) 存在唯一的线性映射 $s$ （$\Gamma^{2}(\mathrm{E})$ 到 $\mathrm{E}\otimes\mathrm{E}$ 中的），使 $s(\gamma(x))=x\otimes x$ 对一切 $x\in\mathrm{E}$ 成立；证明若 $\mathrm{E}$ 是自由模，则 s 是到 E 上 2 阶对称张量所成的子模上的一个同构。

f) 假设 A = Z 且 E 是 n 阶有限循环群。证明：若 n 为奇数，$\Gamma^{2}(E)$ 是 n 阶循环群；若 n 为偶数，则是 2n 阶循环群。（首先注意，若 a 是 E 的一个生成元，则 $\gamma(a)$ 是 $\Gamma^{2}(E)$ 的生成元，且对每个整数 h 有 $\gamma(-ha) = \gamma(ha)$；由此推出，若 n 为奇数，则 $n\gamma(a) = 0$（取 $h = (n - 1)/2$）；同样证明若 n 为偶数则 $2n\gamma(a) = 0$。最后证明：若 n 为奇数（相应地偶数），存在 E 到 n（相应地 2n）阶循环群中的把 a 映到该群生成元上的二次映射 Q。）

## 解答

记任意二次映射 $Q$ 的极化为 $B_Q(x,y)=Q(x+y)-Q(x)-Q(y)$。

**a)** 由定义关系 $\gamma(ax)=a^2\gamma(x)$，且 $B_\gamma(x,y)=\varphi(0,x\otimes y)$，故 $\gamma$ 二次。给定 $Q:E\to F$，在自由模上令 $\varepsilon_x\mapsto Q(x)$，在张量因子上令 $x\otimes y\mapsto B_Q(x,y)$。二次条件使两组关系都被零化，故得到 $q:\Gamma^2(E)\to F$。所有 $\varphi(0,x\otimes y)$ 已是 $\gamma$ 值的线性组合，所以这些 $\gamma$ 值生成全模，保证唯一。取 $Q=\gamma'\circ f$ 即给出 $\bar f$；唯一性也给出它与恒等映射及复合相容。

**b)** 对 $m\in M,n\in N$，令 $m+n$ 对应二次映射的值 $(\gamma_M(m),\gamma_N(n),m\otimes n)$。任一来自 $M\oplus N$ 的二次映射唯一由其在两个因子上的限制及交叉双线性型 $B_Q|_{M\times N}$ 确定，因
$$
Q(m+n)=Q(m)+Q(n)+B_Q(m,n).
$$
反过来这三个数据给出一个二次映射。因此所列直和具有相同泛性质，给出典范同构。

**c)** $Q:E\to G$ 来自 $E/F$ 当且仅当 $Q(j(y))=0$ 且 $B_Q(x,j(y))=0$ 对所有 $x,y$ 成立。从 $Q(x+j(y))-Q(x)=Q(j(y))+B_Q(x,j(y))$ 可见充分；必要性由取 $x=0$ 后再代入。在线性因子 $q$ 上，这恰要求它零化 $\bar j(\Gamma^2(F))$ 与全部 $\psi(x,y)$ 生成的子模。故取该和的商即有 $\Gamma^2(E/F)$ 的泛性质。这里分母中的 $\psi(E\times F)$ 读成其线性张成，也就是 $E\otimes F$ 的像。

**d)** 取自由表示 $E=L/R$，选 $L$ 的基 $e_i$ 以及 $R$ 的生成元 $r_\lambda$。对任意 $A'$-模 $G$，从自由模的二次映射由各 $Q(e_i)$、$B_Q(e_i,e_j)$（$i<j$）唯一决定，按平方项和交叉项公式扩张。降到 $E$ 所需的条件是 $Q(r_\lambda)=0$ 及 $B_Q(e_i,r_\lambda)=0$。这些是以 $A$ 中系数写成的等式，给 $G$ 限制标量后，等价于在 $A'\otimes L$ 上对上述生成元的像验证同样等式。因 $A'\otimes E$ 正是自由模 $A'\otimes L$ 模掉这些关系的商，所以到 $G$ 的 $A'$-二次映射与从 $E$ 到 $G$ 的 $A$-二次映射自然一一对应。再用 a) 及张量与限制标量的伴随，得到所求典范同构，它把 $\gamma(1\otimes x)$ 送到 $1\otimes\gamma(x)$。

**e)** $x\mapsto x\otimes x$ 为二次映射，因为极化是 $x\otimes y+y\otimes x$，故 a) 给出唯一 $s$。对自由模及其基 $e_i$，$\Gamma^2(E)$ 的基由 $\gamma(e_i)$ 与 $B_\gamma(e_i,e_j)$（$i<j$）组成，可由自由基上的任意数据唯一确定二次映射这一事实见出。$s$ 将其送到 $e_i\otimes e_i$ 与 $e_i\otimes e_j+e_j\otimes e_i$。在自由张量基中，交换不变恰要求下标互换时系数相同，所以这些像恰是对称张量子模的基。

**f)** 若 $a$ 生成 $E$，令 $g=\gamma(a)$。由 $\gamma(ha)=h^2g$，$g$ 生成 $\Gamma^2(E)$。比较 $h+n$ 与 $h$ 得 $(2nh+n^2)g=0$，对 $h=0,1$ 得 $n^2g=2ng=0$。令 $m=\gcd(n^2,2n)$，则 $m=n$（$n$ 奇）或 $m=2n$（$n$ 偶）。反过来，$Q(ha)=h^2\bmod m$ 良定义，因为 $m$ 整除 $2n$ 和 $n^2$，其极化 $2hk\bmod m$ 是良定义的双线性映射。故 $Q$ 为二次映射，且将 $a$ 送到阶为 $m$ 的生成元。泛性质保证 $g$ 的阶至少 $m$，从而恰为 $m$。

---
