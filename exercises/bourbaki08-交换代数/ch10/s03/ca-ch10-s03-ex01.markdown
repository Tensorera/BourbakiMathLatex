## 题面

**第 1 题**

设 $\rho: A \to B$ 为 Noether 局部环之间的一个局部同态，$N$ 为一个有限生成 B-模。假设 A-模 $B$ 与 $N$ 都是平坦的。

**a)** 证明等式 $\mathrm{dp}_{\mathrm{B}}(\mathrm{N}) = \mathrm{dp}_{\kappa_{\mathrm{A}} \otimes_{\mathrm{A}} \mathrm{B}}(\kappa_{\mathrm{A}} \otimes_{\mathrm{A}} \mathrm{N})$ （考虑 N 的一个由有限生成自由 B-模组成的分解）。

**b)** 设 M 为一个有限生成 A-模。证明等式

$$
\mathrm{dp} _ {\mathrm{B}} (\mathrm{M} \otimes_ {\mathrm{A}} \mathrm{N}) = \mathrm{dp} _ {\mathrm{A}} (\mathrm{M}) + \mathrm{dp} _ {\mathrm{B}} (\mathrm{N}).
$$

（设 K（相应地，L）为 A-模 M（相应地，B-模 N）的由有限生成自由模组成的分解；证明 $K \otimes_{A} L$ 是 $M \otimes_{A} N$ 的一个由自由 B-模组成的分解。若 dp $_{A}$ (M) = m 且 dp $_{B}$ (N) = n，计算 $\mathrm{H}_{m+n}(\kappa_{\mathrm{B}} \otimes_{\mathrm{B}} (\mathrm{K} \otimes_{\mathrm{A}} \mathrm{L}))$ ，并用 $\mathrm{H}_{m}(\kappa_{\mathrm{A}} \otimes_{\mathrm{A}} \mathrm{K})$ 与 $\mathrm{H}_{n}(\kappa_{\mathrm{B}} \otimes_{\mathrm{B}} \mathrm{L})$ 来表达。

## 解答

**a)** 取 $N$ 的极小有限秩自由 $B$-分解 $L$（可向一侧无限）。$L$ 各项都在 $A$ 上平坦，且 $N$ 平坦，所以模 $\mathfrak m_A$ 后仍是分解。各微分仍在纤维环的极大理想中，因而仍极小，各次数的非零自由秩完全相同。取最高非零次即等式，也允许无穷。

**b)** 取 $M,N$ 的极小自由分解 $K,L$。第一象限双复形 $K\otimes_A L$ 各项是自由 $B$-模。先取 $L$ 的同调，只剩 $K\otimes_A N$，再因 $N$ 平坦知只有零阶 $M\otimes N$。在 $\kappa_B$ 上基变换后，复形识别成
$$
(\kappa_A\otimes_A K)\otimes_{\kappa_A}(\kappa_B\otimes_B L).
$$
两个分解都是极小的，所以微分均为零。若各自末次 $m,n$ 有限，次数 $m+n$ 的同调正是该两末次项的张量，非零，高次为零。若一个投射维数无穷，另一个非零模至少有非零零阶项，故张量分解也在任意高次非零。

---
