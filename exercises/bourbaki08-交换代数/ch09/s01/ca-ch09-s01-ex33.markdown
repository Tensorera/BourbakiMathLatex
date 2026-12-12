## 题面

**第 33 题**

**a)** 设 J' 是 J 的一个子集。设 R 是一个交换环，$R[\mathbf{X}]$ 是未定元族 $\mathbf{X} = (\mathbf{X}_{n})_{n \in \mathbf{J'}}$ 的多项式 R -代数，赋以使 $X_{n}$（对一切 $n \in J'$）的次数为 n 的 Z 型分次。对每个 $n \in J'$，设 $\varphi_{n}(\mathbf{X})$ 是 $R[\mathbf{X}]$ 中 n 次齐次的元素，其中 $X_{n}$ 的系数在 R 中可逆。则自同态 $\varphi$（环 $R[\mathbf{X}]$ 的自同态，满足 $\varphi(\mathbf{X}_{n}) = \varphi_{n}(\mathbf{X})$）是分次 R -代数 $R[\mathbf{X}]$ 的自同构。

**b)** 设 $\mathbf{J}' = \mathbf{J}$，$\mathbf{R} = \mathbf{Q}$，且 $\varphi_n(\mathbf{X}) = \Phi_n(\mathbf{X})$。对每个 $n \in \mathbf{J}$，存在唯一的元素 $\Psi_n(\mathbf{X})$（$\mathbf{Q}[\mathbf{X}]$ 的元素），它是 $n$ 次齐次的，只依赖于未定元 $(\mathbf{X}_d)_{d \in \mathbf{J}_n}$，且满足 $\Psi_n(\Phi(\mathbf{X})) = \mathbf{X}_n$。（对 $\mathbf{J}' = \mathbf{J}_{n}$ 应用 (a)。）

**c)** 若 A 是一个 $\mathbf{Q}$ -代数，则 $\Phi: \mathbf{A}^{\mathbf{J}} \to \mathbf{A}^{\mathbf{J}}$ 是双射，其逆由 $a \mapsto (\Psi_n(a))_{n \in \mathbf{J}}$ 给出。d) 若 A 是加法群无 $\mathbf{Z}$ -挠的环，则 $\Phi: \mathbf{A}^{\mathbf{J}} \to \mathbf{A}^{\mathbf{J}}$ 是单射。（把 $\mathbf{A}^{\mathbf{J}}$ 嵌入 $(\mathbf{Q} \otimes \mathbf{A})^{\mathbf{J}}$。）

## 解答

**a)** 权重都是正整数，故 $n$ 次齐次式只能是 $\varphi_n=u_n X_n+P_n((X_i)_{i<n})$，$u_n$ 为可逆元。依权重从小到大用 $X_n=u_n^{-1}(\varphi_n-P_n)$ 解出。所得递推定义了分次逆同态，逐生成元检查左右复合均为恒等。

**b)** 在由 $n$ 的因子指标生成的子代数中，$\Phi_d$ 只用到 $d$ 的这些因子，且 $X_d$ 系数是非零整数 $d$，在 $\mathbf Q$ 可逆。a) 因此给出逆的第 $n$ 个分量 $\Psi_n$，并给出权重、依赖范围和唯一性。

**c)** 把多项式互逆的恒等式对 $\mathbf Q$-代数的坐标族求值，就得到所称双射及其逆式。

**d)** 无整数挠时 $A\to\mathbf Q\otimes_{\mathbf Z}A$ 单射，且求值与它相容。在后者用 c)，立即得原映射单射。

---
