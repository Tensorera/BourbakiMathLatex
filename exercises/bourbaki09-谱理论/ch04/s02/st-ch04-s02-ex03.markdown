## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $S \subset \mathbf{C}$ 是 $\mathbf{C}$ 的一个紧子集。设 $\varphi \colon \mathcal{C}(S) \to \mathcal{L}(E)$ 是对合代数的一个连续的含单位元态射。存在唯一的正规自同态 $u$ ，它作用在 $E$ 上，谱为 $S$，并且使得 $\varphi(f) = f(u)$ 对所有 $f \in \mathcal{L}^{\infty}(S)$ 成立。

## 解答

令 $z$ 为 $S$ 上的坐标函数，$u=\varphi(z)$。因 $z,\bar z$ 交换，$u$ 正规；由多项式在 $z,\bar z$ 中生成 $C(S)$（Stone–Weierstrass），$\varphi$ 由 $u$ 唯一确定。它是 $C(S)$ 的函数演算，满足 $\operatorname{Sp}(u)\subset S$：对 $\lambda\notin S$，$\varphi((z-\lambda)^{-1})$ 给出 $u-\lambda$ 的逆。对任意连续 $f$，$\varphi(f)=0$ 恰当 $f$ 在 $\operatorname{Sp}(u)$ 上为零，由正规算子函数演算的等距性。故只有当 $\varphi$ 忠实时，谱才等于 $S$。例如 $S=\{0,1\}$、$\varphi(f)=f(0)1$ 给出谱为 $\{0\}$ 的反例。此外 $\varphi$ 的原定义域是 $C(S)$；对有界可测函数的等式须先按 $u$ 的谱测度延拓，此时 $\varphi(f)=\int f\,dP$ 正是该延拓。

---
