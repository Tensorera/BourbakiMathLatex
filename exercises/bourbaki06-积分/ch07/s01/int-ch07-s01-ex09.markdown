## 题面

采用第 2 号定理 1 的证明中的记号。令 $\beta$ 为 G 上满足 $\beta(f_0) = 1$ 的唯一左 Haar 测度。证明，对每个 $f \in \mathcal{K}(\mathbf{G})$，$\mathrm{I}_g(f)$ 趋于 $\beta(f)$，关于 $\mathfrak{B}$。（令 $a$ 为映射 $g \mapsto \mathrm{I}_g(f)$ 关于 $\mathfrak{B}$ 的一个聚点。存在一个超滤 $\mathfrak{U}$，比 $\mathfrak{B}$ 更细，使得 $\mathrm{I}_g(f)$ 趋于 $a$，关于 $\mathfrak{U}$。另一方面，$\mathrm{I}_g(f)$ 趋于 $\beta(f)$，关于 $\mathfrak{U}$。）

## 解答

先取 $f\in\mathcal K_+(G)$。在存在性证明中，$I_g(f)=(f:g)/(f_0:g)$ 在一个紧实区间中取值。任取细于 $\mathfrak B$ 的超滤 $\mathfrak U$，对每个非负测试函数取 $I(f)=\lim_{\mathfrak U}I_g(f)$。该证明中的次可加性和渐近反向不等式给 $I(f+h)=I(f)+I(h)$，齐次与左不变性也逐项传给极限。并且 $I(f_0)=1$。所以极限泛函延拓成归一的左 Haar 测度，按唯一性就是 $\beta$。

若 $I_g(f)$ 沿 $\mathfrak B$ 不趋于 $\beta(f)$，则有 $\beta(f)$ 的某开邻域，其补的原像与 $\mathfrak B$ 的每个成员相交。将该集合加入滤子后细化为一个超滤，则沿该超滤的极限落在上述闭补中，与上段矛盾。因此对非负 $f$ 已证结论。

原证明在取极限之前只用此式定义非负测试函数的 $I_g$。对一般实测试函数，取自然延拓 $I_g(f)=I_g(f^+)-I_g(f^-)$，即可由两项分别收敛得到结论；若也允许复测试函数，分实虚部同理。若把最初的覆盖下确界公式直接套给负函数，则对 $f\le0$ 有 $(f:g)=0$，不能得到所称负的极限。

---
