## 题面

**第 7 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

\*令 $d_1, \ldots, d_l$ 为代数 I(g) 的特征次数，参见~第V章§5第1节。对任意整数 $n \geq 0$，以 $r_n$ 表示 I(g) 上的 S(g) 的齐次基中次数为 $n$ 的元素个数，并置 $r(\mathrm{T}) = \sum_{n=0}^{\infty} r_n \mathrm{T}^n$。证明

$$
r (\mathrm{T}) = (1 - \mathrm{T}) ^ {- \mathrm{N}} \prod_ {i = 1} ^ {l} (1 - \mathrm{T} ^ {d _ {i}}), \quad \text { where } \mathrm{N} = \dim (\mathfrak {g}).
$$

## 解答

齐次自由基使 Hilbert 级数相乘：$H_{S(\mathfrak g)}(T)=r(T)H_{I(\mathfrak g)}(T)$。两边已知的级数分别是 $(1-T)^{-N}$ 和 $\prod_i(1-T^{d_i})^{-1}$，移项即得。

---
