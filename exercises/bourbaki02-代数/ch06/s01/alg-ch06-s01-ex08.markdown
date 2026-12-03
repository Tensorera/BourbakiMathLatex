## 题面

设 $x$ 是序群中的一个元素，使得 $y = \inf(x, 0)$ 有定义；如果 $n > 0$ 是整数，则 $nx \geqslant 0$ 蕴含 $x \geqslant 0$ （我们有

$$
n y = \inf (n x, (n - 1) x, \dots , 0) \geqslant \inf ((n - 1) x, \dots , 0) = (n - 1) y);
$$

因此 $nx = 0$ 蕴含 $x = 0$ 。

## 解答

平移保持存在的下确界。反复展开 $ny=n(x\wedge0)$，得到
$$
ny=\bigwedge_{0\le k\le n}kx.
$$
若 $nx\ge0$，由于该有限集合含 $0$，删去 $nx$ 不改变下界集合，故 $ny=(n-1)y$，于是 $y=0$，即 $x\ge0$。若 $nx=0$，还可对 $-x$ 应用同一论证，因为 $(-x)\wedge0=y-x$，因此 $-x\ge0$，从而 $x=0$。

---
