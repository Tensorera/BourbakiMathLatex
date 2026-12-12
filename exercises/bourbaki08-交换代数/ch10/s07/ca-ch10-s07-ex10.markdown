## 题面

**第 10 题** ¶

设 A 为完备 Noether 局部环，K 为其分式域。设 p 为 A 的素理想；用 B 表示局部环 $A_{p}$，$\widehat{B}$ 表示其完备化。

**a)** 假设 A 正则且 K 的特征为零。证明 K-代数 $K \otimes_{B} \widehat{B}$ 是绝对正则的。

**b)** 假设 A 正则且 K 的特征 p > 0，于是 A 与形式幂级数环 $k[[T_{1}, \ldots, T_{n}]]$ 等同（IX, § 3, 第 3 节, 定理 2）。用 $(k_{\lambda})_{\lambda \subset \Lambda}$ 表示子域 $k_{\lambda}$（k 的子域，包含 $k^{p}$，且使 k 是 $k_{\lambda}$ 的有限次扩张）所成的族。设 $\lambda \in \Lambda$；用 $A_{\lambda}$ 表示环 $k_{\lambda}[[T_{1}^{p}, \ldots, T_{n}^{p}]]$，$B_{\lambda}$ 表示 $A_{\lambda}$ 在素理想 $p \cap A_{\lambda}$ 处的局部环，$K_{\lambda}$ 表示 $\Lambda_{\lambda}$ 与 $B_{\lambda}$ 的分式域。证明 A-代数 B（赋予离散拓扑）关于 $B_{\lambda}$ 形式光滑（可先证明 $\widehat{B}$ 同构于 $B \otimes_{B_{\lambda}} \widehat{B_{\lambda}}$）。

**c)** 在 b) 的假设下，证明 $K \otimes_{B} \widehat{B}$ 的每个局部环都形如 $(\widehat{B})_{\mathbf{r}}$，其中 $\mathfrak{r} \in \operatorname{Spec}(\widehat{B})$ 且 $\mathfrak{r} \cap B = \{0\}$，并且它在 K 上关于 $K_{\lambda}$ 形式光滑。由此推出 K-代数 $K \otimes_{B} \widehat{B}$ 是绝对正则的（证明 K 的子域族 $\{K_{\lambda}\}_{\lambda \in \Lambda}$ 是递减有向的，且 $\bigcap_{\lambda \in \Lambda} K_{\lambda} = k^{p}((T_{1}, \ldots, T_{n}))$；然后应用习题 9）。

**d)** 回到一般情形。证明 A 是 Grothendieck 环（§ 6, 习题 5）；若 $\mathfrak{q} \in \operatorname{Spec}(B)$，需要证明 $\kappa(\mathfrak{q})$-代数 $\kappa(\mathfrak{q}) \otimes_{\mathrm{B}} \widehat{\mathrm{B}}$ 是绝对正则的；把 A 换成 $\mathrm{A}/(\mathrm{A} \cap \mathfrak{q})$ 后可假设 $\Lambda$ 是整环且 $\mathfrak{q} = \{0\}$；将利用 IX, § 2, 第 3 节, 定理 3 与 § 3, 第 3 节, 定理 2 化为 A 是完备正则局部环的情形。

## 解答

**a)** $B$ 正则局部，所以其完备化也正则。$K\otimes_B\widehat B$ 是 $\widehat B$ 的局部化，故正则。特征零域没有非平凡有限纯不可分扩张，故这里正则即绝对正则。

**b)** 法文所指的是 $\widehat B$ 在 $B$ 上相对于 $B_\lambda$ 的形式光滑性。按变量指数模 $p$ 和 $k/k_\lambda$ 的有限基分组，$A$ 有限自由于 $A_\lambda$。且 $A^p\subset A_\lambda$，故谱映射双射（每个元素的 $p$ 次幂已在基环上），$B$ 是 $A$ 在 $B_\lambda$ 上的基变换。$B$ 中两种极大理想进拓扑共终，所以有限模的完备化公式给 $\widehat B=B\otimes_{B_\lambda}\widehat B_\lambda$。对这个张量积作相对微分，$\widehat B\otimes_B\Omega_{B_\lambda}(B)$ 是 $\Omega_{B_\lambda}(\widehat B)$ 的直因子（另一项来自 $\widehat B_\lambda$）。习题 7 取离散拓扑即给所述相对形式光滑。

