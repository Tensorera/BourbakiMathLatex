## 题面

试证（对 $n$ 用归纳法）

$$
\mathrm{D} ^ {n} \left(\operatorname{Arc} \tan x\right) = (- 1) ^ {n - 1} \frac {(n - 1) !}{(1 + x ^ {2}) ^ {n / 2}} \sin \left(n \operatorname{Arc} \tan \frac {1}{x}\right).
$$

## 解答

对一切实数 $x$，正确的角取 $\theta(x)=\arg(x+i)\in(0,\pi)$。当 $x>0$ 时它就是题中写出的 $\operatorname{Arc}\tan(1/x)$。用通常取值于 $(-\pi/2,\pi/2)$ 的反正切时，$x<0$ 要加 $\pi$，$x=0$ 则取 $\theta=\pi/2$；例如 $n=1,x=-1$ 已能看到直接套用原式的符号错误。

从
$$
(\operatorname{Arc}\tan x)'=\frac{1}{2i}\left(\frac{1}{x-i}-\frac{1}{x+i}\right)
$$
出发，对 $n$ 归纳求导，得
$$
D^n\operatorname{Arc}\tan x
=\frac{(-1)^{n-1}(n-1)!}{2i}
 \bigl((x-i)^{-n}-(x+i)^{-n}\bigr).
$$
写 $x\pm i=(1+x^2)^{1/2}e^{\pm i\theta(x)}$，代入即为所求正弦式。

---
