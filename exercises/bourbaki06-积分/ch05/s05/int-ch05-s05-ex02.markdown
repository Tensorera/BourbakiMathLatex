## 题面

设 $g$ 为 $\mathbf{T}$ 上的一个正函数，关于 $\mu$ 可测且本性有界，并令 $\nu = g \cdot \mu$。证明：若函数 $\mathbf{f}$ 定义在 $\mathbf{T}$ 上、取值于一个 Banach 空间或 $\overline{\mathbf{R}}$ 中，且为 $\mu$ -可积，则 $\mathbf{f}$ 为 $\nu$ -可积。（注意对某个常数有 $\nu \leqslant a\mu$，其中 $a > 0$，并利用 Ch. IV, §1, No. 3 的命题 15。）

## 解答

设 \(0\le g\le a\) 局部 \(\mu\)-几乎处处。则 \(\nu=g\cdot\mu\le a\mu\)，故 \(\mu\)-可测函数对 \(\nu\) 仍可测，且
\[
 \int^*|\mathbf f|\,d\nu\le a\int^*|\mathbf f|\,d\mu<\infty.
\]
第一点可由 Lusin 紧集的测度亏损至多放大 \(a\) 倍看出，第二点来自上积分对测度的单调性。由范数可积判据，\(\mathbf f\) 对 \(\nu\) 可积。若取扩展实值，\(\mu\)-几乎处处有限也因支配关系传给 \(\nu\)。

---
