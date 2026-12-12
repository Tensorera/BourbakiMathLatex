## 题面

**第 10 题**

设 A、B 是两个环，$\rho: A \rightarrow B$ 是一个同态，q 是 B 的一个素理想，$p = \bar{\rho}^{-1}(q)$ 。假设存在一个 B-模 N，使得 $N_{q}$ 是一个不化为 0 的平坦 A-模，且 $N_{q}$ 是一个有限生成 $A_{p}$ -模；则素理想 p 在 A 中是极小的。（注意 $N_{p}$ 这时是一个忠实平坦 $A_{p}$ -模，并利用 §2 第 5 节命题 11 的推论 4。）

## 解答

若 $N_\mathfrak q$ 按题面指局部化，陈述不成立。取 $A=B=\mathbb Z$、$\rho=\operatorname{id}$、$N=B$ 和 $\mathfrak q=\mathfrak p=(2)$。则 $N_\mathfrak q=\mathbb Z_{(2)}$ 非零且平坦，在 $A_\mathfrak p$ 上自由秩一，但 $(0)\subsetneq(2)$。

若原题的模指剩余模 $E=N_\mathfrak q/\mathfrak q N_\mathfrak q$，结论成立。在该读法下，$E$ 非零且平坦，并是有限生成 $A_\mathfrak p$-模（把同样的题设用于 $E$）。作为已有 $A_\mathfrak p$-作用的平坦 $A$-模，它也在 $A_\mathfrak p$ 上平坦；由局部有限生成平坦判准，$E$ 自由正秩，因而忠实。$\mathfrak pA_\mathfrak p$ 湮灭 $E$，故必为零。所以 $A_\mathfrak p$ 是域，$\mathfrak p$ 极小。这一论证也适用于题设另加 $\mathfrak q N_\mathfrak q=0$ 的情形。

---
