## 题面

设 $\Phi$ 是集 $\mathcal{M}_{+}(\mathrm{X})$ （即 $\mathrm{X}$ 上正测度全体所成之集）上的一个滤子。试证：若 $\Phi$ 淡收敛，则对每个紧子集 $\mathrm{K}$ ⊂ $\mathrm{X}$ ，存在一个集 $\mathrm{M} \in \Phi$ 及一个数 $a_{\mathrm{K}} > 0$ ，使 $|\mu(f)| \leqslant a_{\mathrm{K}} \cdot \|f\|$ 对每个函数 $f \in \mathcal{K}(\mathrm{X}, \mathrm{K}; \mathbf{C})$ 及每个测度 $\mu \in \mathrm{M}$ 成立。

## 解答

对所给紧集 $K$ 取非负 $\chi\in C_c(X)$，使 $\chi\ge1$ 于 $K$。由淡收敛，实数 $\mu(\chi)$ 在滤子的某个成员 $M$ 上同有有限正上界 $a_K$。对 $\mu\ge0$ 和支撑于 $K$ 的 $f$，
$|\mu(f)|\le\mu(|f|)\le\|f\|_\infty\mu(\chi)\le a_K\|f\|_\infty$。
故同一个 $M$ 对所有这些函数成立。

---
