## 题面

令 $\mathrm{X} = [0,1]$ 赋以勒贝格测度，并令 $\mathrm{N}\colon \mathrm{X}\times \mathrm{X}\to \mathbf{R}_{+}$ 满足 $\mathrm{N}(x,y) = |x - y|$。自同态 $u_{\mathrm{N}}$（作用于 $\mathrm{L}^2 (\mathrm{X})$）不是正的。

## 解答

取 $f(x)=1$（$0\le x<1/2$）和 $f(x)=-1$（$1/2<x\le1$）。有 $\int_0^1f=0$。由 $|x-y|=\int_0^1(1_{x>t}-1_{y>t})^2\,dt$ 及 Fubini，
$$
\langle f,u_N f\rangle=-2\int_0^1\left|\int_t^1 f(x)\,dx\right|^2\,dt<0.
$$
故 $u_N$ 不是正算子。

---
