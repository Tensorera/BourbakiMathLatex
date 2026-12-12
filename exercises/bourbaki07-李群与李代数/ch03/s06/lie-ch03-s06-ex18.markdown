## 题面

**第 18 题**

设 $\Lambda$ 是李代数为 $a$ 的有限维连通交换复李群; 令 $\Lambda$ 为 $\exp_{A}$ 的核, 从而 $\Lambda$ 与 $a / \Lambda$ 对应.

**(a)** 以下条件等价:

(al) 典范映射 $\mathbf{C} \otimes_{\mathbf{Z}} \Lambda \to a$ 是单射.

(a2) A 同构于某个 $(\mathbf{C}^{*})^{n}$ 的李子群.

(a3) A 同构于群 $(\mathbf{C}^{*})^{p}\times \mathbf{C}^{q}$.

(a4) A 具有有限维忠实复线性表示.

(a5) A 具有有限维半单忠实复线性表示, 且其像是闭的.

**(b)** 以下条件等价:

(b1) 典范映射 $\mathbf{C} \otimes_{\mathbf{Z}} \Lambda \to \mathfrak{a}$ 是满射.

(b2) A 同构于群 $(\mathbf{C}^{*})^{n}$ 的一个商.

(b3) A 的任何直因子都不同构于 C.

(b4) A 的每个复线性表示都是半单的.

**(c)** 以下条件等价:

**(cl)** 典范映射 $\mathbf{C} \otimes_{\mathbf{Z}} \Lambda \to \mathfrak{a}$ 是双射.

(c2) A 同构于群 $(\mathbf{C}^{*})^{n}$.

**(d)** 令 $\mathbf{F}$ 为 $\mathbf{A}$ 的有限子群, 令 $\mathbf{A}' = \mathbf{A} / \mathbf{F}$. 证明 $\mathbf{A}$ 满足条件 $(a_i)$ (分别为 $(b_i), (c_i)$) 当且仅当 $\mathbf{A}'$ 满足相应条件.

## 解答

记 $A=\mathfrak a/\Lambda$，并置 $W=\operatorname{span}_{\mathbb C}\Lambda$。离散加法子群 $\Lambda$ 在其实线性张成中是格，因此有有限 $\mathbb Z$-基。

**(a)** 若 (a1) 成立，该格基复线性无关，可延拓为 $\mathfrak a$ 的复基。在这些坐标中立即得 $A\simeq(\mathbb C/\mathbb Z)^p\times\mathbb C^q\simeq(\mathbb C^\times)^p\times\mathbb C^q$，即 (a3)。加法 $\mathbb C$ 由 $z\mapsto(e^z,e^{iz})$ 闭嵌入 $(\mathbb C^\times)^2$：两模分别确定 $\operatorname{Re}z,-\operatorname{Im}z$，且由此可在紧集上控制原像，故为注入、浸入及闭嵌入。将此应用于每个加法因子，得到 (a2)，再将复乘法群作为对角矩阵群，得到 (a5)；(a2) 或 (a5) 均蕴含 (a4)。

为证 (a4) 蕴含 (a1)，设 $\rho$ 忠实有限维。其微分 $T:\mathfrak a\to\operatorname{End}(V)$ 单射，因为 $T(x)=0$ 意味着 $\rho(\exp(t x))=1$，从而 $x=0$。交换的复线性算子在共同广义特征空间上写作 $T(x)=\lambda_j(x)I+\nu_j(x)$，其中 $\lambda_j$ 线性，$\nu_j$ 幂零且线性依赖 $x$。当 $\gamma\in\Lambda$，$e^{T(\gamma)}=1$，故 $\lambda_j(\gamma)\in2\pi i\mathbb Z$、$\nu_j(\gamma)=0$（幂零矩阵的指数对数互逆）。于是 $\gamma\mapsto(\lambda_j(\gamma)/(2\pi i))_j$ 在 $\Lambda$ 上注射，否则 $T(\gamma)=0$。用格基写出该映射，其整数矩阵列在 $\mathbb Q$ 上独立，因而在 $\mathbb C$ 上独立。所以格基本身复线性无关，即 (a1)。

**(b)** 若 $W\ne\mathfrak a$，取非零复补空间 $E$，则 $A=(W/\Lambda)\times E$，有一个 $\mathbb C$ 直因子。反过来出现 $\mathbb C$ 直因子时，周期格在此因子的投影为零，故 $W$ 真。这等价于 (b3)。若 $W=\mathfrak a$，将 $\mathbb C^r$ 的标准基映为 $\Lambda$ 的格基，得线性满射，送 $\mathbb Z^r$ 到 $\Lambda$，因而诱导 $(\mathbb C^\times)^r\to A$ 的满射李群态射，即 (b2)。反过来，满射李群态射的微分满射（常秩与可数坐标覆盖），且把域的周期格送入 $\Lambda$。域的周期格复生成其李代数，所以 $\Lambda$ 复生成 $\mathfrak a$。

若 $W=\mathfrak a$，对任一解析复线性表示及任意 $\gamma\in\Lambda$，算子 $T(\gamma)$ 的指数为 $1$。有限维时上面的论证说明这些算子均半单；完备可赋范表示中也成立：谱映射定理使 $T(\gamma)$ 的谱为有限个 $2\pi i$ 的整数倍，取以这些点为单根的多项式 $P$，则 $(e^z-1)/P(z)$ 在谱上非零，故由函数演算有 $P(T(\gamma))=0$。所以每个这样的算子有有限个闭特征分量，且它们的投影彼此交换。取有限个复生成 $\mathfrak a$ 的周期向量，作共同特征分解；在每块上整个 $T$ 按标量作用，连通性使群亦如此。这是半单性，给出 (b4)。反过来，若 $W$ 真，取非零复线性形式 $\ell$ 消灭 $W$，它诱导 $A\to(\mathbb C,+)$。表示 $a\mapsto\begin{pmatrix}1&\ell(a)\\0&1\end{pmatrix}$ 非平凡幺幂，不半单，违反 (b4)。

**(c)** 双射等价于同时满足 (a1)、(b1)，格基本身是 $\mathfrak a$ 的复基，故 $A$ 只有 $\mathbb C^\times$ 因子；反向该标准群的格基为复基。

**(d)** $A/F$ 的李代数仍识别为 $\mathfrak a$，其周期格 $\Lambda'$ 是 $\Lambda$ 的有限指数超格，因为 $\Lambda'/\Lambda\simeq F$。张量 $\mathbb C\otimes_{\mathbb Z}-$ 后两格给出同一个空间及同一个到 $\mathfrak a$ 的映射。其单射、满射、双射性均不变，故上述三组条件都不变。

---
