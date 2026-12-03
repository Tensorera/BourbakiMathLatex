## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间，u 为 E 上的一个单射自伴部分算子。部分算子 $u^{-1}$ 是自伴的。

## 解答

设 $D=\operatorname{dom}u$。由于 $u$ 自伴且单射，
$$
(\operatorname{im}u)^\perp=\ker u^*=\ker u=\{0\}.
$$
故 $u^{-1}$ 的定义域 $\operatorname{im}u$ 稠密。采用第二变量线性的内积约定，向量 $y$ 属于 $\operatorname{dom}((u^{-1})^*)$ 且伴随值为 $z$，恰当且仅当
$$
\langle y,x\rangle=\langle z,ux\rangle\qquad(x\in D).
$$
这等价于 $z\in\operatorname{dom}u^*$ 且 $u^*z=y$。因 $u^*=u$，等价于 $y\in\operatorname{im}u$ 且 $z=u^{-1}y$。因此 $(u^{-1})^*=u^{-1}$。

---
