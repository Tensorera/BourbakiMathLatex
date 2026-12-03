## 题面

设 D 是一个以 K 为中心、在 K 上的次数为 $m^{2}$ 的体。设 x 是 D 的一个在 K 上次数为 n（> 1）的元素，$f(\mathrm{X})$ 是它在 K 上的最小多项式。

a) 证明 D[X]（VIII, 第 11 页）中一个次数 &lt; n 的首一多项式不可能被所有多项式 $X - txt^{-1}$（$t \in D^{*}$）右整除（注意理想 $\cap(\mathrm{D}[\mathrm{X}](\mathrm{X}-txt^{-1}))$ 的首一生成元的系数属于 K）。

b) 设 $u(\mathrm{X}), v(\mathrm{X}), w(\mathrm{X})$ 是 D[X] 中三个首一多项式，满足 $u(\mathrm{X}) = v(\mathrm{X})w(\mathrm{X})$，且 $\mathrm{X} - x$ 是 $u(\mathrm{X})$ 的右因子而不是 $w(\mathrm{X})$ 的右因子。写 $w(\mathrm{X}) = q(\mathrm{X})(\mathrm{X} - x) + t$，其中 $t \in \mathrm{D}^*$。证明 $\mathrm{X} - txt^{-1}$ 是 $v(\mathrm{X})$ 的右因子。

c) 由 a) 与 b) 推出，存在 D 的 n 个元素 $t_{1},\ldots,t_{n}$，使得我们有

$$
f (\mathrm{X}) = \left(\mathrm{X} - t _ {1} x t _ {1} ^ {- 1}\right) \dots \left(\mathrm{X} - t _ {n} x t _ {n} ^ {- 1}\right)
$$

（注意 $f(\mathrm{X})$ 被所有多项式 $\mathrm{X} - txt^{-1}$ 右整除）。

d) 由此推出，$\operatorname{Trd}_{\mathrm{D}/\mathrm{K}}(x)$（相应地，$\operatorname{Nrd}_{\mathrm{D}/\mathrm{K}}(x)$）是 m 个形如 $txt^{-1}$ 的元素之和（相应地，之积）（应用 VIII, 第 347 页，命题 8）。

## 解答

a) 交中有 $f$，取其首一生成元 $h$。用任一 $s\in D^\times$ 内共轭系数，所有参与相交的左理想被置换，所以由首一唯一性，$shs^{-1}=h$，故 $h$ 系数在 $K$ 中。右整除 $X-x$ 意味着代入 $x$ 为零，因此 $f\mid h$，且本已知 $h$ 右整除 $f$，故 $h=f$。

b) 模左理想 $D[X](X-x)$，$u$ 与 $vt$ 同余。由 $(X-txt^{-1})t=t(X-x)$，$vt$ 被 $X-x$ 右整除当且仅当 $v$ 被 $X-txt^{-1}$ 右整除。

c) 开始令 $w=1$，$v=f$。若已提取的右因子 $w$ 的次数小于 $n$，a) 给一个共轭根 $y$，使 $X-y$ 非 $w$ 的右因子，却是 $f$ 的右因子。应用 b)（将 $x$ 换为 $y$），就从 $v$ 的右端再提取一个共轭一次因子，并将它放入 $w$。迭代到 $n$ 个即得。

d) 约化特征多项式是 $f^{m/n}$，将 c) 的分解重复 $m/n$ 次。系数 $X^{m-1}$ 是各一次根之和的负数，常数项是其依序乘积乘 $(-1)^m$；此系数计算只用 $X$ 中心。按定义即分别得到约化迹和约化范数。

---
