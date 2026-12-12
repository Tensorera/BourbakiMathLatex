## 题面

设 K 为交换域，E 为 K 上的向量空间，F 为 E 的线性子空间，p 为 E 到 E/F 的典范同态，A 为满足 $f: E/F \to E$ 且 $p \circ f$ 是 E/F 的恒等同态的同态所成的集合。

**a)** 若 $f \in A$ 且 $h \in \operatorname{Hom}(\mathrm{E} / \mathrm{F}, \mathrm{F})$，则 $f + h \in A$。证明若 $f, f' \in A$，则存在唯一的 $h \in \operatorname{Hom}(\mathrm{E} / \mathrm{F}, \mathrm{F})$，使得 $f + h = f'$。因此可将 $A$ 看作一个仿射空间，其平移空间为 $\operatorname{Hom}(\mathrm{E} / \mathrm{F}, \mathrm{F})$。

**b)** 令 B 为 E 中与 F 互为补空间的线性子空间所成的集合。证明 $f \mapsto f(\mathrm{E}/\mathrm{F})$ 是从 A 到 B 的双射。因此可将 B 看作一个仿射空间，其平移空间为 $\operatorname{Hom}(\mathrm{E}/\mathrm{F}, \mathrm{F})$。

**c)** 证明若 $u$ 是 $E$ 的自同构且 $u(F) = F$，则映射 $f \mapsto u \circ f$ 是从 $A$ 到 $A$ 的仿射双射。（在 $A$ 中选取一个原点，并注意映射 $h \mapsto u \circ h$ 是向量空间 $\operatorname{Hom}(E/F, F)$ 的自同构。）由此推出映射 $F' \mapsto u(F')$ 是从 $B$ 到 $B$ 的仿射双射。

**d)** 假设 K = R 且 $\dim E < +\infty$。令 G 为紧群，$\rho$ 为 G 在 E 中的连续线性表示，满足 $\rho(s)(F) = F$ 对所有 $s \in G$。证明存在 $F' \in B$，使得 $\rho(s)(F') = F'$ 对所有 $s \in G$。（使用 c) 和 No. 2 的引理 2。）再利用 No. 1 的命题 1 重新得到此结果。

## 解答

**(a)** 以 $F$ 的包含映射把 $h:E/F\to F$ 视为到 $E$ 的线性映射。则 $p(f+h)=\operatorname{id}+0$。若 $f,f'$ 都在 $A$，有 $p(f'-f)=0$，所以 $f'-f$ 唯一作为到 $F$ 的线性映射给出所求 $h$。$A$ 非空，因为可扩充 $F$ 的基得到直和补。因此这是平移空间为 $\operatorname{Hom}(E/F,F)$ 的仿射空间。

**(b)** 若 $f$ 是截面，$f$ 单射且其像与 $F$ 交零。任意 $x=f(px)+(x-f(px))$，后一项在 $F$，所以其像确为补空间。反过来，若 $F'$ 是补空间，则 $p|_{F'}:F'\to E/F$ 线性同构，其逆作为到 $E$ 的映射是唯一具有该像的截面。通过这个双射搬运仿射结构即可。

**(c)** 记 $\bar u$ 为 $u$ 在 $E/F$ 上的诱导自同构。题给 $u\circ f$ 满足 $p(u\circ f)=\bar u$，除非 $\bar u=\operatorname{id}$，一般不再是截面。例如 $E=K^2$、$F=K\times\{0\}$，取 $u$ 在第二坐标乘一个非一的非零标量；若 $K=\mathbf F_2$，可改用 $E/F$ 二维且交换两个商坐标。对任意 $u$，正确的变换为
\[
T_u(f)=u\circ f\circ\bar u^{-1}.
\]
因 $pu=\bar u p$，它是截面；在差向量上作用为 $h\mapsto u|_F\circ h\circ\bar u^{-1}$，是线性自同构，且 $T_{u^{-1}}$ 为逆。因此是仿射双射。其截面像正是 $u(F')$，所以补空间的结论在这项修正后成立。

**(d)** 取任一截面 $f$，用 $G$ 的归一 Haar 测度作有限维向量值积分
\[
f_0=\int_G T_{\rho(s)}(f)\,ds.
\]
每项在商上的复合都是恒等，故 $f_0$ 仍是截面。$T_{\rho(s)}$ 按公式与群乘法相容，在整个线性映射空间上也是线性变换。由 Haar 左不变，$f_0$ 被每个 $T_{\rho(s)}$ 固定；由 (b)、(c) 其像是 $G$-不变补空间。

另一证明是对任一正定实内积在 $G$ 下作 Haar 平均，得到正定的 $G$-不变内积。因为 $F$ 在群作用下不变，它的正交补也不变，且作为有限维正定空间中的正交补确为所求补空间。

---
