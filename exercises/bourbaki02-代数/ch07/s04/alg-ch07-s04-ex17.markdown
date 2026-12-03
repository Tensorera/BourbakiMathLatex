## 题面

设 A 为主理想整环，$\alpha$ 是 A 的一个非零元素，并设 E 为模 A/A $\alpha$ 。则乘积 $E^{n}$ 同构于 $A^{n}/(\alpha A^{n})$ 。

a) 设 $u$ 是从 $\mathbf{E}^n$ 到 $\mathbf{E}^m$ 的一个线性映射；证明 $u$ 可由一个线性映射 $v$ （从 $\mathbf{A}^n$ 到 $\mathbf{A}^m$ ）通过过渡到商而得到。

b) 设 $A\beta_{i}$ ( $1 \leqslant i \leqslant p \leqslant \inf(m, n)$ ) 是 $v(A^{n})$ 关于 $A^{m}$ 的不变因子，按递减顺序排列；设 $q \leqslant p$ 为使得 $\alpha$ 不整除 $\beta_{i}$ 的指标 i 中最大者，并设 $\delta_{i}$ 为 $\alpha$ 与 $\beta_{i}$ 的一个最大公因子，对 $1 \leqslant i \leqslant q$ 。证明 u 的核 $u^{-1}(0)$ 是 n - q 个同构于 E 的模与 q 个分别同构于 $A/A\delta_{i}$ （ $1 \leqslant i \leqslant q$ ）的循环模的直和。若 $\alpha = \gamma_{i}\delta_{i}$ ( $1 \leqslant i \leqslant q$ )，证明模 $u(E^{n})$ 具有不变因子 $A\gamma_{i}$ 。

## 解答

a) 取 $u$ 在典范基下的矩阵，将每个元素从 $A/\alpha A$ 任意抬升到 $A$。所成矩阵定义所需 $v$。

b) 将 $v$ 化为 Smith 对角形，可逆变换模 $\alpha$ 后仍可逆。第 $i$ 个对角坐标乘 $\beta_i$，若 $\alpha\mid\beta_i$ 则为零；其余坐标恰为前 $q$ 个。对 $i\le q$，核在 $\gamma_iA/\alpha A$，同构于 $A/\delta_i A$，像同构于 $A/\gamma_i A$。其余源坐标均完全落在核里，合起来得到所述分解。$\delta_i$ 依次整除，故 $\gamma_i$ 反向整除，按该方向排列就是像的不变因子。若无非零对角作用，取 $q=0$。

---
