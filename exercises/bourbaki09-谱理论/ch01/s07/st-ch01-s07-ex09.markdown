## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

设 E 为复 Banach 空间。

**a)** 设 $u \in \mathcal{L}(\mathrm{E})$。考察 $\gamma_{u}$ 与 $\delta_{u}$，即 $\mathcal{L}(\mathrm{E})$ 的由 $\gamma_{u}(v) = u \circ v$ 与 $\delta_{u}(v) = v \circ u$ 定义的自同态。我们有 $\operatorname{Sp}(u) = \operatorname{Sp}(\gamma_{u}) = \operatorname{Sp}(\delta_{u})$，其中后两个谱是相对于代数 $\mathcal{L}(\mathcal{L}(\mathrm{E}))$ 取的。

**b)** 对每个函数 $f$，只要它在 $u$ 的谱的某邻域内全纯，就有 $\boldsymbol{\gamma}_{f(u)} = f(\boldsymbol{\gamma}_{u})$ 与 $\boldsymbol{\delta}_{f(u)} = f(\boldsymbol{\delta}_{u})$。

**c)** 设 $u_{1}$ 与 $u_{2}$ 属于 $\mathcal{L}(\mathrm{E})$。设 $\varrho$ 为映射 $v \mapsto u_{1} \circ v \circ u_{2}$，它是 $\mathcal{L}(\mathrm{E})$ 的一个自同态。它的谱等于 $\operatorname{Sp}(u_{1})\operatorname{Sp}(u_{2}) \subset \mathbf{C}$。

$d)$ 设 $u_{1}$ 与 $u_{2}$ 属于 $\mathcal{L}(\mathrm{E})$。设 $\varrho$ 为映射 $v \mapsto u_{1} \circ v \circ u_{2}$，它是从 E 到 E 的 Hilbert--Schmidt 映射所成的空间 $\mathcal{L}_{2}(\mathrm{E})$ 的一个自同态。它的谱等于 $\mathrm{Sp}(u_{1})\mathrm{Sp}(u_{2}) \subset \mathbf{C}$。（应用类似的方法。）

## 解答

**a)** 写 $L_u(v)=uv$、$R_u(v)=vu$。若 $\lambda-u$ 可逆，则对应的左、右乘算子都可逆。反过来，在代数 $\mathcal L(E)$ 上，若左乘 $a=\lambda-u$ 可逆，则存在 $b$ 使 $ab=1$；再由左乘的单射性及 $a(ba-1)=0$，得 $ba=1$。右乘同理，故三个谱相同。

**b)** 左乘为连续幺代数态射，故保持全纯演算。右乘是反态射，但在 $u$ 的预解式及其生成的交换子代数上是态射；或者直接用 $R(\delta_u,\lambda)=\delta_{R(u,\lambda)}$ 对 Cauchy 演算积分。两种情况即得所求。

**c)、d)** 以 $\mathcal J$ 表示 $\mathcal L(E)$，或在 Hilbert 情形表示 Hilbert–Schmidt 空间。先观察 $L_{u_1}$、$R_{u_2}$ 在 $\mathcal J$ 上连续且可交换，且各自的谱包含于对应的 $\operatorname{Sp}(u_i)$，因为可逆的 $\lambda-u_i$ 可以用其逆在同一空间上乘。取 $\mathcal L(\mathcal J)$ 中包含这两个算子的极大交换幺子代数。它是闭的且对可逆元取逆封闭（逆与所有可交换元素仍交换），故各算子的谱不变。该交换代数的特征将乘积送到乘积，得
$$
\operatorname{Sp}(L_{u_1}R_{u_2})\subset
\operatorname{Sp}(u_1)\operatorname{Sp}(u_2).
$$

为证反向，记 $\sigma_{\rm ap}(A)$ 为近似点谱。任一谱点至少属于 $A$ 或 $A^{\mathsf t}$ 的近似点谱，因为若两者在该点都下有界，则 $A-\lambda$ 像闭且稠密、并单射，从而可逆。普通谱的边界同时属于二者的近似点谱（习题 12，对转置用其普通谱不变）。

给 $s\ne0$ 属于右端，取紧集
$$
K_s=\{\alpha\in\operatorname{Sp}(u_1):s/\alpha\in\operatorname{Sp}(u_2)\}.
$$
它离开零。取其边界点 $\alpha$，令 $\beta=s/\alpha$，则 $\alpha,\beta$ 至少一者在各自谱的边界，否则 $\alpha$ 是 $K_s$ 的内点。故可选下列两种组合之一：$\alpha\in\sigma_{\rm ap}(u_1)$ 且 $\beta\in\sigma_{\rm ap}(u_2^{\mathsf t})$，或 $\alpha\in\sigma_{\rm ap}(u_1^{\mathsf t})$ 且 $\beta\in\sigma_{\rm ap}(u_2)$。

第一种时，取单位近似本征向量 $x$、$f$，则秩一算子 $v=f(\cdot)x$ 的范数为 $1$，不论用算子范数或 Hilbert–Schmidt 范数。$L_{u_1}R_{u_2}$ 将它送到 $(u_2^{\mathsf t} f)(\cdot)u_1x$，故成为 $s$ 的近似本征向量。第二种时，取单位近似本征向量 $f$、$x$，改看 $\mathcal J'$ 上范数为 $1$ 的评价泛函 $v\mapsto f(vx)$。转置作用后它成为 $v\mapsto(u_1^{\mathsf t}f)(v u_2x)$，故是转置的近似本征向量。评价范数等于 $\|f\|\|x\|$ 可用秩一算子测试（Banach 情形应用 Hahn–Banach，并可任意逼近 $f$ 的范数）。两种情况都给出 $s$ 属于原乘法算子的谱。

若 $s=0$ 且它是上述非零乘积的极限，由闭性即可。其余情况下，至少一个因子的谱含零且零是其边界点：若一个谱含零作内点且另一谱有非零点，就已得到非零乘积趋零；若另一谱只含零，它的零自然是边界点。取该因子零谱点与另一因子的任一谱点，按同样的两种近似本征向量组合处理即可。这证明两种空间上的等式。

---
