## 题面

设 A 为赋范代数，$b = \inf_{x \neq 0} \|x^{2}\|/\|x\|^{2}$。则

$$
b \leqslant \inf _ {x \neq 0} \frac {\varrho (x)}{\| x \|} \leqslant \sqrt {b}.
$$

## 解答

若 $b=0$，下界自动。若 $b>0$，迭代 $\|x^{2^k}\|\ge b^{2^k-1}\|x\|^{2^k}$，取 $2^k$ 次根再用谱半径公式，得 $\rho(x)\ge b\|x\|$。另一方面 $\rho(x)^2=\rho(x^2)\le\|x^2\|$，对非零 $x$ 取下确界即得上界。

---
