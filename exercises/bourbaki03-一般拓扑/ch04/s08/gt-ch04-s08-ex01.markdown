## 题面

若 $x$ 与 $y$ 是实数，我们有

$$
[ x + y ] = [ x ] + [ y ] + \varepsilon \quad \text { where } \varepsilon = 0 \quad \text { or } \quad \varepsilon = 1,
$$

$$
[ x - y ] = [ x ] - [ y ] - \varepsilon \quad \text { where } \varepsilon = 0 \quad \text { or } \quad \varepsilon = 1,
$$

$$
[ x ] + [ x + y ] + [ y ] \leqslant [ 2 x ] + [ 2 y ],
$$

$$
[ x ] + \left[ x + \frac {1}{n} \right] + \left[ x + \frac {2}{n} \right] + \dots + \left[ x + \frac {n - 1}{n} \right] = [ n x ],
$$

$$
\left[ \frac {[ n x ]}{n} \right] = [ x ]
$$

对任何整数 $n > 0$ 成立。

## 解答

写 $x=m+a$、$y=l+b$，其中 $m,l$ 是整数，$0\le a,b<1$。和的进位是 $\lfloor a+b\rfloor\in\{0,1\}$，差的借位是 $-\lfloor a-b\rfloor\in\{0,1\}$。第三式化为 $\lfloor a+b\rfloor\le\lfloor2a\rfloor+\lfloor2b\rfloor$，因为 $a+b\ge1$ 时至少一个 $a,b$ 不小于 $1/2$。

令 $r=\lfloor na\rfloor$。在 $k=0,\ldots,n-1$ 中，恰有 $r$ 个使 $a+k/n\ge1$，因此 $\sum_{k=0}^{n-1}\lfloor x+k/n\rfloor=nm+r=\lfloor nx\rfloor$。最后 $0\le r<n$，故 $\lfloor\lfloor nx\rfloor/n\rfloor=\lfloor m+r/n\rfloor=m$。

---
