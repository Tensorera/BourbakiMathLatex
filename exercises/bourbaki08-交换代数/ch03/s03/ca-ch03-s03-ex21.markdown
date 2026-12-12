## 题面

**第 21 题**

设 A 为交换 Noether 环，m 为 A 的理想，M、N 为两个有限生成 A-模。

**(a)** 假设 M 关于 m-进拓扑是 Hausdorff 的。证明在带 m-进拓扑的 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{N})$ 中，单射同态的集合是开的（使用第 1 节，命题 2 和 Artin–Rees 引理）。

**(b)** 假设 A 是完备 Zariski 环，m 是其拓扑的定义理想

A。对每个整数 $i$，令 $\mathbf{A}_i = \mathbf{A} / \mathfrak{m}^{i+1}$、$\mathbf{M}_i = \mathbf{M} / \mathfrak{m}^{i+1}\mathbf{M}$、$\mathbf{N}_i = \mathbf{N} / \mathfrak{m}^{i+1}\mathbf{N}$；证明拓扑 A-模 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{N})$ 同构于

$$
\varprojlim \operatorname{Hom} _ {\mathbf {A}} (\mathbf {M} _ {i}, \mathbf {N} _ {i}).
$$

推出在 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{M},\mathbf{N})$ 中，满射同态的集合是开的。

## 解答

**(a)** 固定单射 $u$。由 Artin–Rees，有 $c$ 使 $u(M)\cap\mathfrak m^{n+c}N\subseteq u(\mathfrak m^n M)$ 对所有 $n\ge0$ 成立。若 $v\in\mathfrak m^{c+1}\operatorname{Hom}_A(M,N)$ 且 $(u+v)(x)=0$，由 $x\in\mathfrak m^nM$ 可推出
$$
u(x)=-v(x)\in u(M)\cap\mathfrak m^{n+c+1}N\subseteq u(\mathfrak m^{n+1}M).
$$
由 $u$ 单射，得 $x\in\mathfrak m^{n+1}M$。从 $n=0$ 归纳，并用 $M$ 的分离性得到 $x=0$。所以整个该邻域的同态均单射。

**(b)** 因 $A$ 完备 Zariski 且 $M,N$ 有限生成，两者都是其进商的逆极限。相容的层级同态给出 $M\to N$，且任一同态都按商给出相容族，所以典范映射双射。取 $M$ 的有限个生成元，将 Hom 嵌入有限次幂 $N^r$；按 Artin–Rees，其进拓扑与该诱导拓扑相同。到第 $i$ 级 Hom 的核恰为各生成元被送入 $\mathfrak m^{i+1}N$ 的子模，因此双射也识别拓扑。最后，同态模 $\mathfrak m$ 满射当且仅当原同态满射（对余核用 Nakayama）。这是离散层级条件，故满射同态集合开放。

---
