## 题面

**第 1 题**

证明 $\exp (\mathrm{U}).\exp (\mathrm{V}).\exp (-\mathrm{U}) = \exp \left(\sum_{n = 0}^{\infty}\frac{1}{n!} (\operatorname {ad}\mathrm{U})^{n}(\mathrm{V})\right)$。推出

$$
\mathrm{H} (\mathrm{U}, \mathrm{H} (\mathrm{V}, - \mathrm{U})) = \sum_ {n = 0} ^ {\infty} \frac {1}{n !} (\operatorname{ad} \mathrm{U}) ^ {n} (\mathrm{V}) = (\exp (\operatorname{ad} \mathrm{U})) (\mathrm{V}).
$$

## 解答

在完成自由结合代数中，对形式标量 $t$ 求导：
$$
\frac{d}{dt}\bigl(e^{tU}Ve^{-tU}\bigr)
=[U,e^{tU}Ve^{-tU}],\qquad e^{0U}Ve^{0U}=V.
$$
逐次比较 $t$ 的系数，得到 $e^{tU}Ve^{-tU}=\sum_{n\ge0}t^n(\operatorname{ad}U)^n(V)/n!$。因这些系数的阶随 $n$ 增加，可令 $t=1$。共轭是代数自同构，因而 $e^U e^V e^{-U}=\exp(e^UV e^{-U})$，即所求首式。按 $H(A,B)=\log(e^Ae^B)$ 的定义及指数与对数互逆，对首式取对数即得第二式。

---
