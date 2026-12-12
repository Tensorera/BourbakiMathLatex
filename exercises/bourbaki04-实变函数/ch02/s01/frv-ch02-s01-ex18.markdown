## 题面

设 $f$ 是有限实函数，在开区间 $I$ 上连续。为使 $f$ 在 $I$ 上是凸的，必须且只需对每个 $x \in I$ 有

$$
\operatorname * {l i m s u p} _ {h \to \infty} \left(\frac {1}{2 h} \int_ {x - h} ^ {x + h} f (t) d t - f (x)\right) \geqslant 0
$$

（按 I, p.~46 习题 9 的方式论证）。

## 解答

现存英文印本的极限也是 \(h\to\infty\)。对 \(I\ne\mathbb R\) 实际没有这样的可取 \(h\)。即使 \(I=\mathbb R\)，逆命题也不成立：令 \(f(x)=-e^{-x^2}\)。其对称平均趋于 \(0\)，故所给上极限为 \(e^{-x^2}>0\)。这个函数有界且非常数，因而在 \(\mathbb R\) 上不凸。凸函数的必要性在可以取所给积分时成立，因为 \(f(x+t)+f(x-t)\ge2f(x)\)。

一个成立的局部判据是
\[
\limsup_{h\downarrow0}\frac{(2h)^{-1}\int_{x-h}^{x+h}f(t)\,dt-f(x)}{h^2}\ge0
\qquad(x\in I).
\]
必要性同上。为证充分性，令 \(F=f+\varepsilon x^2\)，其归一化平均差的上极限至少为 \(\varepsilon/3>0\)。若 \(F\) 在某弦上方，\(F\) 减这条弦所在的直线在该弦区间取得正最大值于内部一点 \(x\)。足够小的 \(h\) 上，\(F\) 的对称平均差便非正，因为直线的对称平均等于自身。这与严格正的上极限矛盾。故 \(F\) 凸，令 \(\varepsilon\downarrow0\) 即得 \(f\) 凸。

---
