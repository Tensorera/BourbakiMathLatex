## 题面

设 $f$ 是定义在闭子集 $A$ （ $\overline{\mathbf{R}}$ 的）上的实值函数。用 $\limsup_{x \to a, x \geqslant a} f(x)$ [相应地 $\limsup_{x \to a, x \leqslant a} f(x)$ ]表示 $f(x)$ 当 $x$ 趋于点 $a \in A$ 且保持在 $A \cap [a, +\infty]$ 中时的上极限。

（相应地 A ∩ [---∞, a]）。试证：点 $a \in A$ （满足 $\limsup_{x \to a, x \geqslant a} f(x) \neq \limsup_{x \to a, x \leqslant a} f(x)$ ）所成之集是可数的。[证明：对每对有理数 p, q （满足 p < q ），考虑集 $G_{p,q}$ ，即点 $a \in A$ 中使

$$
\lim _ {x \rightarrow a, x \geqslant a} \sup f (x) \leqslant p <   q \leqslant \lim _ {x \rightarrow a, x \leqslant a} \sup f (x)
$$

成立的那些点所成之集；它是可数的（利用 § 2 习题 1）]。

## 解答

记右、左上极限为 $L_+(a),L_-(a)$。若二者不同，可在其间取有理 $p<q$，使它们位于 $p,q$ 的两侧。先考察 $L_+(a)\le p<q\le L_-(a)$ 的点，固定 $p,q$ 并取 $p<r<q$。令 $B=\{x\in A:f(x)>r\}$。由右上极限条件，$a$ 有不遇 $B$ 的右半邻域；特别 $a\notin B$。由左边条件，任一左半邻域都遇到 $B$，所以 $a\in\overline B$。对有限 $a$，这就是 §2 第 1 题的左聚着点，故至多可数。反向不等式用反射得到同结论，而 $\pm\infty$ 只贡献至多两个点。对有理 $p,q$ 取可数并即得。

---
