## 题面

设 A 为拓扑空间，$\sigma: \mathrm{A} \to \mathrm{A}$ 为同胚。设 $\mathrm{E}_{\sigma}$ 为空间 $\mathbf{R} \times \mathrm{A}$ 关于群 $\mathbf{Z}$ 的由 $1 \cdot (t, a) = (t + 1, \sigma(a))$ 给出的作用所成的商空间。设 $p$ 为从 $\mathrm{E}_{\sigma}$ 到 $\mathbf{R}/\mathbf{Z}$ 的映射，它把元素 $(t, a)$ （$\mathbf{R} \times \mathrm{A}$ 的）的类映为 $t$ 在 $\mathbf{R}/\mathbf{Z}$ 中的类。

**a)** 证明 $E_{\sigma}$ 是以 R/Z 为底、以 A 为纤维型的局部平凡纤维空间。

在本习题的其余部分，我们假设 A 是离散拓扑空间。

**b)** 证明空间 R/Z 的每个覆叠都同构于形如 $E_{\sigma}$ 的覆叠，其中 A 为离散拓扑空间。

**c)** 证明 $E_{\sigma}$ 连通当且仅当 $\sigma$ 至多有一个轨道。

**d)** 设 B 为离散拓扑空间，$\tau$ 为 B 的一个置换。在覆叠的态射（相应地，同构）$f: E_{\sigma} \to E_{\tau}$ 所成的集与映射（相应地，双射）$\varphi: A \to B$ （满足 $\tau(\varphi(a)) = \varphi(\sigma(a))$ ，对所有 $a \in A$ ）所成的集之间构造一个双射。

## 解答

**a)** 取圆周中可连续提升到 $\mathbf R$ 的开弧 $U$。每个在 $U$ 上的轨道恰有一个代表 $(t,a)$ 使 $t$ 在选定的提升弧内。这个识别为同胚，因为各整数平移的弧开且不交，商投影开。故 $p^{-1}U\cong U\times A$。

**b)** 将给定覆叠沿 $\mathbf R\to\mathbf R/\mathbf Z$ 拉回。实直线单连通，故拉回同构于 $\mathbf R\times A$，其中 $A$ 为离散纤维。自然整数作用的生成元在此写作 $(t,a)\mapsto(t+1,\sigma_t(a))$。对每个 $a$，标签随 $t$ 局部常值，故恒定，给一个排列 $\sigma$。拉回空间对整数作用取商恢复原覆叠（可在每个开弧的平凡化中验证），得 $E_\sigma$。

**c)** 每个 $\sigma$-轨道对应一个开闭部分。该部分为任一代表标签的整条 $\mathbf R$ 线在商中的像，故连通。连通分支因此正由轨道编号，结论包括空空间。

**d)** 等式 $\tau\varphi=\varphi\sigma$ 使 $[t,a]\mapsto[t,\varphi(a)]$ 良定义且连续。反之，将覆叠态射拉到 $\mathbf R$，得 $(t,a)\mapsto(t,\varphi_t(a))$，因 $\mathbf R$ 连通和 $B$ 离散，$\varphi_t(a)$ 与 $t$ 无关；它和整数作用交换，正得所给等式。两构造互逆，且同构等价于 $\varphi$ 双射。

---
