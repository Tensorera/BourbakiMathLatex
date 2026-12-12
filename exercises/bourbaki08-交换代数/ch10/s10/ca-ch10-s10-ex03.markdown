## 题面

**第 3 题** ¶

设 $\rho: A \to B$ 为局部 Noether 环之间的局部同态，使得 $\rho(\mathfrak{m}_{A})B$ 是 B 的定义理想。

**a)** 对每个 B-模 N，构造一个从 $H_{A}(N)$ 到 $H_{B}(N)$ 上的自然 A-线性同构。（利用 N 的一个内射分解，证明只需证明有 $H_{A}^{i}(J)=0$ 对所有 i>0 与每个不可分解内射 B-模 J 成立。设 q 为 $\operatorname{Ass}_{\mathrm{B}}(\mathrm{J})$ 中唯一的元素，并设 $p=\rho^{-1}(q)$。若 $p\neq m_{A}$，注意存在 $a\in m_{A}$ 使得乘法映射 $a_{J}$ 是双射。若 $p=m_{A}$，且设 I 为 A-模 J 的一个极小内射分解，注意对每个 n 有 $\operatorname{Ass}_{\mathrm{A}}(\mathrm{I}^{n})=\{\mathfrak{m}_{\mathrm{A}}\}$。）

**b)** 进而假设 B 是平坦 A-模。对每个 A-模 M，构造一个从 $\mathrm{B}\otimes_{\mathrm{A}}\mathrm{H}_{\mathrm{A}}(\mathrm{M})$ 到 $\mathrm{H}_{\mathrm{B}}(\mathrm{B}\otimes_{\mathrm{A}}\mathrm{M})$ 上的自然 B-线性同构。

## 解答

取 $\mathfrak m_A$ 的有限生成组 $\mathbf x$，用习题 7、8 的增广 Čech 复形 $\mathcal C_A(\mathbf x)$。

**a)** 作为复形，有规范识别
$$
\mathcal C_A(\mathbf x)\otimes_A N
\simeq \mathcal C_B(\rho(\mathbf x))\otimes_B N,
$$
因为逐项均是把相同乘法元在 $N$ 中倒置。$\rho(\mathbf x)$ 在 $B$ 中生成定义理想，其幂与 $\mathfrak m_B$ 的幂共尾。故两边的上同调分别计算 $H_A(N)$ 和 $H_B(N)$，同构自然且 $A$-线性。

**b)** 由平坦性，$B\otimes_A H^i(\mathcal C_A(\mathbf x)\otimes_A M)$ 等于张量后复形的第 $i$ 上同调。而后者逐项正是 $\mathcal C_B(\rho(\mathbf x))\otimes_B(B\otimes_A M)$，其上同调为 $H_B^i(B\otimes_A M)$，得到自然 $B$-线性同构。

---
