## 题面

证明：$f$ 若是拓扑域 $\mathbf{C}$ 到 $\mathbf{C}$ 的一个子域上的连续同态（必然是单射），则它或是恒等自同构，或是自同构 $z \to \overline{z}$ 。 [注意必须 $f(x) = x$ 对一切 $x \in \mathbf{Q}$ 成立，并由此推出 $f(x) = x$ 对一切 $x \in \mathbf{R}$ 成立。]证明存在无穷多个 $\mathbf{C}$ 到 $\mathbf{C}$ 的异于 $\mathbf{C}$ 本身的子域上的不连续同构。

## 解答

若 $f$ 连续，域同态固定 $\mathbf Q$，故由稠密性和连续性固定 $\mathbf R$。又 $f(i)^2=-1$，于是 $f(i)=\pm i$。按 $x+iy$ 分解可知它是恒等或共轭。

反过来，取 $\mathbf C/\mathbf Q$ 的一个超越基 $T$，其中有无穷多个不同元素 $t_1,t_2,\ldots$，因为有限或可数个生成元的代数闭包仍可数，而 $\mathbf C$ 不可数。令 $T_j=T\setminus\{t_1,\ldots,t_j\}$（$j\ge1$），用将该序列整体后移 $j$ 位、固定其余元素来建立 $T\to T_j$ 的双射，进而建立 $\mathbf Q(T)\simeq\mathbf Q(T_j)$。取 $\mathbf C$ 中在 $\mathbf Q(T_j)$ 上代数的相对代数闭包 $F_j$。由代数闭包的延拓定理，该同构扩展为 $\mathbf C\simeq F_j$。各 $F_j$ 是两两不同的真子域，因为每个被删的基元素在剩余基的有理函数域上超越。所得嵌入因像为真子域，按第一段都不连续。

---
