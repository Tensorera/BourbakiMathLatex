## 题面

在 $\Omega$ —— $\mathbf{Q}(\mathbf{X})$ 的一个代数闭包 —— 中，考虑 $\mathrm{E} = \mathbf{Q}(\mathbf{X})$ 与 $\mathrm{F} = \mathbf{Q}(\mathbf{X} + i)$ （其中 $i^2 = -1$ ）这两个域 $\mathbf{Q}$ 的纯超越扩张。证明 $\mathrm{E} \cap \mathrm{F} = \mathbf{Q}$ ，但 $\mathrm{E}$ 与 $\mathrm{F}$ 在 $\mathbf{Q}$ 上并非代数不相交。

## 解答

若 $a(X)=b(X+i)$，其中 $a,b\in\mathbf Q(T)$，在 $\mathbf Q(i)(X)$ 中作 $i\mapsto-i$ 的自同构，可得 $b(X+i)=b(X-i)$，即 $b(T+2i)=b(T)$。非恒定有理函数在代数闭包中若有有限极点，则非零平移给出无限多个极点，矛盾。无有限极点时是多项式，而正次数多项式的平移差有非零首项（零特征），也不能满足该等式。故 $b$ 是常数，交为 $\mathbf Q$。

但 $X$ 在 $\mathbf Q$ 上超越，在 $F$ 上却是 $T^2-2(X+i)T+(X+i)^2+1$ 的根。因此这组在 $\mathbf Q$ 上代数无关的单元素在 $F$ 上不再代数无关，$E,F$ 并非代数不相交。

---
