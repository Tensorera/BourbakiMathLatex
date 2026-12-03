## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为复巴拿赫空间。设 s 为 E 上的一个连续压缩半群，u 为其无穷小生成元。我们有

$$
\lim _ {n \to + \infty} \left(1 + \frac {t}{n} u\right) ^ {- n} x = s (t) x
$$

对所有 $x \in E$ 成立。

## 解答

设 $t>0$，令 $\lambda_n=n/t$。第 5 题给出
$$
(I+(t/n)u)^{-1}x=\int_0^\infty \lambda_ne^{-\lambda_n r}s(r)x\,dr.
$$
结合半群律与 Fubini，$n$ 次幂是对 $s(r)x$ 以如下概率密度作平均：
$$
p_n(r)=\frac{\lambda_n^n}{(n-1)!}r^{n-1}e^{-\lambda_n r}\qquad(r\ge0).
$$
按积分计算，其均值为 $t$、方差为 $t^2/n$。任给 $\eta>0$，由 $s(r)x$ 在 $r=t$ 连续，取 $\delta>0$ 使 $|r-t|<\delta$ 时 $\|s(r)x-s(t)x\|<\eta$。其余区域上，由压缩性，差的范数至多 $2\|x\|$，而概率至多 $t^2/(n\delta^2)$。因此平均与 $s(t)x$ 的差至多 $\eta+2\|x\|t^2/(n\delta^2)$，从而趋零。$t=0$ 取这些有界近似在零时间的连续延拓 $I$，等式成立。

---
