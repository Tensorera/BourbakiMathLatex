## 题面

证明沃利斯公式

$$
\lim _ {n \rightarrow \infty} \frac {1}{\sqrt {n}}. \frac {2 . 4 . 6 \dots 2 n}{1 . 3 . 5 \dots (2 n - 1)} = \sqrt {\pi}
$$

试利用习题 31 及不等式 $\sin^{n+1}x \leqslant \sin^{n}x$ （对 $0 \leqslant x \leqslant \pi/2$ ）。

## 解答

记 $P_n=(2\cdot4\cdots 2n)/(1\cdot3\cdots(2n-1))$。按第 31 题，$J_{2n+1}=P_n/(2n+1)$、$J_{2n}=\pi/(2P_n)$、$J_{2n-1}=P_n/(2n)$。而 $0\le\sin x\le1$ 给出 $J_{2n+1}\le J_{2n}\le J_{2n-1}$。代入后得到
$$
\pi n\le P_n^2\le\pi(n+1/2).
$$
除以 $n$，取平方根并取极限，便得沃利斯公式。

---
