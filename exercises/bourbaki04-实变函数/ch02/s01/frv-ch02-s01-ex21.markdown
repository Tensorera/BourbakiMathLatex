## 题面

设 f 是区间 $[0, a]$ 上的实递增凸连续函数，且满足 $f(0) = 0$。若 $a_{1} \geqslant a_{2} \geqslant \cdots \geqslant a_{n} \geqslant 0$ 是 $[0, a]$ 中点的一个有限递减序列，证明有

$$
f \left(a _ {1}\right) - f \left(a _ {2}\right) + \dots + (- 1) ^ {n - 1} f \left(a _ {n}\right) \geqslant f \left(a _ {1} - a _ {2} + \dots + (- 1) ^ {n - 1} a _ {n}\right).
$$

（可以只限于 $n = 2m$ 为偶数的情形；注意对 $1 \leqslant j \leqslant m$ 有

$$
\int_ {\alpha} ^ {\beta} f ^ {\prime} (t) d t \leqslant \int_ {a _ {2 j}} ^ {a _ {2 j - 1}} f ^ {\prime} (t) d t
$$

其中 $\alpha = a_{2j+1} - a_{2j+2} + \cdots + a_{2m-1} - a_{2m}$，$\beta = \alpha + (a_{2j-1} - a_{2j})$。

## 解答

若 \(n\) 为奇数，在末尾加 \(a_{n+1}=0\) 即化为 \(n=2m\)。令 \(d_j=a_{2j-1}-a_{2j}\)、\(s_j=\sum_{k=j}^m d_k\)，另令 \(s_{m+1}=0\)。因为诸后续区间 \([a_{2k},a_{2k-1}]\) 内部两两不交，且包含于 \([0,a_{2j}]\)，有 \(s_{j+1}\le a_{2j}\)。凸性保证对固定 \(d\ge0\)，增量 \(f(x+d)-f(x)\) 随 \(x\) 递增（由凸函数割线斜率的比较）。故
\[
f(a_{2j-1})-f(a_{2j})\ge f(s_{j+1}+d_j)-f(s_{j+1})=f(s_j)-f(s_{j+1}).
\]
对 \(j\) 求和，并用 \(f(0)=0\)。

---
