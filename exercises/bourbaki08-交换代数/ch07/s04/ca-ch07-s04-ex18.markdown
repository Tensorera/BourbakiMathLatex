## 题面

**第 18 题** ¶

设 A 为 Dedekind 整环，K 为其分式域，M、N 为 K 上有限秩 n 向量空间 V 中的两个格。设 $\mathfrak{e}_{k} = \mathfrak{e}_{k}(N, M)$ 为 N 关于 M 的不变因子（习题 14）。证明存在 V 的基 $(u_{i})_{1 \leqslant i \leqslant n}$，使 M 等于直和 $\bigoplus_{i} a_{i} u_{i}$，其中诸 $a_{i}$ 是分式理想，而 N 等于直和 $\bigoplus_{i} e_{i} a_{i} u_{i}$。（利用主理想整环上有限生成模的理论（《代数》第 VII 章 § 4 第 2 节定理 1）以及单模群 $\mathbf{SL}(n, \mathbf{A})$ 中的逼近定理（§ 2 第 4 节）。）

把这一结果推广到 A 是一族右有向的 Dedekind 整环子环之并的情形（例如 Dedekind 整环在其分式域的代数闭包中的整闭包）。

## 解答

先设 $A$ 为 Dedekind 环。乘以公共分母可先令 $N\subseteq M$；最后把 $N$ 和所有相对理想同时除以该分母即可还原。由习题 16，写 $M=\bigoplus_i P_i$，其中 $P_i=\mathfrak a_i e_i$。令 $N_0=\bigoplus_i\mathfrak e_i P_i$。只有有限多个极大理想 $\mathfrak p$ 可能使 $M_{\mathfrak p}\ne N_{\mathfrak p}$，因为 $M/N$ 被某个非零元素零化。对这些 $\mathfrak p$，局部 Smith 标准形给出一个 $M_{\mathfrak p}$ 的自同构 $g_{\mathfrak p}$，把 $(N_0)_{\mathfrak p}$ 送到 $N_{\mathfrak p}$。可使行列式为 $1$：在 $N_0$ 的对角基中用一个对角单位调整，保持 $(N_0)_{\mathfrak p}$。若秩一直接有 $N=N_0$，以下设秩至少二。

对每个所选 $\mathfrak p$，选 $l_{\mathfrak p}$ 使 $\mathfrak p^{l_{\mathfrak p}}M_{\mathfrak p}$ 包含在两个局部子格中。$g_{\mathfrak p}$ 在局部自由基下为初等矩阵之积，因为离散赋值环是局部环，可用单位主元消元。每个初等矩阵相对于 $P_i$ 的分解形如 $1+bE_{ij}$，其中 $b$ 属于 $\operatorname{Hom}(P_j,P_i)_{\mathfrak p}$。对有限生成模 $\operatorname{Hom}(P_j,P_i)$ 用中国剩余定理，可选全局系数与该局部系数模 $\mathfrak p^{l_{\mathfrak p}}$ 相同、在其他所选素理想处模相应幂为零。这给出 $M$ 的全局初等自同构。把所有这些初等自同构按各局部乘积顺序相乘，得 $g$，在各所选 $\mathfrak p$ 处与 $g_{\mathfrak p}$ 模相应幂相同。由于所比较格都包含该幂乘 $M_{\mathfrak p}$，有 $g(N_0)_{\mathfrak p}=N_{\mathfrak p}$。其余局部两者都是 $M_{\mathfrak p}$，故 $g(N_0)=N$。取 $u_i=g_K(e_i)$ 即为题求基。

若 $A$ 是有向并，选 $V$ 的一组基，将 $M,N$ 的有限生成向量的全部坐标及用于张成泛空间的非零行列式、所用分母下降至同一个阶段 $A_\lambda$ 的分式域。这样在该阶段得到同秩格 $M_\lambda,N_\lambda$，它们生成原来的格。由上一段作分解，再把各分式理想和向量扩张至 $A$。因为 $A$ 在 Dedekind 环 $A_\lambda$ 上无挠，故平坦；而行列式理想由呈示中的子式生成，与扩张标量交换。逆理想也和扩张交换，因为所用理想可逆。因此各相对不变因子正是阶段不变因子的扩张，所求分解成立。

---
