## 题面

设 $\varphi$ 是一个严格正的函数，对 $x > 0$ 有定义且递增，并满足 $\varphi \gg 1$ 。

a) 证明：若函数 $\log \varphi(x) / \log x$ 递增，则函数之间的关系 $f \ll g$ （这些函数 $>0$ ）蕴含 $\varphi \circ f \ll \varphi \circ g$ （当 $g \gg 1$ 时）。

b) 给出一个例子，其中 $\log \varphi(x)/\log x$ 递减，f 与 g 是两个 >0 的函数，满足 $g \gg 1$ 且 $f \sim g$ ，但 $\varphi \circ f$ 不等价于 $\varphi \circ g$ 。

## 解答

**a)** 记 $a(t)=\log\varphi(t)/\log t$。因 $\varphi(t)\to\infty$，可取 $T>1$ 使 $a(T)>0$。当 $g\ge f\ge T$ 时，
$$
\frac{\varphi(f)}{\varphi(g)}\le(f/g)^{a(f)}\le(f/g)^{a(T)}.
$$
当 $f<T$ 时，分子至多为 $\varphi(T)$，而 $\varphi(g)\to\infty$。两部分的上界均趋零。

**b)** 原题所要求的反例不存在。若 $a$ 递减，取 $C=a(T)>0$，对 $T\le u\le v$ 有
$$
1\le\frac{\varphi(v)}{\varphi(u)}
=\frac{v^{a(v)}}{u^{a(u)}}\le(v/u)^{a(v)}\le(v/u)^C.
$$
令 $u=\min(f,g)$、$v=\max(f,g)$，由 $f\sim g\to\infty$ 可得 $v/u\to1$，故 $\varphi(f)\sim\varphi(g)$。若把题面第二问的“递减”改为“递增”，则可取 $f=x+1,\ g=x$，以及 $t\le e$ 时 $\varphi(t)=t$、$t>e$ 时 $\varphi(t)=e^{t/e}$。此时 $a$ 递增（在 $t=1$ 处连续补值），而 $\varphi(f)/\varphi(g)\to e^{1/e}$。

---
