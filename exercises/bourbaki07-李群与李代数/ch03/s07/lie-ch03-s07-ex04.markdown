## 题面

**第 4 题**

设 $n \in \mathbf{N}^*$, p 是素数, G 是 $p$$G$$\mathbf{GL}(n, \mathbf{Z}_p)$ 中所有元素在 p $p$ 时模 p 同余于 1 (而在 $p \neq 2$$p = 2$ 时模 4 同余于 1) 的矩阵所成的集合. 则 G 是 $G$$\mathbf{GL}(n, \mathbf{Z}_p)$ 的开子群.

**(a)** 证明 G 没有阶为 $\neq 1$ 的有限阶元素.

**(b)** 证明 $\mathbf{GL}(n, \mathbf{Z}_p)$ 的每个有限子群都同构于  时 $\mathbf{GL}(n, \mathbf{Z} / p\mathbf{Z})$ 的一个子群 (而 $p \neq 2$ 时同构于 $\mathbf{GL}(n, \mathbf{Z} / 4\mathbf{Z})$ 的一个子群).$p = 2$

## 解答

模 $p$（若 $p$ 奇）或模 $4$（若 $p=2$）约化是连续群同态，故其核 $G$ 为开子群。

**(a)** 设 $X=I+M\ne I$ 在该核中，记 $a$ 为 $M$ 的最小条目赋值，故奇 $p$ 时 $a\ge1$、$p=2$ 时 $a\ge2$。在 $X^p-I$ 的二项式中，$pM$ 的最小赋值为 $a+1$；中间项至少 $1+2a>a+1$，尾项至少 $pa>a+1$。故 $X^p-I$ 的最小赋值恰为 $a+1$。若正整数 $r$ 与 $p$ 互素，则 $X^r-I$ 的首项 $rM$ 赋值 $a$，其余项至少 $2a$，故最小值恰为 $a$。把任何正整数分解为 $p$ 幂与互素因子，迭代知 $X$ 的任何正幂都不同于 $I$。

**(b)** 任一有限子群与该无挠核之交平凡，故约化在其上单射。对应的靶分别为奇 $p$ 的 $\mathrm{GL}(n,\mathbb Z/p\mathbb Z)$ 和 $p=2$ 的 $\mathrm{GL}(n,\mathbb Z/4\mathbb Z)$。

---
