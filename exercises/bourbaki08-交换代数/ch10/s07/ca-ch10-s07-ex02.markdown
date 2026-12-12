## 题面

**第 2 题**

设 A 为 Noether 环，J 为 A 的理想，$\widehat{\mathbf{A}}$ 为 A 关于 J-进拓扑的分离完备化。若 $\Lambda$-代数 $\widehat{\mathbf{A}}$（关于离散拓扑）形式光滑，则它是形式平展的（注意有 $\Omega_{\mathbf{A}}(\widehat{\mathbf{A}}) = J^{n}\Omega_{\mathbf{A}}(\widehat{\mathbf{A}})$ 对每个整数 $n$ 成立）。

## 解答

对任意 $\hat a\in\widehat A$，取 $a\in A$ 使差属于 $J^n\widehat A$。将差用 $J^n$ 在 $A$ 中的有限生成元表示。相对 $A$ 求微分后，这些生成元的微分为零，因此 $d\hat a\in J^n\Omega_A(\widehat A)$，即各 $n$ 上 $\Omega=J^n\Omega$。离散形式光滑给 $\Omega_A(\widehat A)$ 是投射 $\widehat A$-模（习题 6 取开理想零）。它是自由模的直因子，而自由模的 $J$-进拓扑分离，因为每个向量只有有限个非零坐标且 $\widehat A$ 分离。因此 $\bigcap_n J^n\Omega=0$，迫使 $\Omega=0$，即形式非分歧。合上假设即形式平展。

---
