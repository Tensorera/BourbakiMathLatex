## 题面

**第 1 题**

设 $\mathfrak{g}$ 是李代数，$\mathfrak{a}$ 和 $\mathfrak{b}$ 是 $\mathfrak{g}$ 的理想（分别为特征理想）。则，集合中的 $x \in \mathfrak{g}$ 若满足 $[x, \mathfrak{b}] \subset \mathfrak{a}$，就是 $\mathfrak{g}$ 的理想（分别为特征理想），称为把 $\mathfrak{b}$ 传送到 $\mathfrak{a}$ 中的传送子。证明 $\mathcal{C}_{p+1}\mathfrak{g}$ 是把 $\mathfrak{g}$ 传送到 $\mathcal{C}_p\mathfrak{g}$ 中的传送子。

## 解答

记传送子为 $T=\{x\in\mathfrak g:[x,\mathfrak b]\subseteq\mathfrak a\}$。它是子模。若 $x\in T,\ y\in\mathfrak g,\ b\in\mathfrak b$，则 Jacobi 恒等式给出
$$
[[y,x],b]=[y,[x,b]]-[x,[y,b]]\in\mathfrak a,
$$
因为 $\mathfrak a,\mathfrak b$ 都是理想。这就是 $T$ 为理想的条件。若两理想是特征理想，则对每个导子 $D$，有 $[Dx,b]=D[x,b]-[x,Db]\in\mathfrak a$，故 $D(T)\subseteq T$。

上中心列由 $\mathcal C_0\mathfrak g=0$ 开始，$\mathcal C_{p+1}\mathfrak g/\mathcal C_p\mathfrak g$ 是 $\mathfrak g/\mathcal C_p\mathfrak g$ 的中心。取商映射下的原像即得所说的传送子。

---
