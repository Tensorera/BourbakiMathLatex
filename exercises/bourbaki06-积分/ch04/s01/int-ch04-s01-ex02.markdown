## 题面

对每个 $x \in \mathbf{X}$，试证对每个数值函数 $f \geqslant 0$（定义在 $\mathbf{X}$ 上），有 $\varepsilon_x^*(f) = f(x)$。

## 解答

若 $h\ge0$ 下半连续，则
\[
\varepsilon_x^*(h)=\sup\{\phi(x):\phi\in C_c(X),\ 0\le\phi\le h\}=h(x).
\]
事实上对 $0<a<h(x)$，在开集 $\{h>a\}$ 内可取紧支集的连续函数 $0\le\phi\le a$ 且 $\phi(x)=a$，由局部紧性及完全正则性。故对任意 $f\ge0$，所有下半连续上界的上积分至少为 $f(x)$。另一方面，令 $h(x)=f(x)$ 而在 $X\setminus\{x\}$ 上令 $h=+\infty$。单点在 $X$ 中闭，故 $h$ 下半连续且控制 $f$，从而 $\varepsilon_x^*(f)\le\varepsilon_x^*(h)=f(x)$。

---
