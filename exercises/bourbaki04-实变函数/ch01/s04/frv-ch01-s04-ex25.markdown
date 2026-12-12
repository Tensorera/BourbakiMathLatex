## 题面

我们称实函数 $f$（定义在 $[0, +\infty[$ 上）是超加性的，如果 $f(x + y) \geqslant f(x) + f(y)$ 对 $x \geqslant 0, y \geqslant 0$ 成立，并且 $f(0) = 0$。

a) 给出不连续的超加性函数的例子。

b) 证明每个凸函数 $f$（在 $[0, +\infty[$ 上且满足 $f(0) = 0$）都是超加性的。

c) 若 $f_{1}$ 与 $f_{2}$ 都是超加性的，则 $\inf (f_1, f_2)$ 亦然；利用这一点，给出非凸的连续超加性函数的例子。

d) 若 f 连续且 $\geqslant0$ 于区间 $[0,a]$（a>0）上，使得 $f(0)=0$ 与 $f(x/n)\leqslant f(x)/n$ 对每个整数 $n\geqslant1$ 成立，证明 f 在点 0 处有右导数（用反证法论证）。特别地，每个满足 $\geqslant0$ 的连续超加性函数都在点 0 处具有右导数。

## 解答

**a)** $f(x)=\lfloor x\rfloor$ 超加，因为拆成整数部分和非负小数部分可见 $\lfloor x+y\rfloor\ge\lfloor x\rfloor+\lfloor y\rfloor$，且它在正整数处不连续。

**b)** 若 $x+y>0$，用 $x$ 和 $y$ 分别作为 $0,x+y$ 的凸组合，由 $f(0)=0$ 得 $f(x)\le x f(x+y)/(x+y)$、$f(y)\le y f(x+y)/(x+y)$。相加即得；$x=y=0$ 直接。

**c)** 令 $f=\min(f_1,f_2)$。每个 $f_i(x+y)\ge f_i(x)+f_i(y)\ge f(x)+f(y)$，取最小值得超加性。取 $f_1(x)=x^2,f_2(x)=2x$，由 b) 都超加，故其最小值连续且超加。在 $x=2$ 处它的左导数为 $4$、右导数为 $2$，不能凸。

**d)** 记 $q(t)=f(t)/t$（$0<t\le a$），则 $q(x/n)\le q(x)$。固定 $x>0$ 于该区间，对 $t\downarrow0$ 取 $n=\lfloor x/t\rfloor$，有 $0<nt\le x$ 且 $nt\to x$，因而 $q(t)\le q(nt)\to q(x)$ 的上界。故 $\limsup_{t\downarrow0}q(t)\le \inf_{0<x\le a}q(x)\le \liminf_{t\downarrow0}q(t)$。因 $q\ge0$ 且每个正点有限，该共同极限有限，正是 $f'_d(0)$。连续非负超加函数由 $n f(x/n)\le f(x)$ 满足这一假设，故末句成立。

---
