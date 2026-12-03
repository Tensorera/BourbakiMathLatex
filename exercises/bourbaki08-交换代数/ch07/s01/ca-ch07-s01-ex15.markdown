## 题面

**第 15 题** ¶

(a) 设 A 为整环，a、b 为 A 中两个不等于 0 的元素，且 $Aa \cap Ab = Aab$ 。证明在多项式环 A[X] 中，由 $aX + b$ 生成的主理想是素理想（证明每个多项式 $f(X) \in A[X]$ 在满足 $f(-b/a) = 0$ 时都是 $aX + b$ 的倍式，并对 f 的次数作归纳）。

**(b)** 设 A 为 Krull 整环，$a, b$ 是 A 中的两个元素，且 $Aa$ 与 $Aa + Ab$ 是不同的素理想。证明 $\mathrm{A}[\mathrm{X}] / (a\mathrm{X} + b)$ 是 Krull 整环，且 $\mathrm{C}(\mathrm{A}[\mathrm{X}] / (a\mathrm{X} + b))$ 同构于 $\mathrm{C}(\mathrm{A})$。（借助 (a) 注意到，$\mathrm{A}[\mathrm{X}] / (a\mathrm{X} + b)$ 同构于 $\mathrm{A}[b / a] = \mathrm{B}$ ；证明 $Ba$ 是 B 中的素理想。观察到 $\mathrm{A}[a^{-1}] = \mathrm{B}[a^{-1}]$ 是 Krull 整环，并使用习题 12。）

**(c)** 设 A 为整闭 Noether 整环，a、b 为 A 的 Jacobson 根 r 中的两个元素。假设理想 $Aa + Ab$ 是非除性的素理想；证明 Aa 和 Ab 是素理想。（首先证明 $Aa \cap Ab = Aab$，考虑 $\operatorname{Ass}(A/Aa)$ 中的理想。其次证明关系 $xy \in Ab$ 和 $y \notin Aa + Ab$ 对所有 h 都蕴含 $x \in Ab + Aa^{h}$，对 h 作归纳；从而得到 $x \in Ab$。最后证明，若 $xy \in Ab$、$x \notin Ab$、$y \notin Ab$，则必有 $x \in Ab + Aa^{h}$ 且 $y \in Ab + Aa^{h}$ 对所有 h 成立，同样对 h 作归纳；导出矛盾。）

## 解答

---
