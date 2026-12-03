## 题面

设 $A$ 是一个拟单环。

a) 一个 A-模是生成模当且仅当它的对偶非零。

b) 设 $\mathfrak{a}$ 是 A 的一个左理想，D 是环 $\operatorname{End}_{\mathrm{A}}(\mathfrak{a})$。证明 $\mathfrak{a}$ 是一个有限生成的投射右 D-模，且映射 $a \mapsto a_{\mathfrak{a}}$（从 A 到 $\operatorname{End}_{\mathrm{D}}(\mathfrak{a})$）是双射。环 D 是拟单的当且仅当 A-模 $\mathfrak{a}$ 是投射的且有限生成的。

c) 证明一个包含极小左理想的拟单环是单的。

## 解答

**a)** 迹理想是全部到 $A$ 的线性映射的像之和。它非零当且仅当对偶非零，而在拟单环上非零即为全环。迹为全环正是生成性的判据，因为 $1$ 可写为有限个迹值之和。

**b)** 左理想须非零，否则题述自然映射不单射。令 $P=\mathfrak a$，将 $D=\operatorname{End}_A(P)^{\mathrm{op}}$ 用作右作用环（按把自同态记在右侧的约定即题中 $D$）。由 $P\to A$ 的包含及 a)，$P$ 是生成模。取 $p_i\in P,f_i\in\operatorname{Hom}_A(P,A)$ 使 $\sum_i f_i(p_i)=1$。对 $x\in P$，将 $u\mapsto f_i(u)x$ 记为 $\theta_i(x)\in D$。后置一个 $A$-线性自同态只把 $x$ 替换为它的像，故 $\theta_i$ 右 $D$-线性，且 $\sum_i p_i\theta_i(x)=x$，所以给出有限对偶基。双交换子定理说明 $A\to\operatorname{End}_D(P)$ 满，生成模忠实保证其单。

若 $P$ 作为左 $A$-模投射且有限生成，森田定理给出 $A,D$ 等价，故由习题 5，$D$ 拟单。反过来若 $D$ 拟单，右模 $P_D$ 非零而投射，嵌入有限自由模后至少有一个非零坐标映射，故其对偶非零，对反环应用 a) 表明其生成。右侧森田定理及 $A=\operatorname{End}_D(P)$ 遂给出 $P$ 在左侧投射且有限生成。

**c)** 若 $P$ 是极小左理想，其交换子为体，故 b) 给出 $A\simeq\operatorname{End}_D(P)$ 且 $P_D$ 有限维，所以 $A$ 单。

---
