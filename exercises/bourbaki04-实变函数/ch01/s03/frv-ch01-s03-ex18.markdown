## 题面

设 $(a_{n})_{n\geqslant 0}$ 是任意一个复数序列。对每个 $n\geqslant 0$，令 $s_n^{(0)} = a_n$，并且对 $k\geqslant 0$ 归纳地定义

$$
s _ {n} ^ {(k + 1)} = s _ {0} ^ {(k)} + s _ {1} ^ {(k)} + \dots + s _ {n - 1} ^ {(k)}.
$$

a) 证明“序列的泰勒公式”：对每个整数

$$
\left| s _ {n + h} ^ {(k)} - s _ {n} ^ {(k)} - h s _ {n} ^ {(k - 1)} - \binom {h} {2} s _ {n} ^ {(k - 2)} - \dots - \binom {h} {k - 1} s _ {n} ^ {(1)} \right| \leqslant \binom {h} {k} \sup _ {0 \leqslant j \leqslant h - 1} | a _ {n + j} |
$$

（对 k 施行归纳）。

b) 假设存在数 C，使得对一切 n 有 $|na_{n}| \leqslant C$，并且序列 $(s^{(2)}/n)$（由算术平均 $(s_{0} + \cdots + s_{n-1})/n$、即部分和 $s_{n} = a_{0} + \cdots + a_{n-1}$ 的算术平均组成）趋于极限 $\sigma$。证明通项为 $a_{n}$ 的级数收敛且其和为 $\sigma$（“哈代–李特尔伍德陶伯定理”）。（写

$$
s _ {n} = \frac {1}{h} \left(s _ {n + h} ^ {(2)} - s ^ {(2)}\right) + \frac {h - 1}{2} r _ {n}
$$

其中 $|r_n|$ 借助不等式 $|na_n| \leqslant C$ 有上界，而 $h$ 作为 $n$ 的函数适当选取。）

## 解答

**a)** 对 $k\ge1,h\ge1$，反复使用 $s_{n+1}^{(k)}-s_n^{(k)}=s_n^{(k-1)}$ 得精确式
$$
s_{n+h}^{(k)}=\sum_{i=0}^{k-1}\binom hi s_n^{(k-i)}
+\sum_{j=0}^{h-1}\binom{h-1-j}{k-1}a_{n+j}.
$$
$k=1$ 是普通望远镜和。对 $k+1$，把 $s_{n+l}^{(k)}$ 的公式从 $l=0$ 到 $h-1$ 求和，再加 $s_n^{(k+1)}$；二项系数的逐列求和恒等式给出上式的下一阶。余项各权重非负、总和 $\binom hk$，故取模得到题式（超出上指标的二项系数取零）。

**b)** $k=2$ 给
$$
\left|s_n-\frac{s_{n+h}^{(2)}-s_n^{(2)}}h\right|
\le\frac{h-1}{2}\frac{C}{n}\qquad(n\ge1).
$$
固定 $\delta>0$，令 $h=\lfloor\delta n\rfloor$（对充分大的 $n$ 为正）。由 $s_j^{(2)}=j\sigma+o(j)$，而 $h/n\to\delta$，中间差商趋于 $\sigma$。故 $\limsup_n|s_n-\sigma|\le C\delta/2$。令 $\delta\downarrow0$，得到普通部分和趋于 $\sigma$。

---
