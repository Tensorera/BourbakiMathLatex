## 题面

设 A、B 是两个集合。对于 A × B 的每个子集 G，令 $\tilde{G}$ 为映射 $x \to G\langle\{x\}\rangle$ 从A到 $\mathfrak{P}(B)$ 。证明映射 $G \to \tilde{G}$ 是 $\mathfrak{P}(A \times B)$ 到上 $(\mathfrak{P}(B))^{\mathbf{A}}$ .

## 解答

给定 $G$，函数 $\widetilde G$ 在 $x$ 处记录所有使 $(x,y)\in G$ 的 $y$。因此从 $\widetilde G$ 可唯一恢复
$$
G=\{(x,y)\in A\times B:y\in\widetilde G(x)\}.
$$
反过来，对任意 $u:A\to\mathfrak P(B)$，用右式把 $\widetilde G$ 换成 $u$ 定义 $G$，得到 $\widetilde G=u$。这给出了逆映射，因而原映射为双射。

---
