## 题面

证明：若 $f^{(2p + 1)}(t)$ 在区间 $[x, x + n + 1]$ 上单调，则欧拉–麦克劳林公式 VI, p.~288 （公式 (2)）的余项 $\mathrm{T}_p(x, n)$ 与项

$$
\frac {1}{(2 p + 2) !} b _ {2 p + 2} \left(f ^ {(2 p + 1)} (x + n + 1) - f ^ {(2 p + 1)} (x)\right)
$$

有相同的符号，且其绝对值至多等于该项的绝对值。

若假设 $f^{(2p+2)}$ 连续（但符号任意），证明有

$$
\begin{array}{c} \left| T _ {p} (x, n) \right| \leqslant \frac {1}{(2 p + 2) !} \left| b _ {2 p + 2} \right| \Bigg (\left| f ^ {(2 p + 1)} (x + n + 1) - f ^ {(2 p + 1)} (x) \right| \\ \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad + \int_ {x} ^ {x + n + 1} \left| f ^ {(2 p + 2)} (t) \right| d t \Bigg). \end{array}
$$

## 解答

记 $L=n+1$、$F(s)=f^{(2p+1)}(x+s)$、$m=2p+2$，并用 $\widetilde B_j$ 表示伯努利多项式的周期延拓。由 $B_{m-1}(1-t)=-B_{m-1}(t)$，题引的余项公式可写为
$$
T_p(x,n)=\frac1{(m-1)!}\int_0^L\widetilde B_{m-1}(s)F(s)\,ds.
$$
函数 $K(s)=(\widetilde B_m(s)-b_m)/m!$ 在各整数点为零，其他点处 $K'(s)=\widetilde B_{m-1}(s)/(m-1)!$。因此分部积分给出
$$
T_p(x,n)=\frac1{m!}\int_0^L(b_m-\widetilde B_m(s))\,dF(s).
$$
若 $F$ 连续单调，这里可用黎曼–斯蒂尔切斯积分，或在每个单位区间作分部积分后求和。由于 $|\widetilde B_m|\le|b_m|$（§2 第 4 题），核 $b_m-\widetilde B_m$ 的符号由 $b_m$ 决定。于是余项的符号与 $b_m(F(L)-F(0))$ 一致（常值时余项为零）。

题面所声称的第一条大小界不成立。因为 $B_m(1/2)=(2^{1-m}-1)b_m$，核在半整数处的绝对值为 $(2-2^{1-m})|b_m|>|b_m|$。取非零连续函数 $F'\ge0$，其支集包含在 $1/2$ 附近一个足够小的区间内，使得该核的绝对值处处大于 $|b_m|$。将 $F'$ 积分 $2p+2$ 次即可得到这样的 $f$。积分表达式立刻给出 $|T_p|>|b_m|\,|F(L)-F(0)|/m!$，反驳原界。从 §2 第 4 题的单调性与端点值，正确的统一系数是 $(2-2^{1-m})|b_m|/m!$；将支集不断缩小至半整数可使该界任意逼近。

若 $F'$ 连续但可以变号，上面的恒等式化为
$$
T_p(x,n)=\frac{b_m}{m!}(F(L)-F(0))-\frac1{m!}\int_0^L\widetilde B_m(s)F'(s)\,ds.
$$
取绝对值并用 $|\widetilde B_m|\le|b_m|$，即得题面最后的不等式。

---
