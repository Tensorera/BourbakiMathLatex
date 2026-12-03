## 题面

设 G 为一个群，使得其导群 $D = D(G)$ 包含在 G 的中心 C 中。

(a) 证明映射 $(x,y)\mapsto (x,y)$ 诱导一个映射

$$
\phi \colon (\mathbf {G} / \mathbf {C}) \times (\mathbf {G} / \mathbf {C}) \rightarrow \mathbf {D}
$$

使得，将这些群写成加法群：

$$
\begin{array}{l l} \phi (\alpha + \beta , \gamma) = \phi (\alpha , \gamma) + \phi (\beta , \gamma) & \quad \phi (\alpha , \beta) = - \phi (\beta , \alpha) \\ \phi (\alpha , \beta + \gamma) = \phi (\alpha , \beta) + \phi (\alpha , \gamma) & \quad \phi (\alpha , \alpha) = 0 \end{array}
$$

对所有 $\alpha, \beta, \gamma \in \mathbf{G} / \mathbf{C}$ 成立。

(b) 证明：对每个整数 n，

$$
(y x) ^ {n} = y ^ {n} x ^ {n} (x, y) ^ {n (n - 1) / 2}
$$

对于 $x, y \in \mathbf{G}$ 成立。由此推出，若 $n$ 为奇数且 $d^n = 1$ 对所有 $d \in \mathbf{D}$ 成立，则映射 $x \mapsto x^n$ 诱导一个同态 $\theta: \mathbf{G} / \mathbf{D} \to \mathbf{C}$。

## 解答

采用正文约定 $[x,y]=x^{-1}y^{-1}xy$，于是 $xy=yx[x,y]$。

**(a)** 因每个换位子在中心内，对于任意 $x,y,z$，比较将 $xy$ 与 $z$ 对换的结果，得 $[xy,z]=[x,z][y,z]$。具体地，$(xy)z=xzy[y,z]=zxy[x,z][y,z]$。同理 $x(yz)=yzx[x,y][x,z]$，故 $[x,yz]=[x,y][x,z]$。又 $[x,x]=e$ 且 $[y,x]=[x,y]^{-1}$。加入任一中心元素为一个因子的乘数不改变换位子，故它下降到以 $G/C$ 为两个自变量的映射。因 $G/C$ 和 $D$ 都交换，用加法书写正给出题中四式。

**(b)** 记 $c=[x,y]$。由 (a) 得 $x^ny=yx^nc^n$ 对所有整数 $n$ 成立。于是若 $(yx)^n=y^nx^nc^{n(n-1)/2}$ 成立，两边右乘 $yx$ 给出

$$
(yx)^{n+1}=y^{n+1}x^{n+1}c^{n(n-1)/2+n}.
$$

这一步也可倒推，故从 $n=0$ 出发得到所有正负整数的公式。若 $n$ 奇且每个 $d\in D$ 有 $d^n=e$，则 $n$ 整除 $n(n-1)/2$，所以乘积的 $n$ 次方是两个 $n$ 次方之积。又 $[x^n,y]=[x,y]^n=e$，故所有 $x^n$ 都在 $C$。因此幂映射是 $G\to C$ 的同态，且消去 $D$，遂诱导 $G/D\to C$ 的同态 $\theta$。

---
