## 题面

设 G 是主理想整环 A 上的一个有限长度模。对于满足 $N \subset M$ 且使 G 同构于 M/N 的任意一对自由模 M 和 N，N 关于 M 的不变因子中异于 A 的那些与 G 的不变因子相同（VII，第 20 页，定义 2）；它们的个数称为 G 的秩。

a) 证明 G 的秩 r 是使 G 为其直和的循环子模的最少个数，且等于 G 的诸 $\pi$ -准素分量的秩中的最大者。b) 证明 G 的子模或商模的秩至多等于 G 的秩（把 G 视为两个秩为 r 的自由模的商）。

b) 对每个 $\lambda \in \mathbf{A}$ ，证明子模 $\lambda G$ 的秩等于 $G$ 的不变因子中不整除 $\lambda$ 的那些的个数（注意，若 $E = A / (A\alpha)$ ，则模 $\lambda E$ 同构于 $(A\lambda) / ((A\alpha) \cap (A\lambda))$ ）。由此推出，第 $k$ 个不变因子（按递减顺序，属于 $G$ ）是那些 $\lambda \in A$ 的一个最大公因子，其中 $\lambda G$ 的秩 $\leqslant r - k$ 。

c) 设 $A\alpha_{k}$ ( $1 \leqslant k \leqslant r$ ) 是 G 的不变因子，按递减顺序排列。设 H 是 G 的秩为 r - q 的子模，并设 $A\beta_{k}$ ( $1 \leqslant k \leqslant r - q$ ) 是它的不变因子，按递减顺序排列。由 b) 和 c) 推出 $\beta_{k}$ 整除 $\alpha_{k+q}$ ，对 $1 \leqslant k \leqslant r - q$ 。类似地证明，若 G/H 的秩为 r - p 且不变因子为 $A\gamma_{k}$ ( $1 \leqslant k \leqslant r - p$ )（按递减顺序），则 $\gamma_{k}$ 整除 $\alpha_{k+p}$ ，对 $1 \leqslant k \leqslant r - p$ 。

d) 反之，设 L 是秩为 r - q 的挠模，其不变因子 $A\lambda_{k}$ ( $1 \leqslant k \leqslant r - q$ ) 满足 $\lambda_{k}$ 整除 $\alpha_{k+q}$ ，对 $1 \leqslant k \leqslant r - q$ 。证明存在 G 的子模 M 和 N，使 L 同构于 M 且同构于 G/N（把 G 分解为同构于 A/A $\alpha_{k}$ 的子模的直和）。

## 解答

按理想包含递减排列，即 $\alpha_1\mid\cdots\mid\alpha_r$。

a) 对每个不可约元 $\pi$，$G/\pi G$ 的维数是 $\pi$-准素分量的循环因子数。若 $G\ne0$，任取 $\alpha_1$ 的不可约因子，它整除全部 $\alpha_i$，故最大维数为 $r$。这给出生成元数及循环因子数的下界，结构定理实现它。

题面 a) 后的第一个 b)：商由原 $r$ 个生成元的像生成。对子模取 $A^r$ 中的原像，其作为自由模的子模由至多 $r$ 元生成，再投到原子模上。由 a) 即得秩界。

第二个 b)：在 $A/\alpha_i A$ 上乘 $\lambda$ 的像零化子由 $\alpha_i/(\alpha_i,\lambda)$ 生成。这些元素依次整除（取每个素因子的指数差的正部），非单位恰对应 $\alpha_i\nmid\lambda$。故秩至多 $r-k$ 当且仅当 $\alpha_k\mid\lambda$；其最大公因子即 $\alpha_k$。

c) 取 $\lambda=\alpha_{k+q}$，则 $\lambda G$ 的秩至多 $r-k-q$，其子模 $\lambda H$ 也满足同一上界，所以 $\beta_k\mid\lambda$。对商取 $\lambda=\alpha_{k+p}$，利用 $\lambda(G/H)$ 是 $\lambda G$ 的商，同理。

d) 因 $\lambda_k\mid\alpha_{k+q}$，在因子 $A/\alpha_{k+q}A$ 内取由 $\alpha_{k+q}/\lambda_k$ 生成的子模，它同构于 $A/\lambda_kA$；模去由 $\lambda_k$ 生成的子模也得此类型。取直和，并对商杀掉前 $q$ 个因子，分别得到所求子模和商。

---
