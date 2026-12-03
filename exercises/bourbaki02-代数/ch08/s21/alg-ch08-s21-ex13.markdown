## 题面

设 $\mathcal{H}$ 是 $G$ 的子群所成的一个集合。

a) 证明下列性质等价：

(i) 属于 $\mathcal{H}$ 的诸子群的共轭之并等于 G。

(ii) $G$ 的每个特征标都是属于 $\mathcal{H}$ 的子群的特征标所诱导的特征标的有理系数线性组合。

（由 VIII, 第 412 页的命题 6 推出，性质 (ii) 等价于限制同态 $\mathcal{Z}_{\mathrm{K}}(\mathrm{G})\to \bigoplus_{\mathrm{H}\in \mathcal{H}}\mathcal{Z}_{\mathrm{K}}(\mathrm{H}).$ 的单性。）

b) 设 $\mathcal{C}$ 是 G 的循环子群所成的集合；它显然具有性质 (i)。对 G 的每个循环子群 C，用 $\varphi_{\mathrm{C}}$ 表示 C 上的一个函数，它在 C 的生成元上取值 $\operatorname{Card}(\mathrm{C})$，在其他元素上取值 0。证明等式 $\operatorname{Card}(\mathrm{G}) = \sum_{\mathrm{C} \in \mathcal{C}} \operatorname{Ind}_{\mathrm{C}}^{\mathrm{G}}(\varphi_{\mathrm{C}})$。

c) 设 $C \in \mathcal{C}$。证明函数 $\varphi_{C}$ 属于子群 $\mathrm{R}_{\mathrm{K}}(\mathrm{G})$（$\mathcal{Z}_{\mathrm{K}}(\mathrm{G})$ 的由诸特征标生成的子群）（对 C 的阶用归纳法，并利用 b)）。

$d$ ) 设 $\chi$ 是 G 的一个不可约表示的特征标。证明等式 $\chi = \mathrm{Card}(\mathrm{G})^{-1}\sum_{\mathrm{C}\in \mathcal{C}}\mathrm{Ind}_{\mathrm{C}}^{\mathrm{G}}(\varphi_{\mathrm{C}}\mathrm{Res}_{\mathrm{C}}^{\mathrm{G}}(\chi))$，它给出了 $a$ ) 中性质 (ii) 的一个显式公式。

## 解答

涉及有理系数的等式在普通特征标环有理化中理解。对非模正特征可用普通特征标提升，或把整数诱导矩阵作为有理矩阵来计算；域内的迹本身不能解释任意有理系数。

a) 在复数类函数空间，各不可约特征标是一组基。限制的核是支撑于未被这些共轭覆盖的类的函数，故限制单射恰是 (i)。Frobenius 互反给诱导的总和为其伴随，故单射恰当诱导像张成。特征标基下诱导的矩阵有整数项，复数满秩与有理满秩等价，得 (ii)。

b) 对任意 $g$，展开诱导和。每个 $x\in G$ 对应的 $x^{-1}gx$ 正好生成唯一一个循环子群 $C$，其函数值 $|C|$ 与诱导公式分母约掉，故每个 $x$ 贡献 $1$，总为 $|G|$。

c) 类型上 $\varphi_C$ 是 $C$ 的虚特征标（题面这里的 $R_K(G)$ 应为 $R_K(C)$）。将 b) 应用于 $C$，再移项得 $\varphi_C=|C|-\sum_{D<C}\operatorname{Ind}_D^C\varphi_D$，按阶归纳。因而它诱导到 $G$ 后也是虚特征标。

d) 在 b) 两边乘 $\chi$。诱导公式逐项给 $\chi\cdot\operatorname{Ind}_C^Gv=\operatorname{Ind}_C^G(\operatorname{Res}_C^G\chi\cdot v)$。除以 $|G|$ 即得所求式。

---
