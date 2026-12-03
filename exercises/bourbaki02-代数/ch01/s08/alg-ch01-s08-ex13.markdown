## 题面

¶ 设 A 是一个环，e 是 A 的一个幂等元。

(a) 证明 $\mathbf{A}$ 的加法群是左理想 $\mathfrak{a} = \mathbf{A}e$ 与左零化子 $\mathfrak{b}$ （对 $e$ 而言）的直和（注意，对所有 $x\in \mathbf{A}$ ，有 $x - xe\in \mathfrak{b}$）。

(b) 每个右理想 $\mathfrak{d}$ （属于 $\mathbf{A}$）是 $\mathfrak{d} \cap \mathfrak{a}$ 与 $\mathfrak{d} \cap \mathfrak{b}$ 的直和。

(c) 若 $\mathbf{Ae} = e\mathbf{A}$ ，则 $\mathfrak{a}$ 与 $\mathfrak{b}$ 是 $\mathbf{A}$ 的双边理想，并且定义 $\mathbf{A}$ 的一个直分解。

## 解答

**(a)** $\mathfrak b=\{x:xe=0\}$ 是左理想，它恰为 $A(1-e)$，因为 $x-xe=x(1-e)$，而 $xe=0$ 时 $x=x(1-e)$。每个 $x$ 分解为 $xe+(x-xe)$，两项依次在 $\mathfrak a$ 和 $\mathfrak b$ 中。若 $x\in\mathfrak a$，则 $xe=x$，故交于零，得到加法直和。

**(b)** 若 $x\in\mathfrak d$，因 $\mathfrak d$ 是右理想，$xe$ 也属于它，故 $x-xe\in\mathfrak d$。把 (a) 的唯一分解限制到 $\mathfrak d$ 即得结论。

**(c)** 由 $Ae=eA$，$xe\in eA$，故 $exe=xe$；同理 $ex\in Ae$，故 $exe=ex$。所以 $e$ 在中心，$1-e$ 也在中心，两个对应左理想都是双边的。它们互相相乘为零，因为 $e(1-e)=(1-e)e=0$。因而 (a) 的映射 $x\mapsto(xe,x(1-e))$ 还保持乘法，给出 $A$ 到这两个环的直积的同构，各因子的单位元分别是 $e,1-e$。

---
