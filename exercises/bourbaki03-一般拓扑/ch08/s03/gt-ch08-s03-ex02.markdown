## 题面

设 $(z_{n})$ 是复数的无穷序列 $z_{n} = x_{n} + iy_{n}$ ，使得 $x_{n} \geqslant 0$ 对一切 $n$ 成立。证明：若以 $z_{n}$ 与 $z_{n}^{2}$ 为通项的级数都收敛，则以 $z_{n}^{2}$ 为通项的级数绝对收敛。给出一个例子，说明当把条件 $x_{n} \geqslant 0$ （它也可写成 $-\pi / 2 \leqslant \operatorname{Am}(z_{n}) \leqslant \pi / 2$ ）换成

$$
- (\mathrm{I} - \varepsilon) \frac {\pi}{2} \leqslant \operatorname{Am} (z _ {n}) \leqslant (\mathrm{I} + \varepsilon) \frac {\pi}{2}
$$

时，无论实数 $\varepsilon > 0$ 多么小，该结果都可能不成立。（这里 Am $(z)$ 表示 $z_{n}$ 的辐角的属于区间 $[- \pi, +\pi]$ 的那个弧度测度。）

## 解答

若 $x_n\ge0$，则从 $\sum z_n$ 收敛得 $\sum x_n<\infty$，于是 $\sum x_n^2<\infty$，因为 $x_n$ 有界。又 $\operatorname{Re}z_n^2=x_n^2-y_n^2$ 的级数收敛，故 $\sum y_n^2<\infty$。所以 $\sum|z_n^2|=\sum(x_n^2+y_n^2)<\infty$。

印本给出的新扇形的开角仍为 $\pi$，只是绕原点转了 $\varepsilon\pi/2$。将 $z_n$ 乘 $e^{-i\varepsilon\pi/2}$ 后就回到右半平面（即使再限制主辐角范围，仍有非负实部）。两级数的收敛以及平方项的绝对值不变。因此按字面不可能有反例。

若把条件改为真正扩大的扇形 $|\operatorname{Am}z_n|\le\pi/2+\delta$，则任意 $\delta>0$ 均可构造反例。取 $c>0$ 足够大，使 $w_\pm=(-1\pm ic)/(2M)$ 的辐角在此扇形。令 $M$ 为足够大的正整数，使 $B=1+(1-c^2)/(2M)>0$。由一个 $1$ 和各 $M$ 个 $w_+,w_-$ 组成的有限块总和为零、平方和为 $B$。乘此块的每项以 $\sqrt{2/B}$ 后，其平方和变为 $2$。再与块 $(i,-i)$ 拼接，得总和与平方和都为零的非零有限块，且各项仍在扇形内。

对 $n=1,2,\ldots$，将这个固定块的每一项乘 $n^{-1/2}$ 后串接。块末两种部分和都为零，块内偏差分别为 $O(n^{-1/2})$ 与 $O(n^{-1})$，故 $\sum z_n,\sum z_n^2$ 都收敛。但每块的平方模总和是某个正常数除以 $n$，总和发散。旋转该反例也能处理任何开角略大于 $\pi$ 的相应扇形。

---
