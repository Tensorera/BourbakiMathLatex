## 题面

**第 24 题**

**(a)** 设 E 是特征 2 的域，$\Delta$ 是 E 的导子，K 是 E 中  的核所成的$\Delta$子域；假设 $[E:K]=2$。证明 ，$\Delta^{2}=a\Delta$其中 $a\in K$，并证明对于 E 中$t\in E$元素 t，要写成$\Delta x/x$  的形式，必要且充分条件是 $\Delta t=at+t^{2}$。

**(b)** 设 B 是特征 2 的因子分解局部整环，m 是其极大理想，E 是其分式域， 是 E$\Delta$ 的导子；假设 E 的子域 K（ 的核）满足 ；此$\Delta$外，假设 {}m{ }中存在两个元素 x、y，使  和  生成 B 的理想 $\Delta x$q，$\Delta y$该理想由  生成。证明：若  $\Delta(B)$属于 q，则存在$t = \Delta z / z$ B 的一个可逆元素 u，使 （写成 ，其中 r$t = \Delta u / u$、s $t = r \Delta x + s \Delta y$属于 B，并使用 (a)）。

## 解答

**(a)** 由于特征 $2$，$\Delta^2$ 是 $K$-导数。取 $x\notin K$，则 $E=K(x)$，而 $E$ 上的 $K$-导数由在 $x$ 上的值决定。故 $\Delta^2=a\Delta$，其中 $a=\Delta^2x/\Delta x$；比较 $\Delta\Delta^2$ 与 $\Delta^2\Delta$ 得 $\Delta(a)=0$，即 $a\in K$。若 $\Delta u=tu$，再次求导即得 $\Delta t=at+t^2$。反之，$t=0$ 时取 $u=1$。若 $t\ne0$ 且满足方程，导数 $D=t^{-1}\Delta$ 满足 $D^2=D$。选 $v$ 使 $u=Dv\ne0$，则 $Du=u$，亦即 $\Delta u/u=t$。

**(b)** 除以 $\Delta x,\Delta y$ 的最大公因子，与此同时将 $t$ 除以同一元素，可假定 $f=\Delta x$、$g=\Delta y$ 互素。缩放后的导数仍把 $B$ 映入自身，因为 $\Delta(B)\subseteq(f,g)$ 在缩放前成立，并且其常量域仍为 $K$。写 $t=rf+sg$。由 (a) 和 $\Delta f=af,\Delta g=ag$，有
$$
f(\Delta r+r^2 f)=g(\Delta s+s^2 g).
$$
互素性给出 $b\in B$ 使 $\Delta r+r^2 f=bg$ 和 $\Delta s+s^2g=bf$。对这两个等式求导，并用 $\Delta^2=a\Delta$，得到 $(\Delta b)f=(\Delta b)g=0$，故 $\Delta b=0$。置 $h=rs+b$，则 $\Delta r+tr=hg$、$\Delta s+ts=hf$、$\Delta h=th$。于是展开
$$
u=1+rx+sy+hxy
$$
便得 $\Delta u=tu$：交叉项 $h(gx+fy)$ 成对抵消。且 $u\in1+\mathfrak m$，所以是单位。恢复原导数即得题意。这个单位公式也见 [Samuel, Lectures on Unique Factorization Domains, Lemma 5.1](https://mathweb.tifr.res.in/Documents/Publications/Lectures/tifr30.pdf#page=74)。

---
