## 题面

设 $f$ 是定义在拓扑空间 $X$ 上的一个实值函数。数（有限或无穷）

$$
\omega (a; f) = \lim _ {x \to a} \sup f (x) - \lim _ {x \to a} \inf f (x)
$$

称为 $f$ 在点 $a \in \mathbf{X}$ 处的振荡，只要右边有定义。

a) 试证：$x \to \omega(x; f)$ 在子空间 $A$ （ $X$ 的）上是上半连续的，该映射正是在其上有定义。

b) 若 $f$ 在 $\mathbf{X}$ 上有限，则 $\mathbf{A} = \mathbf{X}$ ，且对每个 $a \in \mathbf{X}$ 有

$$
\omega (a; f) = \lim _ {(x, y) \rightarrow (a, a)} \sup (f (x) - f (y)).
$$

c) 设 $f$ 是 $\mathbf{X}$ 上的一个下半连续有限实值函数。试证：若在一处 $a \in \mathbf{X}, \omega(a; f)$ 取有限值，则

$$
\liminf _ {x \to a} \omega (x; f) = 0.
$$

[设结论不真，试证将存在任意接近 a 的点 x，使 $f(x)$ 可以任意大]。

d) 对每个既约形式的有理数 $r = p / q$ （其中 $q > 0$ ），令 $f(r) = q$ 。试证：$f$ 在 $\mathbf{Q}$ 上是下半连续的，但在每个点 $r \in \mathbf{Q}$ 处有 $\omega(r; f) = +\infty$ 。

## 解答

**(a)** 当 $\omega(a;f)<c<+\infty$ 时，两端局部极限必有限，因为差在 $a$ 处有定义。取包含 $a$ 的开邻域 $U$，使 $\sup_U f-\inf_U f<c$，可以先选两邻域分别控制上、下确界再相交。每个 $x\in U\cap A$ 的振幅均不超过 $\sup_U f-\inf_U f$。所以严格下水平集在 $A$ 中开。

**(b)** 若 $f$ 处处有限，则局部上下极限分别在 $f(a)$ 的上、下方，其差总有定义。乘积邻域中可取同一邻域的平方 $U\times U$ 为基，且 $\sup_{x,y\in U}(f(x)-f(y))=\sup_U f-\inf_U f$。对邻域取下确界，利用它们可同时逼近各局部极限，便得所给公式；若某一端局部极限无穷，则每个邻域相应的差也无穷。

**(c)** 由有限振幅可取 $a$ 的开邻域 $U$ 使 $M=\sup_U f$ 有限。任给 $\varepsilon>0$ 与 $a$ 的开邻域 $W\subset U$，取 $b\in W$ 使 $f(b)>\sup_W f-\varepsilon$。下半连续性给出 $b$ 在 $W$ 内的开邻域，其上 $f>\sup_W f-\varepsilon$，故 $\omega(b;f)\le\varepsilon$。每个这样的 $W$ 都含任意小振幅的点，所得下极限为零。

**(d)** 分母 $\le n$ 的既约分数在每个有界区间中只有有限个，所以它们在 $\mathbf Q$ 中构成闭集，给出 $f$ 的下半连续性。每个非空开区间含无穷多个有理数，因此分母在其中无界，任一点的上极限均为 $+\infty$。由于函数在该点值有限，振幅为 $+\infty$。

---
