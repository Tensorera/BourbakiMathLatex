## 题面

证明：对每个整数 p > 1 ，

$$
\mathrm{B} _ {n} \left(\frac {x}{p}\right) + \mathrm{B} _ {n} \left(\frac {x + 1}{p}\right) + \dots + \mathrm{B} _ {n} \left(\frac {x + p - 1}{p}\right) = \frac {1}{p ^ {n - 1}} \mathrm{B} _ {n} (\mathrm{X}).
$$

## 解答

把各个 $B_n((x+j)/p)$ 的指数生成级数相加，利用有限几何和，
$$
\sum_{j=0}^{p-1}\frac{S e^{S(x+j)/p}}{e^S-1}
=\frac{S e^{Sx/p}}{e^{S/p}-1}
=p\,\frac{(S/p)e^{(S/p)x}}{e^{S/p}-1}.
$$
比较 $S^n/n!$ 的系数得 $\sum_{j=0}^{p-1}B_n((x+j)/p)=p^{1-n} B_n(x)$。

---
