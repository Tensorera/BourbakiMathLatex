## 题面

设 A 是环，I 是集合，$\symbf{\sigma} = (\sigma_{i})_{i \in \mathrm{I}}$ 是环 A 的一族自同态，$\symbf{d} = (d_{i})_{i \in \mathrm{I}}$ 是 A 的加法群的一族自同态，它们满足关系式

$$
\sigma_ {i} \circ \sigma_ {j} = \sigma_ {j} \circ \sigma_ {i} \quad \sigma_ {i} \circ d _ {j} = d _ {j} \circ \sigma_ {i} \quad d _ {i} \circ d _ {j} = d _ {j} \circ d _ {i}
$$

对 $i\in \mathrm{I},j\in \mathrm{I},i\neq j$ 以及

$$
d _ {i} (a b) = \sigma_ {i} (a) d _ {i} (b) + d _ {i} (a) b
$$

对 $i \in I$ ， $a \in A$ ， $b \in A$ 。

a) 证明存在唯一的环 B，其加法群是多项式的加法群 A[X]——这些多项式以变元族 $\mathbf{X} = (\mathrm{X}_{i})_{i \in \mathrm{I}}$ 、系数在 A 中——且其乘法具有下列性质：

(i) B 的元素 $\mathrm{X}_i$ （ $i \in \mathrm{I}$ ）两两可交换。

(ii) 对每个 $a \in A$ 与每个多重指标 $\boldsymbol{\nu} = (\nu_i)_{i \in I} \in \mathbf{N}^{(I)}$ ，a 与一个由 $\nu_i$ 个等于 $X_i$ （对每个 $i \in I$ ）的元素组成的有限序列按此顺序在 B 中的乘积是多项式 $aX^\nu$ 。

(iii) 对每个 $a \in \mathrm{A}$ 与每个 $i \in \mathrm{I}$ ，在环 B 中有关系式 $\mathrm{X}_i a = \sigma_i(a)\mathrm{X}_i + d_i(a)$ 。

b) 环 B 记作 $A[X]_{\sigma,d}$ 。它具有下列泛性质：给定环 C、环同态 $f: A \to C$ 以及 C 的一族两两可交换的元素 $(x_i)_{i \in I}$ ，使得 $x_i f(a) = f(\sigma_i(a)) x_i + f(d_i(a))$ 对每个 $a \in A$ 与每个 $i \in I$ 成立，则存在唯一的环同态 $g: B \to C$ ，它延拓 f，且使得 $g(X_i) = x_i$ 对 $i \in I$ 成立。

c) 设 J 是 I 的一个子集。把环 $\mathrm{A}[(\mathrm{X}_{i})_{i\in\mathrm{J}}]_{(\sigma_{i})_{i\in\mathrm{J}},(d_{i})_{i\in\mathrm{J}}}$ 记作 $B'$ 。对每个 $i\in I-J$ ，存在唯一的自同态 $\sigma_{i}'$ （环 $B'$ 的）与唯一的自同态 $d_{i}'$ （$B'$ 的加法群的），使得

$$
\begin{array}{l l} \sigma_ {i} ^ {\prime} (a) = \sigma_ {i} (a) & d _ {i} ^ {\prime} (a) = d _ {i} (a) \qquad \text {for a\ensuremath{\in} A}, \\ \sigma_ {i} ^ {\prime} (\mathrm{X} _ {j}) = \mathrm{X} _ {j} & d _ {i} ^ {\prime} (\mathrm{X} _ {j}) = 0 \qquad \text {for j\ensuremath{\in} J}, \\ d _ {i} ^ {\prime} (\mathrm{PQ}) = \sigma_ {i} ^ {\prime} (\mathrm{P}) d _ {i} ^ {\prime} (\mathrm{Q}) + d _ {i} ^ {\prime} (\mathrm{P}) \mathrm{Q} & \text {for P\ensuremath{\in} B , Q\ensuremath{\in} B}. \end{array}
$$

令 $\sigma' = (\sigma_i')_{i \in \mathbf{I} - \mathbf{J}}$ ，$d' = (d_i')_{i \in \mathbf{I} - \mathbf{J}}$ 。从 $\mathrm{A}[(\mathrm{X}_i)_{i \in \mathbf{I}}]$ 到 $\mathrm{A}[(\mathrm{X}_j)_{j \in \mathbf{J}}][(\mathrm{X}_i)_{i \in \mathbf{I} - \mathbf{J}}]$ 的典范双射是从环 $\mathrm{B} = \mathrm{A}[(\mathrm{X}_i)_{i \in \mathbf{I}}]_{\sigma, d}$ 到环 $\mathrm{B}'[(\mathrm{X}_i)_{i \in \mathbf{I} - \mathbf{J}}]_{\sigma', d'}$ 的一个同构。

