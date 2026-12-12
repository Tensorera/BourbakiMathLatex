## 题面

¶ 设 X, X' 是两个可度量化空间。映射 $f: \mathbf{X} \to \mathbf{X}'$ 称为波莱尔映射，如果对 X' 的每个闭子集 F'，$f^{-1}(\mathbf{F}')$ 是 X 中的波莱尔集。对每个可数的偶（相应地，奇）序数 $\alpha$，称 $f$ 是类 $\alpha$ 的，如果对 X' 的每个闭子集 F'，$f^{-1}(\mathbf{F}')$ 属于 $\mathfrak{S}_{\alpha}(\mathbf{X})$[相应地 $\mathfrak{G}_{\alpha}(\mathbf{X})$]（习题 4）；于是，对 X' 的每个开集 G'，$f^{-1}(\mathbf{G}')$ 属于 $\mathfrak{G}_{\alpha}(\mathbf{X})$[相应地 $\mathfrak{F}_{\alpha}(\mathbf{X})$]。类 0 的波莱尔映射恰好就是连续映射。

a) 特征函数 $\varphi_{\mathbf{A}}$（$\mathbf{A}$ 是 $\mathbf{X}$ 的子集）是类 $\alpha$ 的，当且仅当 $\mathbf{A} \in \mathfrak{F}_{\alpha} \cap \mathfrak{G}_{\alpha}$。

b) 设 $f: \mathbf{X} \to \mathbf{X}'$ 是类 $\alpha$ 的映射。试证：对每个子集 $\mathbf{B}' \in \mathfrak{F}_{\beta}(\mathbf{X}')$[相应地 $\mathbf{B}' \in \mathfrak{G}_{\beta}(\mathbf{X}')$]，$\overline{f}(\mathbf{B}')$ 属于 $\mathfrak{F}_{\alpha + \beta}(\mathbf{X})$[相应地 $\mathfrak{G}_{\alpha + \beta}(\mathbf{X})$]。（对 $\beta$ 用超限归纳法。）

c) 设 $f: \mathbf{X} \to \mathbf{X}'$ 是类 $\alpha$ 的映射，$g: \mathbf{X}' \to \mathbf{X}''$ 是类 $\beta$ 的映射，其中 $\mathbf{X}''$ 是第三个可度量化空间。试证 $g \circ f$ 是类 $\alpha + \beta$ 的波莱尔映射。

d) 对每个可数的偶（相应地，奇）序数 $\alpha$，设 $(\mathbf{A}_n)$ 是 $\mathbf{X}$ 的子集的序列，这些子集属于 $\mathfrak{G}_{\alpha}$（相应地，$\mathfrak{F}_{\alpha}$）且覆盖 $\mathbf{X}$。若映射 $f: \mathbf{X} \to \mathbf{X}'$ 使 $f|_{\mathbf{A}_n}$ 是类 $\alpha$ 的（对每个 $n$），则 $f$ 是类 $\alpha$ 的。对 $\mathbf{X}$ 的子集的属于 $\mathfrak{F}_{\alpha}$（相应地，$\mathfrak{G}_{\alpha}$）且覆盖 $\mathbf{X}$ 的有限序列，给出类似的结果。

## 解答

记 $\mathcal P_\alpha$ 为 $\alpha$ 偶时的 $\mathfrak F_\alpha$、奇时的 $\mathfrak G_\alpha$，记 $\mathcal S_\alpha$ 为相反的一侧。它们互为补集对偶，分别为类 $\alpha$ 映射的闭、开集逆像类。由习题 4 d)，同一侧 $\mathfrak F,\mathfrak G$ 的低阶成员均进入较高阶，且严格低阶成员也进入较高阶的两侧。于是对 $\gamma>0$，$\mathcal P_\gamma$ 恰为低阶 $\mathcal S_\xi$ 成员的可数交，$\mathcal S_\gamma$ 恰为低阶 $\mathcal P_\xi$ 成员的可数并。核对这一等价时，若某低阶成员的字母或奇偶类型不合，可提高一阶而保持低于 $\gamma$；唯一不能提高的是后继阶 $\gamma$ 的直接前驱，该阶奇偶恰相反，类型已经吻合。特别地，$\mathcal P_\alpha$ 对可数交封闭，$\mathcal S_\alpha$ 对可数并封闭，且两类都对有限并、交封闭（秩零也如此）。

**a)** 特征函数所有闭集逆像只可能为 $\varnothing,X,A,X\setminus A$。故它为 $\alpha$ 类恰要求 $A$ 及其余集均在 $\mathcal P_\alpha$，即 $A\in\mathfrak F_\alpha\cap\mathfrak G_\alpha$。

**b)** 原题若要求在 $\alpha$ 奇时仍保持 $\mathfrak F,\mathfrak G$ 的字母，则不成立。取 Thomae 函数 $f(x)=1/q$ 若 $x=p/q$ 为既约有理数，$f(x)=0$ 若 $x$ 无理。对闭集 $C$，若 $0\in C$，$f^{-1}(C)$ 的余集可数，故该逆像为 $G_\delta$；若 $0\notin C$，仅有限种分母可能出现，逆像是若干闭离散网格的闭子集的有限并，仍为 $G_\delta$。故 $f$ 是类 $1$。但 $f^{-1}(\{0\})$ 是无理数集，非 $F_\sigma$：若它是闭集的可数并，每一项因避开稠密的有理数而无处稠密，与贝尔定理矛盾。这否定 $\alpha=1,\beta=0$ 的字面表述。

正确的转移是
\[
f^{-1}(\mathcal P_\beta)\subset\mathcal P_{\alpha+\beta},
\qquad
f^{-1}(\mathcal S_\beta)\subset\mathcal S_{\alpha+\beta}.
\]
对 $\beta=0$ 正是定义。若 $\beta>0$，把成员按开头所述的正规形式表达为低阶成员的可数交或并，逐项应用归纳，并用 $\alpha+\xi<\alpha+\beta$ 对 $\xi<\beta$ 成立，便得到上式。对字母 $\mathfrak F,\mathfrak G$ 而言，若 $\beta$ 与 $\alpha+\beta$ 奇偶相同则保持，奇偶不同时则互换。

**c)** 对末空间闭集，先由 $g^{-1}$ 得 $\mathcal P_\beta$ 成员，再由 b) 得 $\mathcal P_{\alpha+\beta}$ 成员。因此 $g\circ f$ 为所述类。

**d)** 相对类别的任一成员可表示为某个同类别环境集与子空间的交：对相对开、闭集显然，按秩归纳用交、并运算与取迹交换即可。若 $A_n\in\mathcal S_\alpha$ 为可数覆盖，给定值域开集 $O$，各 $(f|_{A_n})^{-1}(O)$ 可写成 $A_n\cap B_n$，其中 $B_n\in\mathcal S_\alpha(X)$。这些交及其可数并仍在 $\mathcal S_\alpha$，故 $f$ 为类 $\alpha$。若是有限个 $\mathcal P_\alpha$ 成员覆盖，改用闭集逆像，由 $\mathcal P_\alpha$ 对有限交、并封闭，得到同样结论。

---
