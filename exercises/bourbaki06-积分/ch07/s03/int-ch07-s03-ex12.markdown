## 题面

设 K 为交换域，E 为 K 上的向量空间，F 为 E 的线性子空间，p 为 E 到 E/F 的典范同态，A 为满足 $f: E/F \to E$ 且 $p \circ f$ 是 E/F 的恒等同态的同态所成的集合。

**a)** 若 $f \in A$ 且 $h \in \operatorname{Hom}(\mathrm{E} / \mathrm{F}, \mathrm{F})$，则 $f + h \in A$。证明若 $f, f' \in A$，则存在唯一的 $h \in \operatorname{Hom}(\mathrm{E} / \mathrm{F}, \mathrm{F})$，使得 $f + h = f'$。因此可将 $A$ 看作一个仿射空间，其平移空间为 $\operatorname{Hom}(\mathrm{E} / \mathrm{F}, \mathrm{F})$。

**b)** 令 B 为 E 中与 F 互为补空间的线性子空间所成的集合。证明 $f \mapsto f(\mathrm{E}/\mathrm{F})$ 是从 A 到 B 的双射。因此可将 B 看作一个仿射空间，其平移空间为 $\operatorname{Hom}(\mathrm{E}/\mathrm{F}, \mathrm{F})$。

**c)** 证明若 $u$ 是 $E$ 的自同构且 $u(F) = F$，则映射 $f \mapsto u \circ f$ 是从 $A$ 到 $A$ 的仿射双射。（在 $A$ 中选取一个原点，并注意映射 $h \mapsto u \circ h$ 是向量空间 $\operatorname{Hom}(E/F, F)$ 的自同构。）由此推出映射 $F' \mapsto u(F')$ 是从 $B$ 到 $B$ 的仿射双射。

**d)** 假设 K = R 且 $\dim E < +\infty$。令 G 为紧群，$\rho$ 为 G 在 E 中的连续线性表示，满足 $\rho(s)(F) = F$ 对所有 $s \in G$。证明存在 $F' \in B$，使得 $\rho(s)(F') = F'$ 对所有 $s \in G$。（使用 c) 和 No. 2 的引理 2。）再利用 No. 1 的命题 1 重新得到此结果。

## 解答

---
