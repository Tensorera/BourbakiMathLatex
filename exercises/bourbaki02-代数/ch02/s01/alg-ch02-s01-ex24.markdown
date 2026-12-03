## 题面

设 E 是一个 A-模，M 和 N 是 E 的两个子模。M 到 N 的传送子，记为 N:M，是由 $a \in A$ 中使 $aM \subset N$ 成立者组成的集合；它是 A 的一个双边理想，等于 $\text{Ann}((\mathbf{M} + \mathbf{N})/\mathbf{N})$ .

(a) 设 A 是一个交换环，M 是一个 A-模，N 是 M 的一个子模，x 是 M 的一个元素；证明 $N \cap Ax = (N:Ax)x$ .

(b) 设 A 是一个交换环，且 $a, b$ 为 A 的两个理想。证明 $a:b \supset a$ ，并且 $(a:b)/a$ 是同构于 $\operatorname{Hom}(A/b, A/a)$ 的一个 A-模.

## 解答

对 $a\in A$，若 $aM\subseteq N$，则 $a(M+N)\subseteq N$，反之亦然。故 $N:M$ 是商模 $(M+N)/N$ 的零化子。模的零化子是双边理想，因为对 $a$ 消去全部元素且任意 $b$，有 $(ba)x=b(ax)=0$、$(ab)x=a(bx)=0$。

**(a)** 若 $y\in N\cap Ax$，写作 $y=ax$。由交换性，对每个 $b\in A$ 有 $a(bx)=b(ax)\in N$，所以 $a\in N:Ax$。反过来，$a\in N:Ax$ 直接给 $ax\in N\cap Ax$，故得相等。

**(b)** 因 $\mathfrak a\mathfrak b\subseteq\mathfrak a$，有 $\mathfrak a\subseteq\mathfrak a:\mathfrak b$。任一 $A$ 线性映射 $A/\mathfrak b\to A/\mathfrak a$ 由 $1+\mathfrak b$ 的像 $x+\mathfrak a$ 决定。该像可任取满足 $\mathfrak b x\subseteq\mathfrak a$ 的类，此时映射为 $a+\mathfrak b\mapsto ax+\mathfrak a$。因此评估于 $1+\mathfrak b$ 给出所需的 $A$ 线性双射。

---
