## 题面

**第 16 题** ¶

设 A 为 Macaulay 环，M 为一个具有有限投射维数的 A-模。证明为使 M 是平坦的，必要且充分的是：对 A 的每个由完全割序列生成的理想 J，典范同态 $J \otimes_{A} M \to JM$ 是双射（用对序列长度的归纳法证明这个条件蕴含 $\operatorname{Tor}_{i}^{A}(A/J, M) = 0$ （对一切 i > 0），然后通过对 n 的递降归纳法证明 $\operatorname{Tor}_{n}^{A}(N, M) = 0$ （对每个有限生成 A-模 N 及每个整数 n > 0））。例子：Dedekind 环上的无挠模是平坦的（参看 VII, § 2, 习题 14）。

## 解答

正合列 $0\to J\to A\to A/J\to0$ 说明给定映射单射恰当 $\operatorname{Tor}_1(A/J,M)=0$；它总满射。对完全割序列长度归纳可知它在 $M$ 上逐项正则：前一段的 Koszul 复形张量后已在正次正合，追加一项的映射锥在次数一的同调就是该末项在前段商上的乘法核，而这个同调由假设为零。因此对这些 $J$，所有 $\operatorname{Tor}_{>0}(A/J,M)$ 为零。正则序列的幂也包含在此结论。

从 $n>\operatorname{pd}M$ 开始向下归纳。若 $\operatorname{Tor}_{n+1}(-,M)=0$，则 $\operatorname{Tor}_n(-,M)$ 保持单射。固定素点 $\mathfrak p$，在 $\mathfrak p$ 内选长度 $\operatorname{ht}\mathfrak p$ 的 $A$-正则序列（可用沿闭集深度和 Macaulay 性）；它在 $A_\mathfrak p$ 上成参数组，所生成的 $J$ 完全割。Artin 局部环 $A_\mathfrak p/J_\mathfrak p$ 含一个 $\kappa(\mathfrak p)$ 的 socle 子模。用保持单射和此前消失，得 $\operatorname{Tor}_n^{A_\mathfrak p}(\kappa(\mathfrak p),M_\mathfrak p)=0$。又 $A/\mathfrak p$ 到其在 $\mathfrak p$ 的局部化是单射，故 $\operatorname{Tor}_n^A(A/\mathfrak p,M)=0$。用有限模的素滤链和 Tor 长列，得到对一切有限生成模的消失；任意模是有限生成子模的有向并，而 Tor 保有向极限。完成下降归纳后取 $n=1$，得 $M$ 平坦。反方向平坦直接给单射。

在 Dedekind 环，非零局部参数是 DVR 生成元，局部无挠使乘法单射，故上述平坦性条件成立（也可直接在各 DVR 上用主理想判据）。

---
