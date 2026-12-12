## 题面

**第 17 题**

设 K 是一个域。令 T 为一个不定元，且 $L = K((T))$；L 具有一个规范赋值（形式幂级数的阶），从而成为完备赋值域。

**(a)** 设 $\mathrm{V}$ 是 $\mathbf{K}$ 上的有限维向量空间。则 $\mathrm{V}_{(\mathbb{L})}$ 规范地具有完备可度量化的拓扑向量空间结构（《拓扑向量空间》，第 I 章第 2 节第 3 号，定理 2）。设 $(x_{p})_{p\in \mathbb{Z}}$ 是 $\mathrm{V}$ 中元素组成的族，且 $x_{p} = 0$ 对于小于某个整数的 $p$ 成立。则级数 $\sum_{-\infty}^{+\infty}x_p\mathrm{T}^p$ 在 $\mathrm{V}_{(\mathrm{L})}$ 中收敛，并且 $\mathrm{V}_{(\mathrm{L})}$ 的每个元素都能唯一地以这种方式表示。（取 V 的一个基。）

**(b)** 向量空间 $\mathcal{L}_{\mathrm{L}}(\mathrm{V}_{(\mathrm{L})}) = \mathcal{L}_{\mathrm{K}}(\mathrm{V})_{(\mathrm{L})}$ 具有规范的完备可度量化拓扑向量空间结构。 $\mathrm{V}_{(\mathrm{L})}$ 的每个自同态都能唯一地表示为 $\sum_{-\infty}^{+\infty}u_p\mathrm{T}^p$ 的形式，其中 $u_{p}\in \mathcal{L}_{\mathrm{K}}(\mathrm{V})$，且当 $u_{p}$ 小于某个整数时 $p$ 为零。

**(c)** 如果 $\mathbf{K}$ 的特征为 0 且 $u\in \mathcal{L}_{\mathrm{K}}(\mathrm{V})$，则记作

$$
e ^ {\mathrm{Tu}} = 1 + \frac {1}{1 !} u \mathrm{T} + \frac {1}{2 !} u ^ {2} \mathrm{T} ^ {2} + \dots \in \mathcal {L} _ {\mathrm{L}} (\mathrm{V} _ {(\mathrm{L})}).
$$

若 $x \in V$ 满足 $ux = 0$，则 $e^{Tu}.x = x$。

**(d)** 若 W 是 K 上另一个有限维向量空间，且 $v \in \mathcal{L}_{\mathrm{K}}(\mathrm{W})$，则 $e^{\mathrm{T}(u \otimes 1 + 1 \otimes v)} = e^{\mathrm{T}u} \otimes e^{\mathrm{T}v}$。

**(e)** 由 (c) 和 (d) 推出，若 V 具有一个（不必结合的）代数结构且 u 是 V 的导子，则 $e^{Tu}$ 是代数 $V_{(L)}$ 的自同构。

## 解答

**(a)** 取 $V$ 的一个 $K$-基，将 $V_{(L)}$ 识别为 $L^d$。取坐标的最大赋值范数给出完备度量，各换基矩阵及其逆连续，故拓扑与所取基无关。逐坐标展开为 Laurent 级数即可，因坐标有限，所出现指数有共同下界。系数基于 $K$，从各坐标的唯一性即得向量系数的唯一性。

**(b)** 有限维下，延拓标量映射 $\mathcal L_K(V)\otimes_K L\longrightarrow\mathcal L_L(V_{(L)})$ 由矩阵单位看出是同构。将（a）用于端同态空间，得到所述拓扑与展开。此处是 $p$ 足够小时 $u_p=0$。

**(c)** 指数级数的第 $j$ 项属于 $T^j\mathcal L_K(V)[[T]]$，故收敛。若 $ux=0$，则一切正次幂 $u^jx$ 均为零，结论成立。

**(d)** $u\otimes1$ 与 $1\otimes v$ 可交换。将指数按 $T$ 次数逐项比较，二项式定理给出所述乘积；每个次数只涉及有限和。

**(e)** 设 $m:V\otimes V\to V$ 为乘法。导子条件是 $um=m(u\otimes1+1\otimes u)$，故
$$
e^{Tu}m=m e^{T(u\otimes1+1\otimes u)}=m(e^{Tu}\otimes e^{Tu}).
$$
这表明 $e^{Tu}$ 保乘法，且其逆为 $e^{-Tu}$。

---
