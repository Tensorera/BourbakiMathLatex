## 题面

我们称 A 的 tor 维数（记为 td(A)）为在 $\overline{\mathbf{Z}}$ 中、由满足下述条件的整数 $n$ 组成的集合的上确界：存在一个左 A-模 N 和一个右 A-模 M，使得 $\operatorname{Tor}_{n}^{\mathbf{A}}(\mathbf{M},\mathbf{N})\neq0$ 。

a) 设 $n$ 为一个整数 $\geqslant 0$ 。证明以下条件是等价的：

$\alpha)\ \mathrm{td}(\mathbf{A}) \leqslant n.$

β) 对于每个 A-模 M，我们有 $\mathrm{dpl}_{\mathbf{A}}(\mathbf{M}) \leqslant n$ （习题 7）。

$\gamma)$ 对于每个单生成 A-模 M，我们有 $\mathrm{dpl}_{\mathbf{A}}(\mathbf{M}) \leqslant n$ 。

b) 证明我们有 td(A) = td(A°) 且 td(A) ≤ dh(A)；若 A 是左诺特的，则等号成立。

## 解答

**a)** 由习题 7，$\alpha$ 等价于 $\beta$，后者蕴含 $\gamma$。若 $\gamma$ 成立，对固定右模 $N$，$\operatorname{Tor}_{n+1}^A(N,M)=0$ 对所有循环左模 $M$ 成立。把习题 7 的循环判据用于 $A^\circ$，便知 $N$ 的右平坦维数至多 $n$。因而该 Tor 对任意左模也消失，得到 $\alpha$。

**b)** Tor 的平衡性给出 $\operatorname{Tor}_r^A(N,M)\simeq\operatorname{Tor}_r^{A^\circ}(M,N)$，所以两侧 tor 维数相同。平坦维数至多投射维数，故 $\operatorname{td}(A)\le\operatorname{dh}(A)$。若 $A$ 左诺特，循环左模有限生成，其平坦维数等于投射维数。由 a) 与习题 6，两个上确界相等。

---
