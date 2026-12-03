## 题面

设 L 是 K 的一个扩张。假设 K 的特征为 p > 0 且 $L = K^{1/p}$。证明群 $\mathrm{Br}(\mathrm{L}/\mathrm{K})$ 等于 $\mathrm{Br}(\mathrm{K})$ 中乘以 p 的同态的核（注意若 N 是 K 的一个有限伽罗瓦扩张，则 $N^{1/p}$ 是 L 的一个伽罗瓦扩张，且伽罗瓦群相同）。

## 解答

Frobenius $L\to K,\ x\mapsto x^p$ 是域同构。它与原包含 $K\to L$ 复合为 $K$ 上的 Frobenius。对有限 Galois $N/K$，$N^{1/p}/L$ 是同群的扩张，且是沿 $K\to L$ 的基变换（纯不可分和可分扩张线性无关）。在同调模型中，基变换先将闭链值 $N^*$ 包含到 $(N^{1/p})^*$，再经 Frobenius 同构将值取 $p$ 次幂，因此所得 Brauer 群自同态就是乘 $p$。Frobenius 识别是同构，原基变换核等于乘 $p$ 的核。

---
