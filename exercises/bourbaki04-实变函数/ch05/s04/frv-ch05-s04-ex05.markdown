## 题面

设 $(u_{n})$ 是一个从某项起项 $>0$ 的级数。证明：若

$$
\operatorname * {l i m s u p} _ {n \to \infty} \left(\frac {u _ {n + 1}}{u _ {n}}\right) ^ {n} <   \frac {1}{e}
$$

则级数收敛；若 $\liminf_{n\to\infty}\left(\frac{u_{n+1}}{u_n}\right)^n\geqslant\frac{1}{e}$ ，则级数有无穷和。

## 解答

若上极限严格小于 $e^{-1}$，可取 $a>1$ 使最终 $u_{n+1}/u_n\le e^{-a/n}$。将从固定项起的比值相乘，得到 $u_n\le Cn^{-a}$，故级数收敛。

若下极限严格大于 $e^{-1}$，可同样取 $a<1$ 使最终 $u_{n+1}/u_n\ge e^{-a/n}$，得 $u_n\ge cn^{-a}$，故发散。原题的等号情形仍可能收敛：取 $u_n=1/[n(\log n)^2]$（$n\ge2$），有
$$
n\log(u_{n+1}/u_n)
=-n\log(1+1/n)-2n\log\!\left(\frac{\log(n+1)}{\log n}\right)\longrightarrow-1.
$$
其级数由积分判别收敛。取 $1/n$ 则同一极限而发散，因此临界值不能判定。

---
