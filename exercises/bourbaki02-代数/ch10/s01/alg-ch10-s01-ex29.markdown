## 题面

\* 假设环 A 是交换的且是诺特的。设 a 为 A 的一个理想。

a) 设 H 为一个 A-模，使得 H 的每个元素都被 a 的某个幂零化。证明：要使 H 是内射的，只需对每个整数 $n \geqslant 1$ 、每个被 $a^{n}$ 零化的有限生成 A-模 M，以及 M 的每个子模 $M'$ ，自然同态 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{H}) \to \operatorname{Hom}_{\mathbf{A}}(\mathbf{M}', \mathbf{H})$ 是满射。

（利用如下事实：对 A 的每个理想 b，存在一个整数 $k \geqslant 0$ 使得 $\mathfrak{b} \cap \mathfrak{a}^k \subset \mathfrak{ba}$ （AC，III，§ 3，第 1 号，推论 2）。）

b) 设 M 为一个内射 A-模。对于 $n \geqslant 1$ ，我们用 $\mathbf{H}_{n}$ 表示 M 中由被 $\alpha^{n}$ 零化的元素组成的子模；令 $\mathbf{H} = \bigcup \mathbf{H}_{n}$ 。证明 H 是一个内射 A-模。

c) 证明 A/a 的内射包络的每个元素都被 a 的某个幂零化。

## 解答

a) 用 Baer 判据。给 $f:\mathfrak b\to H$，$\mathfrak b$ 有限生成，故 $f(\mathfrak b)$ 被某 $\mathfrak a^n$ 消去。Artin–Rees 给 $k$ 使 $\mathfrak b\cap\mathfrak a^k\subseteq\mathfrak a^n\mathfrak b$，所以 $f$ 消去该交，经过 $(\mathfrak b+\mathfrak a^k)/\mathfrak a^k$ 因子化。假设让它延拓到有限生成且被 $\mathfrak a^k$ 消去的 $A/\mathfrak a^k$，再复合原商映射，即延拓到 $A$。

b) 在 a) 的测试中，把映射先视为到 $M$，由 $M$ 内射得延拓。若测试的定义域被 $\mathfrak a^n$ 消去，其延拓的像也被该幂消去，因此落在 $H$。故 $H$ 内射。

c) 对 $A/\mathfrak a$ 的包络 $E$ 应用 b)，所得挠子模是包含 $A/\mathfrak a$ 的内射子模，因而有补。本质性使补为零，所以 $E$ 的每个元素都满足所需条件。

---
