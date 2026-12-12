## 题面

若 $x, y, a, b$ 均 $> 0$ ，试证

$$
x \log \frac {x}{a} + y \log \frac {y}{b} \geqslant (x + y) \log \frac {x + y}{a + b}
$$

等号仅当 x/a = y/b 时成立。

## 解答

函数 $\varphi(t)=t\log t$ 在 $(0,\infty)$ 上严格凸，因为 $\varphi''(t)=1/t>0$。用权重 $a/(a+b)$、$b/(a+b)$ 对 $x/a,y/b$ 应用凸性，再乘以 $a+b$，得到
$$
a\varphi(x/a)+b\varphi(y/b)\ge (a+b)\varphi((x+y)/(a+b)).
$$
写开即为所求。两权重都严格为正，故等号恰在 $x/a=y/b$ 时成立。

---
