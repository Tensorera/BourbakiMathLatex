## 题面

**第 5 题**

若 A 是 Noether 环，并且对 A 的每个素理想 p，局部环 $\Lambda_{p}$ 的完备化都是绝对正则的 $A_{p}$-代数（习题 3），则称 A 为 Grothendieck 环。

**a)** 证明 Grothendieck 环的每个分式环与每个商环都是 Grothendieck 环。

**b)** 设 A 为 Noether 环，B 为一个忠实平坦的绝对正则 A-代数。若 B 是 Grothendieck 环，证明 A 亦然（设 p 为 A 的素理想，q 为 B 的位于 p 之上的素理想，将利用 III, § 5, 第 4 节, 命题 4 证明 $\widehat{B}_{q}$ 是 $\widehat{\Lambda_{p}}$-模且忠实平坦；然后应用习题 3）。

## 解答

**a)** 局部化不改变所涉及的原局部环，所以 $G$ 环性质保留。商环的局部化完备化为原相应局部环的完备化再模掉扩张理想（Noether 完备化对有限模正合）。这条新完备化映射是原绝对正则映射沿商环的换基，商是有限型代数，故由习题 3(e) 保持绝对正则。

**b)** 取 $\mathfrak q$ 位于 $\mathfrak p$ 上方，记 $R=A_\mathfrak p,\ S=B_\mathfrak q$。$R\to S$ 是平坦局部同态，故完备化映射 $\widehat R\to\widehat S$ 平坦（第 III 章的完备换基平坦判据），并因局部且剩余域非零而忠实。另一方面 $R\to S$ 绝对正则（习题 3(a)），而 $S\to\widehat S$ 绝对正则（$B$ 为 $G$ 环）。由习题 3(c)，$R\to\widehat S$ 绝对正则，经忠实平坦 $\widehat R\to\widehat S$，用习题 3(d) 下降到 $R\to\widehat R$。对各 $\mathfrak p$ 得结论。

---
