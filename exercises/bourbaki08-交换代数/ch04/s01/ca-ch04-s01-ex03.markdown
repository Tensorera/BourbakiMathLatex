## 题面

**第 3 题**

设 M 是 A-模，N 是 M 的子模。证明每个不包含 Ann(N) 的素理想 $\mathfrak{p} \in \operatorname{Ass}(M/N)$ 都伴随于 M。给出一个属于 Ass(M/N) 而不属于 Ass(M) 的理想 p 的例子（取 A 为整环，M = A）。

## 解答

选 $c\in\operatorname{Ann}(N)\setminus\mathfrak p$，以及 $x\in M$ 使 $x+N$ 的零化子为 $\mathfrak p$。若 $a\in\mathfrak p$，则 $ax\in N$，故 $acx=0$；反之若 $acx=0$，降到 $M/N$ 得 $ac\in\mathfrak p$，由素性得 $a\in\mathfrak p$。因此 $\operatorname{Ann}(cx)=\mathfrak p$，证明结论。例取 $A=M=\mathbb Z$、$N=p\mathbb Z$，则 $(p)$ 伴随于 $M/N$，而 $\operatorname{Ass}(M)=\{0\}$。

---
