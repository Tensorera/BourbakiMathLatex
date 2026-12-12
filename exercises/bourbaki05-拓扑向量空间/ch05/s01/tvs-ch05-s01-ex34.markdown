## 题面

设 E 是 Banach 空间，K 是凸的、有界的且对 $\sigma(\mathrm{E},\mathrm{E}')$ 闭的子集。假设对 K 中每个序列 $(x_{n})$，存在一个抽取的序列 $(x_{n_{k}})$，使得平均值的序列 $(x_{n_{1}}+\cdots+x_{n_{k}})/k$ 对 $\sigma(\mathrm{E},\mathrm{E}')$ 收敛。证明：对 E 上每个连续线性型 $x'$，存在 K 的一个元素 x，使得 $\langle x,x'\rangle=\sup_{y\in K} \langle y,x'\rangle$

（把假设应用于一个序列 $(x_{n})$（由 $\mathbf{K}$ 的点组成），使得 $\langle x_n, x'\rangle$ 趋于 $\sup_{y\in \mathbf{K}}\langle y, x'\rangle$）。

由此推出：若 $\mathbf{E}$ 具有习题 33 的性质 $d$ )，则 $\mathbf{E}$ 是自反空间（cf. IV, p. 57, 习题 25）。

## 解答

假设 $K$ 非空，复空间时用 $\Re x'$ 理解有序的最大化。取 $x_n\in K$ 使 $x'(x_n)$（或实部）趋于上确界。题设给一个弱收敛的子列 Cesàro 平均，平均都在 $K$，由弱闭性其限 $x\in K$。测试 $x'$ 并用标量 Cesàro 定理即得上确界。若 $E$ 有习题 33 d) 的性质，特别可对闭单位球用本题，故所有线性型都取得其范数。James 定理遂给 $E$ 自反（复情形可转到底实空间）。

---
