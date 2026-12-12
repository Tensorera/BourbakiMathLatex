## 题面

**第 3 题**

在积环 $\mathbf{A} = \mathbf{R}^{\mathbf{N}}$ 中，对每个 $n \in \mathbf{N}$ ，设 $\mathfrak{m}_n$ 是由那些 $f\colon \mathbf{N} \to \mathbf{R}$ （满足 $f(n) = 0$ ）组成的极大理想。证明 $\mathfrak{a} = \mathbf{R}^{(\mathbf{N})}$ 是 $\mathbf{A}$ 的一个理想，它含于诸 $\mathfrak{m}_n$ 的并，但不含于这些极大理想中的任何一个。

## 解答

有限支撑函数对加减封闭，与任意函数逐点相乘后支撑仍有限，故 $\mathfrak a$ 是理想。每个有限支撑函数在某个 $n$ 处为零，因此属于某个 $\mathfrak m_n$。反之，对每个 $n$，坐标示性函数 $1_{\{n\}}$ 属于 $\mathfrak a$ 却不属于 $\mathfrak m_n$。坐标求值满射到域 $\mathbb R$，所以每个 $\mathfrak m_n$ 确为极大理想。

---
