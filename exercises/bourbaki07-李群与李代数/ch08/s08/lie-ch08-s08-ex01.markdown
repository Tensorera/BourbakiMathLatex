## 题面

**第 1 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $f$ 为 $\mathfrak{g}$ 上的不变多项式函数。证明 $f$ 在 $\operatorname{Aut}(\mathfrak{g})$ 下不变，当且仅当 $f|\mathfrak{h}$ 在 $\operatorname{Aut}(\mathrm{R})$ 下不变。推出，若 $\mathrm{R}$ 的邓金图有非平凡自同构，则 $\mathfrak{g}$ 上存在一个在 $\operatorname{Aut}(\mathfrak{g})$ 下不变的不变多项式函数。

## 解答

Chevalley 限制把不变多项式同构到 $k[\mathfrak h]^W$。对任一 $\mathfrak g$ 的自同构，先用初等内自同构把其送出的分裂嘉当拉回 $\mathfrak h$；剩下的自同构在 $\mathfrak h^*$ 上给出根系自同构，且每个根系自同构都可如此实现。限制的单射性给断言。非平凡图自同构 $s$ 把一般 $H$ 送到不同的 $W$-轨道：避开有限个真线性子空间 $\ker(s-w)$ 即可。有限群不变量分离轨道，可先在两轨道上插值再平均，故有 $W$-不变量不被 $s$ 固定，取限制的原像。

---
