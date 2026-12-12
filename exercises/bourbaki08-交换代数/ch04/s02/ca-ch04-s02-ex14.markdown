## 题面

**第 14 题**

**(a)** 把第 1 节的命题 3 推广到任意环。

**(b)** 设 M 是 A-模，使得对 A 的每个乘性子集 S，典范映射 $M \rightarrow S^{-1}M$ 的核为 $\{0\}$ 或 M。证明 $\{0\}$ 在 M 中是准素的（对 A 中所有 $a \neq 0$ ，考虑由 $a^{n}$ （ $n \geqslant 0$ ）组成的乘性子集）。

## 解答

**(a)** 对任意交换环，可用弱伴随素给出 $\operatorname{Ass}_f(N)\subseteq\operatorname{Ass}_f(M)\subseteq\operatorname{Ass}_f(N)\cup\operatorname{Ass}_f(M/N)$。若 $\mathfrak p$ 在某个 $\operatorname{Ann}x$ 上极小，且 $\operatorname{Ann}(x+N)\subseteq\mathfrak p$，则它在这个较大的理想上仍极小，给右侧的商项。否则有 $a\notin\mathfrak p$ 使 $ax\in N$，此时 $\operatorname{Ann}x\subseteq\operatorname{Ann}(ax)\subseteq\mathfrak p$，因而给右侧的子模项。左包含由子模中的元素零化子不变。原命题对通常 $\operatorname{Ass}$ 的短正合包含本身也无需 Noether 性，取 $\operatorname{Ann}x=\mathfrak p$ 同证。

**(b)** 须取 $M\ne0$，因为零模满足核条件而其零子模不是准素的。对 $a\in A$ 用幂集局部化，其核由被某个 $a^n$ 零化的元素组成。若核为零，则乘 $a$ 单射；若核为整个 $M$，则乘 $a$ 殆幂零。由第 12 题的判别法，$0$ 在 $M$ 中准素。

---
