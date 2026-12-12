## 题面

**第 5 题**

令 E 为双代数，令 $E' = \text{Hom}(E, K)$ 为其对偶，并赋予它由 E 上余代数结构通过对偶性导出的代数结构（《代数》，第 III 章，§11，第 1 号）。令 m 为从 $u \mapsto u(1)$ 到 $\mathbf{E}'$ 的同态 $\mathbf{K}$ 的核；它是 $\mathbf{E}'$ 的理想。证明，若 $u \in \mathfrak{m}^2$ 且 $x \in \mathrm{P}(\mathrm{E})$，则 $u(x) = 0$。当 $\mathbf{K}$ 是域时，证明 $\mathrm{P}(\mathrm{E})$ 是 $\mathfrak{m}^2$ 中 $\mathbf{E}^+$ 的正交补；推出 $\dim \mathrm{P}(\mathrm{E}) \leqslant \dim \mathfrak{m} / \mathfrak{m}^2$，并证明当 $\mathbf{E}$ 在 $\mathbf{K}$ 上有限秩时取等号。

## 解答

对 $u,v\in\mathfrak m$ 及 $x\in P(E)$，卷积定义给出 $(uv)(x)=u(x)v(1)+u(1)v(x)=0$，故 $\mathfrak m^2$ 消灭 $P(E)$。同时 $\mathfrak m$ 是代数同态 $u\mapsto u(1)$ 的核，因为 $1$ 是群状元。

设 $K$ 为域。由 $E=K1\oplus E^+$，限制给出 $\mathfrak m=(E^+)^*$。对 $x\in E^+$，$(uv)(x)=(u\otimes v)c^+(x)$。所有分解型泛函 $u\otimes v$ 分离 $E^+\otimes E^+$ 的点：任何张量涉及的两因子都可限制在有限维子空间，选取坐标泛函并延拓即可。因此若 $\mathfrak m^2$ 消灭 $x$，必有 $c^+(x)=0$，即 $x\in P(E)$。

限制映射 $\mathfrak m/\mathfrak m^2\to(P(E))^*$ 为满射，因为 $P(E)$ 上的每个线性形式都可延拓到 $E^+$。任意向量空间的对偶维数至少等于原维数（取基的各坐标泛函），故 $\dim P(E)\le\dim\mathfrak m/\mathfrak m^2$。若 $E$ 有限维，上述正交补关于完全对偶配对取维数即得等号。

---
