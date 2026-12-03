## 题面

设 M 是一个 A-模，N 是 M 的一个直因子子模。

a) 证明 N 在 M 的双交换子 $A_{M}^{\prime\prime}$ 下稳定。

b) 证明每个从 N 到 M 的 A-线性映射都是 $A_{M}^{\prime\prime}$-线性的。

c) 证明在 N 上的限制定义一个环同态 $A_{M}^{\prime\prime} \to A_{N}^{\prime\prime}$。

d) 假设 M/N 是一些同构于 N 的商的子模之和。证明典范同态 $A_{M}^{\prime\prime} \rightarrow A_{N}^{\prime\prime}$ 是单的。若 N 是平衡的，则 M 亦然。

## 解答

令 $M=N\oplus L$，记 $p:M\to N$ 为投影、$i:N\to M$ 为包含。

**a)** $ip\in\operatorname{End}_A(M)$。任意 $u\in A_M''$ 与 $ip$ 交换，因此保持其像 $N$ 和核 $L$。

**b)** 若 $f:N\to M$ 为 $A$-线性，$fp$ 是 $A$-自同态，故 $u(fp)=(fp)u$。限制到 $N$ 并用 a)，得到 $uf=f(u|_N)$。

**c)** 对任意 $v\in\operatorname{End}_A(N)$，应用 b) 于 $iv$，即知 $u|_N$ 与 $v$ 交换。所以限制落入 $A_N''$，且保持和、积、单位。

**d)** 若 $u|_N=0$，则 b) 说明 $u$ 杀死每个 $A$-线性映射 $N\to M$ 的像。按假设，将 $M/N$ 用 $L$ 识别后，$L$ 是若干从 $N$ 到 $L$ 的映射的像之和。故 $u$ 也杀死 $L$，得到单射性。若 $N$ 平衡，给定 $u\in A_M''$，取 $a\in A$ 使 $a_N=u|_N$，单射性便给出 $u=a_M$，所以 $M$ 平衡。

---
