## 题面

设 $\mathbf{f}$ 是 $\mathbf{R}$ 到 $\mathbf{R}$ 上的一个具有单位元 $\mathbf{e}$ 的完备赋范代数 E 中的连续且可导的映射；假设 $\mathbf{f}(0) = \mathbf{e}$ ，并且恒有 $\mathbf{f}'(x) = \mathbf{f}(x)\mathbf{c}$ ，其中 $\mathbf{c}$ 是 E 的可逆元。试证：$\mathbf{f}$ 是加法群 $\mathbf{R}$ 到 E 的可逆元所成的乘法群中的同态。（考虑包含 0 的最大开区间 I ，使得 $\mathbf{f}(z)$ 对一切 $z \in I$ 都可逆，并证明当 $x, y$ 与 $x + y$ 属于 I 时，有 $\mathbf{f}(x + y)(\mathbf{f}(x)\mathbf{f}(y))^{-1} = \mathbf{e}$ ，其中保持 $x$ 固定而让 $y$ 变动；然后推出 $I = R$ 。）

## 解答

完备性保证指数级数 $e^{xc}=\sum_{j\ge0}x^jc^j/j!$ 及其逐项导数在有界区间上一致收敛。它满足 $(e^{-xc})'=-ce^{-xc}$，且由级数乘法得到 $e^{xc}e^{yc}=e^{(x+y)c}$。于是
$$
\frac{d}{dx}\bigl(f(x)e^{-xc}\bigr)=f(x)ce^{-xc}-f(x)ce^{-xc}=0.
$$
赋范空间值函数的导数恒为零即为常值，例如对它施加分离点的连续线性泛函，再用标量中值定理。代入 $x=0$ 得 $f(x)e^{-xc}=e$。所以 $f(x)=e^{xc}$，其逆元为 $f(-x)$，且 $f(x+y)=f(x)f(y)$。这也表明证明不需要 $c$ 可逆。

---
