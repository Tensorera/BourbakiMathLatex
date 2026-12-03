## 题面

设 F 是一个中心为 $\{e\}$ 的群，A 是它的自同构群。借助同态 Int: $F \rightarrow A$ 把 F 等同于 A 的一个子群；令 $\Gamma = A/F$。

(a) 证明扩张 $\mathbf{F} \to \mathbf{A} \to \Gamma$ 仅当 $\Gamma = \{e\}$ 时才是平凡的（注意 $\mathbf{F}$ 在 $\mathbf{A}$ 中的中心化子是 $\{e\}$）。

(b) 假设 $\Gamma = \{e\}$。证明群 G 的每个以群 F 为核的扩张

$$
\mathbf {F} \rightarrow \mathbf {E} \rightarrow \mathbf {G}
$$

都是平凡的。

## 解答

**(a)** 由 §5 第 3 题，$C_A(F)=\{e\}$，其中 $F$ 通过内自同构嵌入 $A$。若扩张平凡，就有截面 $\Gamma\to A$，其像包含于 $C_A(F)$。截面必单射，故 $\Gamma=\{e\}$。反之，若商群平凡，扩张显然平凡。

**(b)** 通过 $i$ 把 $F$ 视为 $E$ 的正规子群。限制共轭给出同态 $E\to\operatorname{Aut}(F)=\operatorname{Int}(F)$。因 $Z(F)=\{e\}$，$F\to\operatorname{Int}(F)$ 是同构，故将上述同态与它的逆复合得到收缩 $\rho:E\to F$。具体地，$(\rho,p):E\to F\times G$ 是单射，因为 $p(y)=e$ 时有 $y\in F$ 且 $\rho(y)=y$。它也满射：给定 $(f,g)$，先取 $p(y)=g$，再以 $f\rho(y)^{-1}y$ 作为原像。这给出与嵌入和投影相容的同构。

---
