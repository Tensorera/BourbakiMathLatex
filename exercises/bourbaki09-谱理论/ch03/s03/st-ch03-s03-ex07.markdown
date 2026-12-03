## 题面

设 E 和 F 是巴拿赫空间，u 是 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 的一个元素。证明 u 是弗雷德霍姆映射，当且仅当下列条件被满足：

**(i)** 存在 E 上的一个连续半范数 p 和 $C \geqslant 0$，使得从 E 到 $(E, p)$ 的分离完备化的典范映射是紧的，且

$$
\| x \| \leqslant \mathrm{C} \| u (x) \| + p (x)
$$

对所有 $x \in E$ 成立；

**(ii)** 存在一个连续半范数 $q$（$\mathrm{F}'$ 上的）和 $\mathrm{C}' \geqslant 0$，使得从 $\mathrm{F}'$ 到 $(\mathrm{F}', q)$ 的分离完备化的典范映射是紧的，且

$$
\| y ^ {\prime} \| \leqslant \mathrm{C} ^ {\prime} \| ^ {t} u (y ^ {\prime}) \| + q (y ^ {\prime})
$$

对所有 $y' \in F'$ 成立。

## 解答

先证一个估计准则。若 $\|x\|\le C\|ux\|+p(x)$，其中 $E$ 到 $p$ 的分离完备化的典范映射紧，则 $u$ 有有限维核及闭像。确实，在核上原范数不超过 $p$，其单位球在 $p$ 意义下相对紧，因此原范数下也相对紧，故核有限维。取其闭补空间 $X$。若 $u|_X$ 没有正下界，则存在 $x_j\in X$、$\|x_j\|=1$ 且 $ux_j\to0$。从紧性取一个在 $p$ 下 Cauchy 的子列；将估计应用于差向量，得到该子列在原范数中 Cauchy。极限是 $X\cap\ker u$ 中的单位向量，矛盾。所以 $u|_X$ 有正下界，像闭。

由 (i) 应用该准则得到 $u$ 的闭像及有限维核。由 (ii) 应用到转置 $u^{\mathsf t}$ 得其核有限维；它等于 $\operatorname{im}(u)$ 的零化子。由于像闭，Banach 商 $F/\operatorname{im}(u)$ 的对偶就是这个零化子，故商有限维。于是 $u$ 为 Fredholm。

反过来，若 $u$ 为 Fredholm，取核的连续有限秩投影 $P$。$u$ 在 $\ker P$ 到其闭像之间可逆，故有 $\|x\|\le C\|ux\|+\|Px\|$。取 $p=\|P(\cdot)\|$ 即得 (i)。再把 $u$ 按核、闭像及有限维余空间写成一个同构块和零块，转置后 $u^{\mathsf t}$ 亦为 Fredholm，且同样的投影论证给出 (ii)。

---
