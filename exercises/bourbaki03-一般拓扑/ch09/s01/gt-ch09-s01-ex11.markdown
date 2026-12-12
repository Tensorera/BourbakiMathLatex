## 题面

¶ 设 X 是一个完全正则空间。X 中两个闭集 A, B 称为完全分离的，如果存在 X 到 [0, 1] 中的连续映射 f ，使得在 A 上 $f(x) = 0$ ，在 B 上 $f(x) = 1$ 。a) 设 $\beta X$ 是 X 的斯通–切赫紧化。证明 X 中两个闭集 A 与 B 完全分离，当且仅当它们在 $\beta X$ 中的闭包不相交[利用习题 7 a) 与 10 a)]。

b) 设 $h$ 是 $\mathbf{X}$ 到一个稠密子集 $\mathbf{X}'$ （紧空间 $\mathbf{K}$ 的）上的同胚，$\overline{h}$ 是连续映射 $\beta \mathbf{X} \to \mathbf{K}$ （它扩张 $h$ ）。假设对每对完全分离的闭子集 $\mathbf{A}, \mathbf{B}$ （属于 $\mathbf{X}$ ），$\overline{h}(\mathbf{A})$ 与 $h(\mathbf{B})$ 在 $\mathbf{K}$ 中的闭包不相交。证明 $\overline{h}$ 是 $\beta \mathbf{X}$ 到 $\mathbf{K}$ 上的一个同胚。（证明 $\overline{h}$ 是单射：若 $a, b$ 是 $\beta \mathbf{X}$ 中满足 $\overline{h}(a) = \overline{h}(b)$ 的两个不同点，考察连续映射 $f: \beta \mathbf{X} \to [\mathbf{0}, \mathbf{1}]$ ，它满足 $f(a) = 0$ 、$f(b) = 1$ ，并考察集 $X \cap \overline{f}[0, 1/3]$ 与 $X \cap \overline{f}[2/3, 1]$ 。）

## 解答

**a)** 若 $f$ 分离 $A,B$，其延拓 $\bar f:\beta X\to[0,1]$ 分别在两闭包取 $0,1$，故闭包不交。反过来，若闭包不交，在紧 Hausdorff 空间 $\beta X$ 中，应用习题 10 a) 于 $\bar B$ 和开邻域 $\beta X\setminus\bar A$，将所得函数限制于 $X$ 即得分离函数。

**b)** 延拓 $\bar h$ 的像紧且包含稠密集 $X'$，因而满射。若 $a\ne b$ 且 $\bar h(a)=\bar h(b)$，取连续 $f:\beta X\to[0,1]$ 使 $f(a)=0,f(b)=1$。令 $A=X\cap\{f\le1/3\},B=X\cap\{f\ge2/3\}$，由分段线性函数与 $f$ 的复合可知它们完全分离。稠密性给出 $a\in\bar A,b\in\bar B$，故共同像同时处于两像的闭包，矛盾。$\bar h$ 因而是紧 Hausdorff 空间间的连续双射，即同胚。

---
