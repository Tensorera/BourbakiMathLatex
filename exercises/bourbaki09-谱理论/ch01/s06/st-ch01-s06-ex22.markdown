## 题面

设 $\mathrm{A} = \mathcal{C}([0,1])$。证明由 [0, 1] 上的恒等函数所生成的 A 的理想 I 不是闭的。

## 解答

理想为 $I=\{t\mapsto t g(t):g\in C([0,1])\}$。函数 $\sqrt t$ 不在 $I$，因为 $t>0$ 时相应商 $t^{-1/2}$ 不能连续延拓到 $0$。另一方面，$t/\sqrt{t+\varepsilon}\in I$ 且一致趋于 $\sqrt t$：对 $t\le\varepsilon$ 误差至多 $\sqrt\varepsilon$；对 $t>\varepsilon$ 用 $1-(1+\varepsilon/t)^{-1/2}\le\varepsilon/t$ 得同一上界。因此 $I$ 不闭。

---