$d)$ 若环 A 是左诺特的，则集合 I 有限；且若对每个 $i \in \mathrm{I}$ ，A 的自同态 $\sigma_i$ 都是双射，则环 $\mathrm{B} = \mathrm{A}[\mathbf{X}]_{\sigma,d}$ 是左诺特的。$e)$ 假设对每个 $i \in \mathrm{I}$ ，态射 $\sigma_i$ 是 A 上的恒等映射。设 E 是 A 的加法群的自同态环。证明存在唯一的环同态 $\psi$ ，它从 $\mathrm{B} = \mathrm{A}[\mathbf{X}]_{\sigma,d}$ 到 E，使得 $\psi(\mathrm{X}_i) = d_i$ 对 $i \in \mathrm{I}$ 成立，且对所有 $a \in \mathrm{A}$ ，态射 $\psi(a)$ 是 A 的左位似 $b \mapsto ab$ 。$f)$ 保留 $e)$ 的假设。再设 A 是系数在一个（不必交换的）环 C 中的多项式环 $\mathrm{C}[(\mathrm{T}_i)_{i \in \mathrm{I}}]$ ，且对每个 $i \in \mathrm{I}$ ，态射 $d_i$ 是 A 的导子 $\mathrm{P} \mapsto \frac{\partial\mathrm{P}}{\partial\mathrm{T}_i}$ 。证明：若 C 非零且在 $\mathbf{Z}$ 上无挠，则同态 $\psi: \mathrm{B} \to \mathrm{E}$ 是单射。证明：若 C 是特征 $p > 0$ 的环（V, §1, No. 2, p. 2），则 $\psi$ 的核是 B 的由元素 $\mathrm{X}_i^p$ （ $i \in \mathrm{I}$ ）生成的左理想。

## 解答

**a)** 在多项式的加法群上记 $L_a$ 为左乘系数 $a$，定义加法算子
$$
U_i(aX^\nu)=\sigma_i(a)X^{\nu+e_i}+d_i(a)X^\nu .
$$
不同 $U_i,U_j$ 交换，将两式展开后逐项使用题给的三种对易即可。扭导子律给出 $U_i L_a=L_{\sigma_i(a)}U_i+L_{d_i(a)}$。由这些关系，算子生成环的任一元素都可写成有限和 $\sum_\nu L_{a_\nu}U^\nu$。由于 $d_i(1)=0$、$\sigma_i(1)=1$，该算子对常数 $1$ 的作用恰是 $\sum_\nu a_\nu X^\nu$，故正规形唯一，并给出与多项式加法群的双射。把算子环的乘法传过去，即得到所求环。题给关系可将任何乘积归约到这个正规形，因此乘法唯一。

**b)** 用正规形定义 $g(\sum_\nu a_\nu X^\nu)=\sum_\nu f(a_\nu)x^\nu$。题给关系使正规形的每个归约步骤在 $C$ 中成立，故 $g$ 保乘法；由生成性它唯一。

**c)** 对 $i\notin J$，把 $a\in A$ 送到矩阵
$$
\begin{pmatrix}\sigma_i(a)&d_i(a)\\0&a\end{pmatrix},
$$
把 $X_j$ 送到 $X_j$ 在两对角线上组成的矩阵。前者由扭导子律为环同态；后者彼此交换，且与前者满足 b) 中所需的关系（逐项使用 $\sigma_i,d_i$ 与 $\sigma_j,d_j$ 的对易）。所以得到 $B'\to M_2(B')$ 的同态。取左上角及右上角，分别得到 $\sigma_i',d_i'$，且右下角为原元素。矩阵乘法立即给出扭导子律。它们分别按 $\sigma_i,d_i$ 逐项作用于正规形的系数，故唯一，而且对不同 $i$ 仍满足题设对易关系。两侧的环由相同的系数和变元及关系生成，按 b) 有相互为逆的典范同态，正规形表明正是题中双射。

**d)** 此处有限性应理解为对 $I$ 的假设；$A$ 左诺特本身不能限制给定指标集。反之如果 $A\ne0$ 且 $B$ 左诺特，则 $I$ 必有限，否则选无限多个不同变量，左理想 $\sum_{j=1}^n BX_{i_j}$ 严格递增（每个支持中的单项式有某个 $X_{i_j}$ 因子）。

若 $A$ 左诺特、$I$ 有限，且各 $\sigma_i$ 可逆，按 c) 逐个添加变量即可。单变量情形中，对左理想 $L$，令 $C_j$ 为对次数至多 $j$ 的 $L$ 元素取第 $j$ 次系数再施 $\sigma^{-j}$ 得到的左理想。左乘 $X$ 使 $C_j\subset C_{j+1}$，所以到某阶 $D$ 后稳定。对 $j\le D$ 的每个 $C_j$ 取有限生成元，为其选取对应多项式。若 $f\in L$ 次数 $n>D$，将第 $D$ 阶的所选多项式左乘 $X^{n-D}$，其第 $n$ 次系数施 $\sigma^{-n}$ 后恰为原来的归一化系数。因此这些多项式的左线性组合可消去 $f$ 的最高项。若 $n\le D$ 则直接用第 $n$ 阶的所选多项式。降次归纳说明这些有限个多项式左生成 $L$。

**e)** 在加法群的自同态环中，$d_i L_a=L_a d_i+L_{d_i(a)}$，且各 $d_i$ 交换。按 b) 得唯一的 $\psi$。

**f)** 表示中 $\sum_\nu a_\nu X^\nu$ 作用为 $\sum_\nu a_\nu\partial^\nu$。在非零有限和中，取 $a_\nu\ne0$ 且 $|\nu|$ 最小的一项，作用于 $T^\nu$。少次数的系数为零，其他等次数及高次数项中至少有一个坐标导数阶过高，因此结果为 $(\prod_i\nu_i!)a_\nu$。当 $C$ 无挠时非零，故 $\psi$ 单射。

若 $C$ 的特征 $p$ 为素数，则 $\partial_i^p=0$，所以所有带有指数至少 $p$ 的单项式属于核，它们恰张成由 $X_i^p$ 生成的左理想。模掉此理想后每项指数均小于 $p$，上面的最低次数论证适用，因为涉及的阶乘在 $C$ 中可逆。因此核就是该左理想。若题面允许合数特征，则此结论有反例：在 $C=\mathbb Z/4\mathbb Z$ 和单变量情形，$2\partial^2=0$，但 $2X^2$ 不属于由 $X^4$ 生成的左理想。

---
