## 题面

设 $\alpha$ 是一个实数 $>1$ ，并令 $\beta = 1 - \alpha < 0$ 。设 $g$ 是定义在 X 上的一个有限函数，使得 $g(x) > 0$ 对一切 $x \in X$ 成立，且 $M(g) > 0$ ；试证：对每个定义在 X 上的有限函数 $f \geqslant 0$ （它使 $M(f)$ 为有限），

$$
M (f ^ {\alpha} g ^ {\beta}) \geqslant (M (f)) ^ {\alpha} (M (g)) ^ {\beta}
$$

（适当地应用 Hölder 不等式）。

## 解答

若 $M(g)=+\infty$，按负幂的极限约定右边为零；若 $M(f^\alpha g^\beta)=+\infty$，结论也立即成立。其余情形用
$f=(f^\alpha g^{1-\alpha})^{1/\alpha}g^{\,1-1/\alpha}$。
对右式以 $1/\alpha$、$1-1/\alpha$ 为权应用 Hölder，得到
$M(f)\le M(f^\alpha g^\beta)^{1/\alpha}M(g)^{1-1/\alpha}$。
因 $0<M(g)<\infty$，取 $\alpha$ 次幂后除过即得。

---
