## 题面

设 $\top$ 是集合 E 上未必处处有定义的一个合成律。设 E' 为 $\mathfrak{P}(E)$ 的由诸集合 $\{x\}$ （其中 $x$ 遍历 E）与 E 的空子集 $\varnothing$ 所组成的子集；证明 E' 是 $\mathfrak{P}(E)$ 在律 $(X,Y)\mapsto X\top Y$ （习题1）下的稳定子集；由此推出，若 $\overline{E}$ 表示通过向 E 添加（《集合论》II，§ 4，第 8 号）一个元素 $\omega$ 而得到的集合，则律 $\top$ 可以延拓到 $\overline{E} \times \overline{E}$ 上，使得律 $\top$ 与该延拓律在 E 上诱导的律相同。

## 解答

按习题 1，$\varnothing\top X=X\top\varnothing=\varnothing$ 对任意 $X\subseteq E$ 成立。对 $x,y\in E$，有

$$
\{x\}\top\{y\}=
\begin{cases}
\{x\top y\}, & x\top y\text{ 有定义},\\
\varnothing, & x\top y\text{ 无定义}.
\end{cases}
$$

所以 $E'$ 对该合成律封闭。以双射 $\iota:\overline E\to E'$ 把 $x\in E$ 送到 $\{x\}$，把 $\omega$ 送到 $\varnothing$。定义 $u\star v=\iota^{-1}(\iota(u)\top\iota(v))$，便在 $\overline E$ 上得到处处有定义的合成律。对 $x,y\in E$，若原积有定义，则 $x\star y=x\top y\in E$，否则 $x\star y=\omega$。因此把新律限于两个输入和结果都在 $E$ 的情形，所得部分律恰是原律。

---
