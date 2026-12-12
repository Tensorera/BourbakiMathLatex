## 题面

**第 22 题**

设 A 是 Noether 整环，K 是它的分式域，A' 是 K 中包含 A 的子环。设 A 在 A' 中整闭，且对 A 的每个素理想 p，存在素理想 $p'$（属于 $A'$），位于 p 之上。用反证法论证：设 $x \in A' \cap C A$，令 $a = A \cap (x^{-1} A)$，它是异于 A 的理想。设 p 是与 A/a 相伴的素理想；则传递子 b = a: p 异于 a（第四章 §1 第 4 节命题 9），因而存在 $y \in b$，使得 $xy \notin A$，且

$$
x y p \subset p A ^ {\prime} \cap A = p;
$$

由此得出矛盾。）

## 解答

要证 $A'=A$。若 $x\in A'\setminus A$，置 $\mathfrak a=(A:_A x)=\{a\in A:xa\in A\}$。它是真理想，且含 $x$ 的一个非零分母，故非零。取 $\mathfrak p\in\operatorname{Ass}_A(A/\mathfrak a)$，则存在 $y\in A\setminus\mathfrak a$ 使 $\mathfrak p=(\mathfrak a:y)$。于是 $xy\notin A$，且对 $z\in\mathfrak p$ 有 $xyz\in A$。又 $xy\in A'$，所以 $xy\mathfrak p\subseteq\mathfrak p A'\cap A$。因存在 $\mathfrak p'$ 位于 $\mathfrak p$ 上，该交包含于 $\mathfrak p'\cap A=\mathfrak p$，反向包含显然。故乘以 $xy$ 保持 $\mathfrak p$。

$\mathfrak p$ 是非零有限生成 $A$-模（它包含 $\mathfrak a$，且 $A$ Noether）。作为 $K$ 的非零子模，它在 $A[xy]$ 下忠实。有限忠实模的整性判据使 $xy$ 整于 $A$，但 $xy\in A'$，由相对整闭性得 $xy\in A$，矛盾。

---
