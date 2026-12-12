## 题面

用例子证明：线性方程 $d\mathbf{x} / dt = A.\mathbf{x} + e^{\alpha t}\mathbf{p}(t)$ （其中 $A \in \mathcal{L}(\mathrm{E})$ 与 $t$ 无关，$\mathbf{p}$ 是一个多项式（系数在 E 中））可以有一个积分等于一个与 $\mathbf{p}$ 同次数的多项式，即使当 $\alpha$ 是 $A$ 的特征根时也是如此。

## 解答

取 $E=\mathbf R^2$，$A=\operatorname{diag}(0,1)$，$\alpha=0$，$p(t)=(0,t^m)$。令 $D=d/dt$，取
$$
u(t)=\left(0,-\sum_{j=0}^{m}D^j(t^m)\right).
$$
由于 $D^{m+1}(t^m)=0$，逐项相消得 $u'=Au+p$。$u$ 与 $p$ 的次数都是 $m$，而 $\alpha=0$ 确为 $A$ 的特征值；强迫项位于另一个特征空间。

---
