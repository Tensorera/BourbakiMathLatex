## 题面

a) 设 $f$ 是定义在集合 $\mathbf{X}$ 上的实值函数，$\mathbf{A}$ 是 $\mathbf{X}$ 的一个非空子集，$\varphi$ 是定义在 $f(\mathbf{A})$ 上的递增实值函数。若 $\varphi$ 在点 $a = \sup_{x \in \mathbf{A}} f(x)$ 处连续，则 $\sup_{x \in \mathbf{A}} \varphi(f(x)) = \varphi(\sup_{x \in \mathbf{A}} f(x))$ 。

b) 设 f 是定义在由滤子 F 滤子化的集合 X 上的实值函数，$\varphi$ 是定义在 f 关于 F 的聚点所成之集的一个开邻域 V 上的实值函数。试证：若 $\varphi$ 在 V 上递增且连续，则

$$
\lim \sup _ {\mathfrak {F}} (\varphi \circ f) = \varphi (\lim \sup _ {\mathfrak {F}} f).
$$

## 解答

**(a)** 若 $\varphi(a)$ 要有意义，$\varphi$ 须在 $a$ 处也定义（当 $a$ 未达到时指在 $f(A)\cup\{a\}$ 上的连续延拓）。原值集从下方逼近 $a$；若上确界已达到，结论由单调性立即得；若未达到，对任何原值 $t$ 取一串不小于 $t$ 且趋于 $a$ 的值。单调性和连续性给 $\varphi(t)\le\varphi(a)$，同时逼近的像趋于 $\varphi(a)$。两面合起来即等号。若允许 $a=\pm\infty$，需在扩充序拓扑内作同样的定义。

**(b)** 在扩充实线中令 $K$ 为 $f$ 的聚值集，非空且紧。题中的邻域须包含扩充意义的全部聚值（包括可能的无穷）。$f$ 最终在 $V$ 内：否则可添上 $f^{-1}(\overline{\mathbb R}\setminus V)$ 将滤子加细，紧性给出一个 $K$ 中但在 $V$ 外的聚值，矛盾。像函数的聚值恰等于 $\varphi(K)$。一边由连续性即得；对另一边，沿使像函数趋于该聚值的一个加细超滤子，$f$ 在紧空间中有极限且属于 $K$，再用连续性。故取最大聚值并用单调性得 $\limsup(\varphi\circ f)=\max\varphi(K)=\varphi(\max K)=\varphi(\limsup f)$。若只计有限聚值，命题不周全，例如 $f(n)=n$ 的有限聚值集为空。

---
