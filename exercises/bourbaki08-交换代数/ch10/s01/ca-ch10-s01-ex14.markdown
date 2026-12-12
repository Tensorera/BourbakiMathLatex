## 题面

**第 14 题**

设 A 为一个完备 Noether 局部环。

**a)** 证明：若 A 的一个理想含于 A 的一个由素理想组成的序列之并，则它含于其中的一个（注意拓扑空间 A 是一个 Baire 空间，参见 TG, IX, 第 55 页，定理 1）。

**b)** 设 M 为一个具有可数生成族的 A-模。证明定理 2 的结论仍然成立（注意集合 Ass(M) 是可数的，并由 a) 推出：若 $\mathrm{prof}_{\mathrm{A}}(\mathrm{J};\mathrm{M}) > 0$ ，则存在 J 的一个元素 $x$ ，使得乘法映射 $x_{\mathrm{M}}$ 是单射）。

## 解答

**a)** 设 $I\subset\bigcup_n\mathfrak p_n$。$I=A$ 时不可能，因 $1$ 不在任何素理想；故 $I\subset\mathfrak m_A$。$I$ 在完备的极大理想进拓扑中闭且完备（Noether 局部环的理想皆闭）。Baire 定理给某个 $\mathfrak p_n\cap I$ 在 $I$ 中有内点，作为子群便含 $I\cap\mathfrak m_A^r$。若 $\mathfrak p_n=\mathfrak m_A$ 已证，否则取 $t\in\mathfrak m_A\setminus\mathfrak p_n$。对 $x\in I$，$t^rx\in I\cap\mathfrak m_A^r\subset\mathfrak p_n$，故 $x\in\mathfrak p_n$。

**b)** $M$ 是可数个有限生成子模的递增并，故 $\operatorname{Ass}(M)$ 至多可数。若深度为正，$J$ 不含于任何相伴素理想，由 a) 可取 $J$ 中的非零因子；商仍可数生成。这样逐次使用深度公式即证明定理 2(a)、(b)。

定理 2(c) 对可数生成模需要有限生成等附加条件。例如 $A=k[[t]],\,J=(t)$，$M=k((t))/k[[t]]$ 可数生成且 $JM=M$，但 $0:_M t\ne0$，深度为零。另一边，取 $M=A[1/t]$，也可数生成，在 $\mathfrak m$ 处的局部化非零而 $t$ 可逆；Koszul 复形给深度无穷。所以用支撑描述有限深度也不能照搬。

---
