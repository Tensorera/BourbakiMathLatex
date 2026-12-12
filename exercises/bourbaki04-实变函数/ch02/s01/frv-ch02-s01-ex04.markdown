## 题面

给出一个连续实函数 $f$（在紧区间 $\mathrm{I} \subset \mathbf{R}$ 上）的例子，使得复合函数 $x \mapsto \operatorname{sgn}(f(x))$ 在 $\mathrm{I}$ 上不是规则的（尽管 $\operatorname{sgn}$ 在 $\mathbf{R}$ 上是规则的）。

## 解答

在 \(I=[0,1]\) 上取 \(f(0)=0\)、\(f(x)=x\sin(1/x)\)（\(x>0\)）。它连续，因为 \(|f(x)|\le x\)。沿 \(x_n=(2n\pi+\pi/2)^{-1}\) 与 \(y_n=(2n\pi+3\pi/2)^{-1}\) 趋于 \(0\)，复合函数分别取 \(1\) 与 \(-1\)，没有右极限，因此不规则。

---
