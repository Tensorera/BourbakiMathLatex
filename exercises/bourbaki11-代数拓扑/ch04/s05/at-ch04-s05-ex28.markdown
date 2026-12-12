## 题面

设同伦 $\sigma: \mathrm{X} \times \mathbf{I} \to \mathrm{X}$ 为同痕，若对每个 $t \in \mathbf{I}$，映射 $x \mapsto \sigma(x, t)$ 是由 $\sigma$ 诱导的从 X 到自身的同胚。

**a)** 令 m 是自然整数，令 $f: X \to R^{n}$ 为连续映射。证明，存在一个同痕，其起点是 $X \times R^{n}$ 的恒等映射，终点是从 $X \times R^{n}$ 到 $X \times R^{n}$ 的映射 $(x, y) \mapsto (x, y - f(x))$。

**b)** 令 A、B 是 X 的子空间；若存在同痕 $\sigma\colon\mathbf{X}\times\mathbf{I}\to\mathbf{X}$，其起点是 X 上的恒等映射，且满足 $f(\mathbf{A}\times\{1\})=\mathbf{B}$，则称 A 与 B 同痕。

证明关系“ A 与 B 同痕”是在 X 的子空间集合（分别在 X 的闭子空间集合）上的等价关系。

**c)** 设 m、n 是自然数，A 是 $R^{m}$ 的闭子空间，B 是 $R^{n}$ 的闭子空间。假设 A 与 B 同胚。证明 $A \times \{0\}$ 和 $\{0\} \times B$ 是 $R^{m+n}$ 的同痕子空间。

## 解答

**a)** 定义 $H((x,y),t)=(x,y-tf(x))$。它联合连续，每一时刻有连续逆 $(x,y)\mapsto(x,y+tf(x))$，在 $t=0$ 是恒等而在 $t=1$ 是所求。

**b)** 恒等同痕给自反性。若 $h_t$ 从恒等出发且 $h_1(A)=B$，则 $h_{1-t}\circ h_1^{-1}$ 从恒等出发并在终点把 $B$ 送回 $A$。若另有 $k_t$ 从恒等出发且 $k_1(B)=C$，先沿 $h_t$，再沿 $k_t\circ h_1$，两段接合处一致，给从 $A$ 到 $C$ 的同痕。每一时刻是环境同胚，所以闭子空间情形也一样。

**c)** 设 $f:A\to B$ 是同胚。由 Tietze 延拓逐坐标取连续 $\widetilde f:\mathbb R^m\to\mathbb R^n$ 及 $\widetilde g:\mathbb R^n\to\mathbb R^m$，它们在 $A,B$ 上分别等于 $f,f^{-1}$。按 **a)** 的竖直剪切，从恒等同痕到 $(x,y)\mapsto(x,y+\widetilde f(x))$，把 $A\times\{0\}$ 变为图 $\{(a,f(a)):a\in A\}$。再用水平剪切 $(x,y)\mapsto(x-\widetilde g(y),y)$，把该图送到 $\{0\}\times B$。由 **b)** 合成即得。

---
