## 题面

**第 19 题** \*

确定高为 2 的赋值的环中的准素理想（参见第 VI 章）；由此给出一个环的例子，其中存在不能写成准素理想族（有限或无限）的交的理想，尽管该环中只有两个不同的素理想。 *

## 解答

写 $\mathfrak p$ 为外层正值（在非平凡凸子群 $\Gamma_1$ 外）的素理想，$\mathfrak m$ 为极大理想。该赋值整环的谱为 $0\subsetneq\mathfrak p\subsetneq\mathfrak m$。$0$ 准素；任一真理想不含于 $\mathfrak p$ 时，其根是 $\mathfrak m$，因其含某个内层正值，所有正值的某个倍数都超过它，故这些理想都准素。剩下的非零理想 $I\subseteq\mathfrak p$ 的根是 $\mathfrak p$，因为 $\Gamma/\Gamma_1$ 为秩一且 $\mathfrak p$ 外的值的任意倍数仍在 $\Gamma_1$ 中。它们为 $\mathfrak p$-准素恰当它们对 $A\setminus\mathfrak p$ 饱和，即为某个 $A_\mathfrak p$ 的非零真理想的收缩；后一个秩一赋值环的所有非零真理想都准素。等价地，这些 $I$ 的成员条件只依赖值在 $\Gamma/\Gamma_1$ 中的像。这给全体分类。

取 $t$ 赋值为外层正值 $\gamma$，令 $I=tA$。取内层正值 $\delta\in\Gamma_1$，可选 $s,x$ 使 $v(s)=\delta$、$v(x)=\gamma-\delta$。则 $s\notin\mathfrak p$，$x\notin I$，但 $sx\in I$，故 $I$ 不饱和。它不能是准素理想的交：任何含 $I$ 的 $\mathfrak m$-准素理想都含 $\mathfrak p$，故如果只用这些，交仍含 $\mathfrak p$；若还用 $\mathfrak p$-准素理想，后者都饱和且包含于 $\mathfrak p$，交仍饱和。零理想不能用作包含 $I$ 的因子。最后在 $A/t^2A$ 中，只有 $\mathfrak p,\mathfrak m$ 的像是素理想，而 $I/t^2A$ 不能有准素分解，否则由第 13 题 (a) 将其拉回便给出 $I$ 的这种分解。

---
