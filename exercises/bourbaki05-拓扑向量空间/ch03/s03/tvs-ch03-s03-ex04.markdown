## 题面

**a)** 设 $\mathrm{E}_1, \mathrm{E}_2, \mathrm{F}$ 是三个拓扑向量空间（在 $\mathbf{R}$ 或 $\mathbf{C}$ 上）。设 $f$ 是从 $\mathrm{E}_1$ 到 $\mathrm{E}_2$ 中的连续线性映射，$\mathfrak{S}_1$ （相应地，$\mathfrak{S}_2$ ）是 $\mathrm{E}_1$ （相应地，$\mathrm{E}_2$ ）的有界子集的一个族，使得 $f(\mathfrak{S}_1) \subset \mathfrak{S}_2$ 。证明 $u \mapsto u \circ f$ 是从 $\mathcal{L}_{\mathfrak{S}_2}(\mathrm{E}_2; \mathrm{F})$ 到 $\mathcal{L}_{\mathfrak{S}_1}(\mathrm{E}_1; \mathrm{F})$ 中的一个连续线性映射。

**b)** 设 $\mathbf{E},\mathbf{F}$ 是两个拓扑向量空间，$\mathbf{M}$ 是 $\mathbf{E}$ 的一个向量子空间。设 $f$ 是从 $\mathbf{E}$ 到 $\mathrm{E / M}$ 上的典范映射，$\mathfrak{S}$ 是 $\mathbf{E}$ 的有界子集的一个族。证明映射 $u\mapsto u\circ f$ 是从 $\mathcal{L}_{f(\mathfrak{S})}(\mathrm{E / M};\mathrm{F})$ 到 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F})$ 的如下子空间上的同构：该子空间由从 $\mathbf{E}$ 到 $\mathbf{F}$ 中、且在 $\mathbf{M}$ 上为零的连续线性映射组成。

## 解答

**a)** 若 $B\in\mathfrak S_1$，则 $(u\circ f)(B)=u(f(B))$，而 $f(B)\in\mathfrak S_2$。因此目标中条件 $(u\circ f)(B)\subset V$ 的逆像恰为定义域的基本条件 $u(f(B))\subset V$。这给出连续性，线性显然。

**b)** 每个消灭 $M$ 的线性映射唯一地经过商映射分解，且商拓扑保证它连续恰好等价于分解后连续。于是得所述线性双射。继承 a) 的基本邻域等式，且 $f(\mathfrak S)$ 的每个控制集都形如 $f(B)$，故两边的全部基本条件对应，逆映射也连续。

---
