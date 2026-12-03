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

---
