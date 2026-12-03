## 题面

除非另有明确说明，本文所考虑的所有环均假定为交换环。

设 K 是一个序域，并设 $\tilde{K}$ 为所有使得分割 (S, D) 为真分割的上界集 D 所构成的集合；证明 $\tilde{K}$ 是一个序域，其中加法取为幺半群 $\mathfrak{M}(K)$ 的加法，而两个元素 $D_{1}$ 与 $D_{2}$ （均属于 $\tilde{K}$ 且包含于 $K_{+}$ ）的乘积定义为集合 $\langle D_{1}D_{2}\rangle$ （VI，第 35 页，习题 30），其中 $D_{1}D_{2}$ 表示由 $x_{1}x_{2}$ （ $x_{1}\in D_{1}$ ， $x_{2}\in D_{2}$ ）组成的集合。证明：对于从 K 到序域 E 的稠密子域 F 上的任意递增同态 f，存在从 E 到 $\tilde{K}$ 中的递增同态 g，使得 $g\circ f$ 是 K 到 $\tilde{K}$ 中的自然单射。

## 解答

用 $K$ 的序一致性构造完备化。以 $K_{>0}$ 按反向大小为指标，记 $x_\varepsilon\in K$ 为柯西网，如果对每个 $\delta>0$，当 $\varepsilon,\eta$ 充分小时有 $|x_\varepsilon-x_\eta|<\delta$。两网等价，如果其逐项之差趋于零。令 $C$ 为这些网的等价类。

每个柯西网最终有界，故逐项加法、乘法保持柯西性质和等价关系，给出 $C$ 的交换环结构。若 $[x_\varepsilon]\ne0$，则存在 $\delta>0$，使得无论指标多小，都还能找到 $|x_\varepsilon|\ge\delta$ 的项。柯西性说明最终所有项均同号，并且绝对值至少为 $\delta/2$。因此倒数在足够小指标处有定义，且由
$$
|x_\varepsilon^{-1}-x_\eta^{-1}|
=\frac{|x_\varepsilon-x_\eta|}{|x_\varepsilon x_\eta|}
$$
仍为柯西网，给出逆元。把最终有某个严格正的 $K$ 中下界的类定义为正。由刚才的同号性，这给出全序，且与加法和正数乘法相容。常数网构成 $K$ 的一个序同构像。记其为 $K$。每个网代表 $x=[x_\varepsilon]$ 都满足 $x_\varepsilon\to x$：在一个给定小界内，充分晚的所有代表项与某一固定的充分晚的 $x_\varepsilon$ 相差小于该界。因此 $K$ 稠密于 $C$。每个 $C$ 的正元素也从下被 $K$ 中某个正数所界，所以 $K_{>0}$ 的小界足以检验 $C$ 的收敛。若有一个 $C$ 中的柯西网，可用 $K$ 中的点以逐渐趋零的误差逼近，所得 $K$-柯西网的类便是其极限。具体可对每个 $\varepsilon\in K_{>0}$ 从该网取一充分晚的项，此后诸项距它皆小于 $\varepsilon$，再选一个 $K$ 中点距所取项小于 $\varepsilon$。这些 $K$ 中点依 $\varepsilon$ 构成柯西网，并收敛到所求极限。

对 $x\in C$ 令 $D_x=\{a\in K:a\ge x\}$。由第 35 题和稠密性，$D_x$ 给出真分割，而且 $x\mapsto D_x$ 保持并反映序（上界集按逆包含排序）。反之若 $D$ 给出真分割，对每个 $\varepsilon>0$ 取 $s_\varepsilon\notin D$、$d_\varepsilon\in D$ 使 $0<d_\varepsilon-s_\varepsilon<\varepsilon$。任一 $s_\varepsilon$ 都小于任一 $d_\eta$，故这两族都是柯西网，并代表同一个 $x\in C$。对每个 $d\in D$ 有 $s_\varepsilon<d$，所以 $x\le d$。若 $s\notin D=M(A)$，则有 $a\in A$ 使 $s<a$；每个 $d_\varepsilon\ge a$，故 $x\ge a>s$。所以 $D=D_x$，得到双射。

集合 $D_x+D_y$ 的元素全都不小于 $x+y$，且由稠密性可取得任意接近 $x+y$ 的元素。于是其 $K$ 中的下界恰是所有不超过 $x+y$ 的 $K$ 元素，取这些下界的上界集就得到 $D_{x+y}$。若 $x,y\ge0$，用非负的上方近似同理可知 $D_x D_y$ 的下确界为 $xy$。例如 $0\le a-x,b-y<\varepsilon$ 时，$0\le ab-xy<\varepsilon(x+y+\varepsilon)$。故 $\langle D_xD_y\rangle=D_{xy}$。这两个运算正是题给运算，因而 $C$ 的序域结构传到 $\widetilde K$，单位与嵌入分别对应 $D_1$ 及 $a\mapsto D_a$。

最后设 $f:K\to F\subset E$ 是题给保序同构，$F$ 在 $E$ 中稠密。对每个 $x\in E$ 及 $\varepsilon>0$，取 $a_\varepsilon\in K$ 使 $|f(a_\varepsilon)-x|<f(\varepsilon)$。则 $(a_\varepsilon)$ 为柯西网，且其类不依赖选择。定义 $g(x)=[a_\varepsilon]$ 并经上面的双射视为 $\widetilde K$ 的元素。加法、乘法由误差趋零及近似最终有界得到相容。若 $x>0$，取 $f(\delta)$ 严格小于 $x/2$，则充分晚的 $a_\varepsilon>\delta$，所以 $g$ 保序。对 $x=f(a)$ 可一直取 $a_\varepsilon=a$，于是 $g\circ f$ 正是自然嵌入。

---
