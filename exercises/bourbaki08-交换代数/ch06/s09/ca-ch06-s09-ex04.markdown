## 题面

**第 4 题**

**(a)** 设 K 为交换域，v 为 K 上的赋值，且 K 关于 v 为 Hensel（§ 8，习题 6）。进一步假设 K 与 v 的剩余域 k 的特征均为 0。证明 v 的环 A 中存在子域 $K_{0}$，使得典范映射 $A \rightarrow k$ 限制在 $K_{0}$ 上时，是从 $K_{0}$ 到 k 的同构。（令 H 为 A 的子域，使 H 在典范映射下的像同构于 k 的子域 E；证明若 $E \neq k$，则 A 中存在 $\alpha \notin H$，使得 K 的子域 $\mathrm{H}(\alpha)$ 包含于 A，且典范同构于 $\mathrm{E}(\bar{\alpha})$，其中 $\bar{\alpha}$ 是 $\alpha$ 在 k 中的类；根据 $\bar{\alpha}$ 在 E 上代数或超越分两种情形。）

**(b)** 进一步假设 v 是离散赋值且 K 关于 v 完备；由 (a) 推出 K 同构于形式幂级数域 $k((\mathbf{T}))$。

## 解答

**(a)** 因 $K$ 与 $k$ 特征均为零，$A$ 包含 $\mathbb Q$ 且剩余映射在其上单射。在 $A$ 中选择剩余映射单射的极大子域 $H$（链的并仍满足条件），记其像为 $E\subset k$。若 $E\ne k$，取 $\bar\alpha\in k\setminus E$。超越情形下任取提升 $\alpha\in A$，则每个非零 $H$ 系数多项式在 $\alpha$ 处的值为单位，所以其分式组成的 $H(\alpha)$ 也在 $A$ 中并同构地映到 $E(\bar\alpha)$。代数情形下，将 $\bar\alpha$ 的首一最小多项式借 $H\simeq E$ 提升到 $H[X]$；它在 $\bar\alpha$ 处有单根（特征零），由 Hensel 引理得提升根 $\alpha$。提升多项式在 $H$ 上不可约，其余次数较低的非零多项式在 $\alpha$ 的值为单位，故此处也得到 $H(\alpha)\simeq E(\bar\alpha)$。两种情形均与极大性矛盾，所以 $H\simeq k$。

**(b)** 取一致化元 $T$，通过 (a) 将 $k$ 视为 $A$ 中的系数域。任一 $x\in A$ 可先取其剩余类 $a_0\in k$，然后对 $(x-a_0)/T$ 重复，得到唯一的 $T$-进展开 $\sum a_nT^n$。反之由完备性所有此种级数收敛。展开的加法及乘法与模 $T^n$ 的逐项运算相容，故给出 $A\simeq k[[T]]$；取分式域即得 $K\simeq k((T))$。

---
