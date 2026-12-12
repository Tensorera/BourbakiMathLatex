## 题面

设 X 是无限集，F 是 X 上的一个超滤子，且 F 中诸集之交为空。对每个 $A \in F$，设 $V_{A}$ 表示子集 $\Delta \cup (A \times A)$（$X \times X$ 的）。证明：当 A 取遍 F 时，诸集合 $V_{A}$ 构成 X 上某个一致结构 $\mathcal{U}(\mathfrak{F})$ 的一致邻域基本系，且该一致结构诱导的拓扑是离散拓扑。

## 解答

每个 $V_A$ 都是一个等价关系的图：$A$ 构成一个类，其余各点各自成类。因此它含对角线，对称，且 $V_A^2=V_A$。又 $V_A\cap V_B=V_{A\cap B}$，而 $A\cap B\in\mathfrak F$。故这些关系构成一致结构的基本邻近集系。

对每个 $x\in X$，由 $\bigcap\mathfrak F=\varnothing$ 可取 $A\in\mathfrak F$ 不含 $x$。于是 $V_A(x)=\{x\}$，单点都是邻域，故诱导拓扑离散。

---
