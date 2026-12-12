## 题面

设 $f$ 是 $\mathbf{R}$ 到其自身的一个连续映射。

a) 试证：若 $f$ 在 $\mathbf{R}$ 上一致连续，则存在两个实数 $\alpha \geqslant 0$ 与 $\beta \geqslant 0$ ，使得 $|f(x)| \leqslant \alpha |x| + \beta$ 对一切 $x \in \mathbf{R}$ 成立。b) 试证：若 $f$ 在 $\mathbf{R}$ 中单调且有界，则 $f$ 在 $\mathbf{R}$ 上一致连续。

## 解答

**(a)** 取 $\delta>0$，使距离 $\le\delta$ 时函数值之差绝对值 $\le1$。将 $0$ 到 $x$ 的线段分成至多 $|x|/\delta+1$ 段，每段长度 $\le\delta$。沿各段相加得 $|f(x)|\le |x|/\delta+1+|f(0)|$。

**(b)** 单调有界函数在两端有有限极限，故任给 $\varepsilon>0$，可取 $R$ 使两条尾部各自的函数值振幅 $<\varepsilon$。它在紧区间 $[-R-1,R+1]$ 上一致连续。将相应的 $\delta$ 取得 $\le1$，任意距离 $<\delta$ 的两点或者同在一条尾部，或者同在该紧区间。因此在全直线上一致连续。

---
