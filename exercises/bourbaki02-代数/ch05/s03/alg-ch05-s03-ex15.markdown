## 题面

\* 给出一个域 K 的例子，它包含两个子域 $\mathbf{K}_1$ , $\mathbf{K}_2$ ，使得 K 在 $\mathbf{K}_1$ 上是代数的，在 $\mathbf{K}_2$ 上也是代数的，但在 $\mathbf{K}_1 \cap \mathbf{K}_2$ 上不是代数的。 （取 $\mathbf{K} = \mathbf{Q}(T)$ , $\mathbf{K}_1 = \mathbf{Q}(T^2)$ ，以及 $\mathbf{K}_2 = \mathbf{Q}(T^2 - T)$ 。验证 $[\mathbf{K} : \mathbf{K}_1] = 2$ , $[\mathbf{K} : \mathbf{K}_2] = 2$ 且 $\mathbf{K}_1 \cap \mathbf{K}_2 = \mathbf{Q}$ 。 为此，注意一个元素 $f(T)$ （ $\mathbf{K}_1 \cap \mathbf{K}_2$ 中的）满足条件 $f(-T) = f(T)$ 与 $f(1 - T) = f(T)$ .)

## 解答

取 $K=\mathbb Q(T)$、$K_1=\mathbb Q(T^2)$、$K_2=\mathbb Q(T^2-T)$。$T$ 在各子域上均满足二次方程，且不属于相应的子域。前者可用 $T\mapsto -T$ 看出，后者可用 $T\mapsto1-T$ 看出，因为这些变换分别固定相应子域而移动 $T$。故两个次数均为 $2$。

若 $f(T)$ 属于交，则它在上述两个变换下不变，因而在两者复合的平移 $T\mapsto T+1$ 下也不变。若它有有限极点，则在代数闭包中把该极点平移任意整数会得到无穷多个不同极点，这与有理函数的极点有限矛盾。因此 $f$ 没有有限极点，其约分后的分母为常数。若其多项式次数为 $d>0$，则 $f(T+1)-f(T)$ 的 $T^{d-1}$ 系数为 $d$ 乘首项系数，非零，仍矛盾。所以 $f$ 是有理常数。交为 $\mathbb Q$，而 $T$ 在 $\mathbb Q$ 上超越，故 $K$ 在该交上并非代数。

---
