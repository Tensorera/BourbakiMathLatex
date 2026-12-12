## 题面

**第 12 题**

**(a)** 设 A 为交换 Noether 环，$m_{1}$、$m_{2}$ 为 A 中包含于 A 的 Jacobson 根的两个理想；令 $A_{i}$ 为 A 关于 $m_{i}$-进拓扑的完备化。若 $m_{1} \subset m_{2}$，证明 A 上的恒等映射可按连续性延拓为从 $A_{1}$ 到 $A_{2}$ 的单射表示（参见一般拓扑，第 III 章，第 3 节，第 5 节，命题 9）。~

**(b)** 令 $n = A_1 m_2$。证明若 $A_1$ 被典范地识别为 $A_2$ 的子环，则 $A_2$ 被识别为 $A_1$ 关于 $n$-进拓扑的完备化。

## 解答

设 $\mathfrak n=\mathfrak m_2 A_1$。Noether 环的有限模完备化与取商相容，且 $\mathfrak m_1$ 在 $A/\mathfrak m_2^j$ 中幂零，所以对每个 $j\ge1$ 有相容同构
$$
A_1/\mathfrak n^j \simeq \widehat{(A/\mathfrak m_2^j)}^{\,\mathfrak m_1}\simeq A/\mathfrak m_2^j.
$$
取逆极限即给从 $A_1$ 到 $A_2$ 的典范映射，以及 (b) 所要求的 $\mathfrak n$-进完备化识别。从定义看它确实是 $A$ 上恒等的连续延拓。

为证 (a) 的单射性，$\mathfrak m_1A_1$ 在 $\operatorname{Jac}(A_1)$ 中，因为 $A_1$ 对它完备。故 $A_1$ 的每个极大理想对应该理想之商 $A/\mathfrak m_1$ 的极大理想，由假设均包含 $\mathfrak n$。$A_1$ Noether，再用 Krull 交定理得 $\bigcap_j\mathfrak n^j=0$，正是这典范映射的核。

---
