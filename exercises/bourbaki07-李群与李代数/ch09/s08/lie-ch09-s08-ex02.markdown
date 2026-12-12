## 题面

**第 2 题**

设 $f$ 是 $G$ 上的一个 $C^\infty$ 类复值函数。证明存在两个复值函数 $g$ 与 $\varphi$（$G$ 上的，$C^\infty$ 类），使得 $\varphi$ 是中心的且 $f = g * \varphi$。

## 解答

以 $\widehat f(\pi)$ 记各不可约 Fourier 矩阵，并用正的椭圆 Casimir 特征值 $c_\pi$ 衡量次数。光滑性等价于矩阵范数随 $c_\pi$ 任意次幂快速下降（紧群 Fourier 光滑性判据）。选正标量
$$
a_\pi=\sqrt{\|\widehat f(\pi)\|}+\exp(-\sqrt{1+c_\pi}).
$$
$a_\pi$ 快降，且 $\|\widehat f(\pi)/a_\pi\|\le\sqrt{\|\widehat f(\pi)\|}$ 也快降。因此 $\widehat\varphi(\pi)=a_\pi I$、$\widehat g(\pi)=\widehat f(\pi)/a_\pi$ 分别定义光滑函数，前者因矩阵为标量而中心。卷积的 Fourier 矩阵相乘，故 $g*\varphi=f$。

---
