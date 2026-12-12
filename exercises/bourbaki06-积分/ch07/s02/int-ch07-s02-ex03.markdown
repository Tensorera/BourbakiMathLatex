## 题面

设 B 为局部紧空间，H 为局部紧群。置 $\mathbf{X} = \mathbf{B} \times \mathbf{H}$，群 H 通过下式在 X 上作用：

$$
(b, \xi) \xi^ {\prime} = (b, \xi \xi^ {\prime}).
$$

令 $\lambda$ 为 $B = X / H$ 上的测度，$\beta$ 为 $H$ 上的左 Haar 测度。则 $\lambda^{\sharp} = \lambda \otimes \beta$。

## 解答

对 $f\in C_c(B\times H)$，选代表 $(b,e)$ 计算轨道平均，即 $f^b(b)=\int_H f(b,\xi)\,d\beta(\xi)$。由提升测度定义及 Fubini，
\[
\lambda^\sharp(f)=\int_Bd\lambda(b)\int_Hf(b,\xi)\,d\beta(\xi)
=(\lambda\otimes\beta)(f).
\]
两测度在全部紧支连续函数上相同，故相等。这对实、复测度也可分别按其线性分解处理。

---
