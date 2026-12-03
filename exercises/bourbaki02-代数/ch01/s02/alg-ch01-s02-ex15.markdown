## 题面

设 $(x_{i})_{1\leqslant i\leqslant n}$ 是左可消去元素的有限序列。

(a) 证明关系 $x_{1}x_{2}\ldots x_{n} = e$ 蕴含所有关系 $x_{i + 1}\ldots x_nx_1x_2\ldots x_i = e$ （它们彼此由“循环置换”得到），对 $1\leqslant i\leqslant n$ 。

(b) 由此推出，若序列 $(x_{i})$ 的复合是可逆的，则每个 $x_{i}$ 都是可逆的。

## 解答

**(a)** 对任意 $i$，令 $a=x_1\cdots x_i$、$b=x_{i+1}\cdots x_n$，允许空乘积为 $e$。各左平移的复合仍单射，故 $a$ 左可消去。由 $ab=e$ 得 $a(ba)=(ab)a=a=ae$，所以 $ba=e$，这就是所需的循环等式。

**(b)** 若 $p=x_1\cdots x_n$ 可逆，令 $z=p^{-1}$。$z$ 也左可消去，对 $x_1,\ldots,x_n,z$ 使用 (a)，可把 $x_i$ 循环到首位。记这一循环乘积为 $x_i y=e$。由左消去得 $yx_i=e$，故每个 $x_i$ 均可逆。

---
