## 题面

设 A 是一个环，a 是含于 $\Re(\mathrm{A})$ 中的一个双边理想，e 与 $e'$ 是 A 中的幂等元，$\overline{e}$ 与 $\overline{e}'$ 是它们在环 $\overline{A} = A/a$ 中的类。证明若幂等元 $\overline{e}$ 与 $\overline{e}'$ 等价（VIII, 第 39 页，习题 5），则 e 与 $e'$ 亦然（注意 Ae 是 A-模 $\overline{A}\overline{e}$ 的一个投射覆盖）。

## 解答

等价的幂等元恰给出同构的主左模。$Ae$ 和 $Ae'$ 都是正则模的投射有限生成直因子，且
$$
(Ae)/\mathfrak a(Ae)\simeq\bar A\bar e,\qquad
(Ae')/\mathfrak a(Ae')\simeq\bar A\bar e'.
$$
给定商模同构，由 $Ae$ 投射可以沿 $Ae'\twoheadrightarrow\bar A\bar e'$ 提升为 $u:Ae\to Ae'$。它模 $\mathfrak a$ 是同构，由习题 16 a) 得 $u$ 是同构。因此 $e,e'$ 等价。也可注意两商映射都是投射覆盖，因为它们的核分别在有限生成模的根中，故由投射覆盖的唯一性给出同一结论。

---
