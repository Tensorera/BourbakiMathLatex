## 题面

设 E 是域 K 的一个扩张，$\operatorname{Aut}_{\mathbf{K}}(\mathbf{E})$ 是 E 的所有 K-自同构组成的群。a) 对 E 在 K 上的每个有限生成子扩张 L，$\operatorname{Aut}_{\mathbf{L}}(\mathbf{E})$ 是 $\operatorname{Aut}_{\mathbf{K}}(\mathbf{E})$ 的一个子群。证明：当 L 遍历 E 的在 K 上有限生成的子扩张所成的集合时，诸群 $\operatorname{Aut}_{\mathbf{L}}(\mathbf{E})$ 构成 $\mathrm{Aut}_{\mathbf{K}}(\mathbf{E})$ 的单位元的一个基本邻域系，对应于一个与 $\mathrm{Aut}_{\mathbf{K}}(\mathbf{E})$ 的群结构相容的拓扑，且对该拓扑 $\mathrm{Aut}_{\mathbf{K}}(\mathbf{E})$ 是一个分离且完全不连通的群。

b) 当 E 赋有离散拓扑时，$\operatorname{Aut}_{\mathbf{K}}(\mathbf{E})$ 的拓扑是使映射 $(u,x)\to u(x)$ —— 从 $\operatorname{Aut}_{\mathbf{K}}(\mathbf{E})\times\mathbf{E}$ 到 E 的映射 —— 连续的最粗拓扑。

\* c) 群 $\operatorname{Aut}_{\mathbf{Q}}(\mathbf{R})$ 约化为中性元素（V，第 153 页，§9 习题 2）。\* $d)$ 设 $\mathbf{K}_0 \supseteq \mathbf{K}$ 是 E 的由在 E 的所有 K-自同构下不变的元素组成的子扩张。证明：要使 E 在 $\mathbf{K}_0$ 上是代数的，必须而且只需 $\operatorname{Aut}_{\mathbf{K}}(\mathbf{E})$ 是紧致的。

e) 假设 K 是无限的。若 $E = K(X)$ 是 K 上一个未定元的有理分式域，证明 $\operatorname{Aut}_{K}(E)$ 是一个无限离散群（V，第 148 页，习题 11）。若 K 的特征为 0，则 $\Gamma$ —— $\operatorname{Aut}_{K}(E)$ 中由自同构 $\sigma : X \mapsto X + 1$ 生成的子群 —— 在 $\operatorname{Aut}_{K}(E)$ 中是闭的且异于后者，但具有相同的不变域。

## 解答

记 $G=\operatorname{Aut}_K(E)$。

**a)** $U_L=\operatorname{Aut}_L(E)$ 是逐点固定 $L$ 的子群。两个这样的子群之交对应有限生成复合域，且 $gU_Lg^{-1}=U_{g(L)}$。以陪集 $gU_L$ 为开集基，交和共轭条件保证乘法连续，而 $(gU_L)^{-1}=g^{-1}U_{g(L)}$ 保证求逆连续。若 $g\ne1$，存在 $x$ 使 $g(x)\ne x$，即 $g\notin U_{K(x)}$；单位元因此可以和任意其他点分离。开子群的陪集也是闭集，并可分开任意两点，所以群全不连通。

**b)** 在 $E$ 离散时，点 $(g,x)$ 的邻域 $(gU_{K(x)})\times\{x\}$ 上作用取值恒为 $g(x)$，故作用连续。反过来，任何使作用连续的拓扑都令单点评价映射连续，而 $U_L$ 是对有限个生成元的评价固定条件之交，所以都必须开。

**c)** $\mathbf R$ 中正元是非零平方，自同构保持正性和序。它又固定稠密的 $\mathbf Q$，故每个实数被固定。

**d)** 若 $G$ 紧，则每个轨道是紧空间在离散域中的连续像，因而有限。对每个 $x$，以其轨道元素为根的首一多项式系数都固定于 $G$，故 $x$ 在 $K_0$ 上代数。反之，若 $E/K_0$ 代数，则同轨道多项式的论证还反向表明 $E/K_0$ 伽罗瓦：每个轨道有限，其多项式在 $K_0$ 上、可分且完全分裂，最小多项式作为因子亦然。由定义 $G=\operatorname{Gal}(E/K_0)$。它是所有有限伽罗瓦子扩张的有限群的逆极限，而对应的限制核与 $U_L$ 给出同一邻域基，因为有限个元素可以放入一个有限伽罗瓦子扩张。故 $G$ 紧。

**e)** $U_{K(X)}=\{1\}$，所以群离散。平移 $X\mapsto X+c$（$c\in K$）彼此不同，故群无限。零特征下，$\Gamma$ 闭是由离散性，且 $X\mapsto1/X$ 不属于 $\Gamma$。若 $f\in K(X)$ 由 $X\mapsto X+1$ 固定，$f$ 的有限极点在代数闭包中构成平移稳定的有限集，只能为空，因而 $f$ 是多项式。一个正次数 $d$ 的多项式作差 $f(X+1)-f(X)$ 的 $X^{d-1}$ 系数为 $d$ 倍首项系数，非零，故 $f$ 必为常数。于是两个不变域均为 $K$。

---
