## 题面

**第 10 题**

**(a)** 设 $\rho: A \to B$ 是环同态。证明：对每个左理想 $a$ ——属于 $A$ ，且是子集 $M$ （属于 $A$ ）的左零化子——有 $\rho^{-1}(Ba) = a$ 。

**(b)** 由 (a) 导出同态 $\rho: A \to B$ 的一个例子，使右 A-模 $B$ 不是平坦的，但 $\bar{\rho}^{-1}(Ba) = a$ 对每个左理想 $a$ （属于 $A$ ）都成立（参看 §2 习题 17、《代数学》第八章 §3 习题 11、§2 习题 6 以及第九章 §2 习题 4）。

## 解答

**(a)** 原假设还须有 $\rho$ 单射。确实，若 $\mathfrak a=\{x:xM=0\}$ 且 $\rho(x)\in B\rho(\mathfrak a)$，则对每个 $m\in M$ 有 $\rho(xm)=\rho(x)\rho(m)=0$，因为 $\rho(\mathfrak a)\rho(m)=0$。单射时即 $xM=0$，且反向包含显然。英文本同样未写单射；反例为 $\mathbb Z\to\mathbb Z/2$，$M=\{1\}$，此时 $\mathfrak a=0$ 而其扩张的逆像为 $2\mathbb Z$。

**(b)** 取 $A=k[\epsilon]/(\epsilon^2)$，其三个理想 $0,(\epsilon),A$ 分别为 $1,\epsilon,0$ 的零化子。令 $B=A\times k$，$\rho(a)=(a,\bar a)$，其中 $\bar a$ 是模 $(\epsilon)$ 的类。因此 $\rho$ 单射，(a) 的正确版本给出每个左理想都等于其扩张的逆像。作为右 $A$ 模，$B\simeq A\oplus k$，而 $k$ 不平坦：包含 $(\epsilon)\hookrightarrow A$ 与 $k$ 张量后是从非零 $k$ 出发的零映射。故 $B$ 不平坦。

---
