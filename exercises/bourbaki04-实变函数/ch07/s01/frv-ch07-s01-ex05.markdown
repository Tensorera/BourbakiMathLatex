## 题面

把 VII, p.~310 与 311 的引理 1 与引理 2 推广到任意的对数凸函数（cf.~I, p.~45, exerc. 2）。证明每个对数凸函数都是凸的。

## 解答

正函数 \(F\) 对数凸等价于对 \(0<\theta<1\) 和 \(x,y\in I\) 有
\[
F((1-\theta)x+\theta y)\le F(x)^{1-\theta}F(y)^\theta .
\]
设 \(F_j\) 为有限多个这样的函数，逐项应用此式后相加，再用指数 \(1/(1-\theta)\)、\(1/\theta\) 的 Hölder 不等式：
\[
\sum_j F_j((1-\theta)x+\theta y)
\le \Big(\sum_j F_j(x)\Big)^{1-\theta}
     \Big(\sum_j F_j(y)\Big)^\theta .
\]
这是引理 1，且无需可微性。

对引理 2，在每个参数 \(t\) 上先写同一个不等式，然后对 \(t\) 积分并用积分形式的 Hölder 不等式，得
\[
\int_J F((1-\theta)x+\theta y,t)\,dt
\le\Big(\int_J F(x,t)\,dt\Big)^{1-\theta}
    \Big(\int_J F(y,t)\,dt\Big)^\theta .
\]
只需正性、积分可定义以及有限性；对无界区间也可先用紧子区间，再取单调极限。最后由加权算术–几何平均不等式 \(F(x)^{1-\theta}F(y)^\theta\le(1-\theta)F(x)+\theta F(y)\)，每个对数凸函数均凸。

---
