## 题面

记号同习题 2，证明：若 X 在 T 中闭，则对每个定义在 T 上的数值函数 $f \geqslant 0$，$\int^{*}(f \circ j) d\mu_{X} = \int^{*} f d\nu$（注意映射 $j$ 是逆紧的，并利用 §4 的命题 2）。在同样条件下，若 $\mathbf{f}$ 是 T 到 $\overline{\mathbf{R}}$ 或到一个 Banach 空间中的映射，则为使 $\mathbf{f} \circ j$ 是 $\mu_{X}$ -可积的，必须且只需 $\mathbf{f}$ 是 $\nu$ -可积的，此时 $\int(\mathbf{f} \circ j)\mu_{X} = \int \mathbf{f} d\nu$（§4, 定理 2）。

## 解答

由于 $X$ 闭，任意 $T$ 中紧集 $K$ 的原像 $K\cap X$ 都紧，故 $j$ 适当。其正测度像 $j_*\mu_X=\nu$。适当映射的上积分换元公式（§4 命题 2）直接给出
\[
\int^* f\,d\nu=\int^*(f\circ j)\,d\mu_X.
\]
§4 定理 2 对适当映射给出可测性传递及积分换元。特别把上式用于 $|f|$ 或 $\|f\|$，就得到可积性的等价性，对可积函数得到
$\int f\,d\nu=\int(f\circ j)\,d\mu_X$。

---
