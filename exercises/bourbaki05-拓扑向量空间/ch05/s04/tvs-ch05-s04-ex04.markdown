## 题面

设 $\mathbf{E}$ 是一个维数为 $d$ 的复希尔伯特空间。

**a)** 对每个 $u \geqslant 0$（$\mathcal{L}(\mathrm{E})$ 中的，V, p. 45），证明存在唯一的 $v \geqslant 0$（$\mathcal{L}(\mathrm{E})$ 中的）使 $u = v^2$（把 $u$ 对角化）；我们记 $v = u^{1/2}$。

**b)** 对每个 $u \in \mathcal{L}(\mathrm{E})$，置 $\mathrm{abs}(u) = (u^{*}u)^{1/2}$。证明 u 与 $\mathrm{abs}(u)$ 有相同的范数，且我们有 $\mathrm{abs}(\symbf{\Lambda}^{n}(u)) = \symbf{\Lambda}^{n}(\mathrm{abs}(u))$（对每个整数 $n \leqslant d$）。

**c)** 设 $s_{1}(u) \geqslant s_{2}(u) \geqslant \ldots \geqslant s_{d}(u) \geqslant 0$ 是 $\mathrm{abs}(u)$ 的按重数计算的特征值序列。证明 $\|u\| = s_{1}(u)$，且对每个整数 $n \leqslant d$，$\| \symbf{\Lambda}^{n}(u)\| = s_{1}(u) s_{2}(u) \ldots s_{n}(u)$。为使 $\| \symbf{\Lambda}^{n}(u)\| = \| u\|^{n}$（对所有满足 $1 \leqslant n \leqslant d$ 的 n），必要且充分的是 $u^{*}u$ 是一个位似，换言之，u 是一个酉算子的标量倍。

## 解答

**a)** 将正算子 $u$ 正交对角化，在其正交谱块上取 $\sqrt{\lambda}$。若 $v\ge0$ 且 $v^2=u$，则它与 $u$ 交换，且在每个谱块上其特征值只能等于相应的非负根，故唯一。

**b)** 因 $\|ux\|^2=\langle u^*u x,x\rangle=\||u|x\|^2$，两范数相等。外幂尊重乘积和伴随，由楔积标准正交基或 Gram 公式可见。$\Lambda^n(|u|)$ 正（用其正特征基）且其平方是 $(\Lambda^n u)^*(\Lambda^n u)$，故由 a) 得等式。

**c)** 在 $|u|$ 的标准正交特征基上，$\Lambda^n(|u|)$ 的特征值是按不同指标取出的 $n$ 因子乘积，最大者是前 $n$ 个。所有 $n$ 都等于 $\|u\|^n$ 当且仅当全部奇异值同值（$u=0$ 另直接成立），即 $u^*u=\|u\|^2I$。非零时 $u/\|u\|$ 等距且有限维满射，因而酉。

---
