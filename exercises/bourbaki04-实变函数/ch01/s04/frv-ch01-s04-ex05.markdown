## 题面

设 $f$ 是开区间 $]a, +\infty[$ 上的凸函数；若存在一点 $c > a$，使得 $f$ 在 $]c, +\infty[$ 上严格递增，则 $\lim_{x \to +\infty} f(x) = +\infty$。

## 解答

在严格递增的尾区间取 $u<v$，割线斜率 $s=(f(v)-f(u))/(v-u)>0$。由凸性，对 $x>v$ 有 $(f(x)-f(v))/(x-v)\ge s$，故 $f(x)\ge f(v)+s(x-v)\to+\infty$。

---
