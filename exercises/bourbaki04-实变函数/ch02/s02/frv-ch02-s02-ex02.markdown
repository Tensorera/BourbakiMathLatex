## 题面

a) 设 $\mathbf{f}$ 是区间 $[0, a]$ 上的规则函数，使得积分 $\int_0^a \frac{\mathbf{f}(t)}{t} dt$ 收敛。证明积分 $\mathbf{g}(x) = \int_0^x \mathbf{f}(t) dt$ 收敛，且 $\mathbf{g}$ 在点 $x = 0$ 处有右导数（适当地分部积分）。

b) 给出一个实函数 $f$ 的例子，使得积分 $g(x) = \int_0^x f(t)dt$ 收敛并且在点 0 处有右导数，然而 $f(t) / t$ 在 $[0, a]$ 上没有积分（取 $f(x)/x$ 为形如 $\cos\varphi(x)$ 的函数的导数，其中 $\varphi$ 趋于 $+\infty$（当 x 趋于 0 时））。

## 解答

a) 设 \(H(x)=\int_0^x f(t)\,dt/t\)。由假设，\(H(x)\to0\) 于 \(0\)，且在每个紧的正区间上 \(H\) 是规则函数 \(f(t)/t\) 的原函数。分部积分后让下端点趋于 \(0\)，得
\[
\int_0^x f(t)\,dt=xH(x)-\int_0^x H(t)\,dt .
\]
因此积分存在，而 \(\|g(x)/x\|\le2\sup_{0<t\le x}\|H(t)\|\to0\)，右导数为零。论证只需要 \(f\) 在 \(]0,a]\) 规则。

b) 在 \(0<x\le e^{-1}\) 令 \(\phi(x)=\log\log(1/x)\)、\(f(x)=x(\cos\phi(x))'=\sin\phi(x)/\log(1/x)\)，再取 \(f(0)=0\)。它连续，且 \(g'_+(0)=0\)。但是 \(\int_\varepsilon^a f(t)\,dt/t=\cos\phi(a)-\cos\phi(\varepsilon)\) 无极限。

---
