## 题面

设 $n \in \mathbf{N}$ ，$U$ 是 $\mathbf{R}^n$ 的开子集。设 $k \in \mathbf{N}$ 且 $p \in ]1, +\infty[$ 。空间 $W^{k,p}(U)$ 是自反的。

## 解答

映射 $f\mapsto(\partial^\alpha f)_{|\alpha|\le k}$ 把 $W^{k,p}(U)$ 等距识别为有限个 $L^p(U)$ 的乘积中的子空间，按所选等价范数也可使用乘积的 $p$ 范数。这个子空间闭：若各分量在 $L^p$ 中趋于 $g_\alpha$，就在测试函数配对中取极限，得到 $g_\alpha=\partial^\alpha g_0$。由于 $1<p<\infty$，$L^p(U)$ 自反，故其有限乘积和闭子空间也自反。

---
