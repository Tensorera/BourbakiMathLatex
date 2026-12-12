## 题面

**第 11 题**

设 A 是一个环，a 是 A 的一个理想，S 是由其在 A/a 中的典范像不是零因子的那些元素组成的 A 的乘性子集；设 $\Phi$ 是 A 的与 S 不相交的理想组成的集合中的极大元组成的集合（因而诸理想 $p \in \Phi$ 是素的，参看 §2 第 5 节命题 11）。证明：a 关于诸理想 $p \in \Phi$ 的饱和的交就是 a 本身（归结到 a = 0 的情形，并利用定理 1 的推论 1）。

## 解答

先过商 $A/\mathfrak a$。$S$ 是该商中所有非零因子的逆像；与 $S$ 不交的极大理想（在该族内取极大）都包含 $\mathfrak a$，因为加入 $\mathfrak a$ 不改变是否遇 $S$。饱和也与该商中的对应饱和相容，故可设 $\mathfrak a=0$。

令 $Q=S^{-1}A$。因 $S$ 由非零因子组成，$A\hookrightarrow Q$。$\Phi$ 恰是 $Q$ 的各极大理想收缩到 $A$ 所得的族。对 $\mathfrak p\in\Phi$，若 $\mathfrak m=S^{-1}\mathfrak p$，则 $A_\mathfrak p\simeq Q_\mathfrak m$，因为第二次局部化把 $A\setminus\mathfrak p$ 变成单位，而其中已含 $S$。若 $x$ 属于零理想关于每个 $\mathfrak p$ 的饱和，便说明它在所有 $Q_\mathfrak m$ 中为零。由局部零元判准，它在 $Q$ 中为零，再由单射知 $x=0$。

---