**c)** 记 $U_i=T_i^p$。局部化于 $B\setminus\{0\}$ 得给定局部环描述。相对微分的分裂在两端局部化后仍分裂，且 $B_\lambda$ 的非零元都已可逆，故局部环在 $K$ 上相对于 $K_\lambda$ 形式光滑。

可用固定 $p$-基的余有限子集生成的 $k_\lambda$ 作为递减有向子族，交为 $k^p$，由 $p$-单项式的有限支撑可见。对这些 $\lambda$，$\bigcap_\lambda\operatorname{Frac}(k_\lambda[[\mathbf U]])=\operatorname{Frac}(k^p[[\mathbf U]])=K^p$。为证困难的包含，将各域兼容嵌入迭代 Laurent 级数域，公共分式 $f$ 的每个系数都在 $k^p$。写 $f=g/h$，$g,h\in k[[\mathbf U]]$，取 $k^p$-线性泛函 $k\to k^p$ 对 $h$ 的某个非零系数非零，逐系数施加。由于 $f$ 的系数在 $k^p$，且迭代 Laurent 乘积的每个系数按分层计算为有限和，得到 $f h'=g'$、$h'\ne0$，其中 $g',h'\in k^p[[\mathbf U]]$。这就是所需表示。题面交的变量应理解为 $T_i^p$，因为它是分式域的 $p$ 次幂子域。

一般不宜要求全部有限指数子域都递减有向。反例可取 $k=\mathbf F_p(x_i:i\ge0)$，使导子 $S$ 仅把偶数指标的 $x_i$ 送到 $x_{i+1}$、$T$ 仅把奇数指标的送到 $x_{i+1}$。两者 $p$ 次迭代为零，且各有 $t$ 使导子作用于 $t$ 得一（取相邻变量比值）。从最高阶导数逐次消去可把 $k$ 写成其核上以 $1,t,\dots,t^{p-1}$ 为基，所以两核各指数 $p$。但它们的交被 $[S,T]^{p^j}$ 对所有 $j$ 杀掉；这些导子在 $x_i$ 上给非零符号倍的 $x_{i+2p^j}$，因而在 $k$ 上线性独立（对任何有限关系取够大的 $i$，新变量超出系数所用的范围）。故交在 $k$ 中的指数无限。取上述余有限子族即可完成原判据。

$\widehat B$ 正则，故所讨论的各局部环正则。对有向子族应用习题 9(b)，再用命题 8，得各局部环绝对正则；于是整个泛纤维绝对正则。

**d)** 完备化与模去原环素理想相容，因此检查 $B$ 某素点上的形式纤维，可先把 $A$ 模掉该素点在 $A$ 的缩回，化为完备局部整环的泛形式纤维。由 Cohen 结构和正规化形式，完全局部整环 $A$ 有一个完全正则局部子环 $R$，使 $A$ 有限于 $R$。给 $A$ 的素点 $\mathfrak p$，设 $\mathfrak p_0$ 是其在 $R$ 的缩回。$A\otimes_R\widehat{R_{\mathfrak p_0}}$ 分解成 $\mathfrak p_0$ 上方各局部环的完备化之有限直积，因为有限半局部代数的完备化可用两种共终拓扑及中国剩余定理比较。于是 $\widehat{A_\mathfrak p}\otimes_A K$ 是 $K\otimes_R\widehat{R_{\mathfrak p_0}}$ 的一个直因子。后者是 $R$ 的泛形式纤维沿 $\operatorname{Frac}R\to K$ 的有限域扩张，故由 a)–c) 和 §6 的有限域换基保持绝对正则。直因子仍绝对正则。各纤维均如此，所以 $A$ 为 $G$ 环。参见 [完备局部环的形式纤维判据](https://stacks.math.columbia.edu/tag/07PS)。

---
