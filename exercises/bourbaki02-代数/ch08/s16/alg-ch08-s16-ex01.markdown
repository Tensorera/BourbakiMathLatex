## 题面

设 G 是一个群，Z[G] 是 G 在 Z 上的代数；我们把 G 与 Z[G] 的典范基等同起来。设 M 是一个 Z[G]-模，也就是说，一个赋予 G 的作用（保持其群结构的）的交换群。对任何整数 $n \geqslant 0$，用 $C^{n}(G, M)$ 表示从 $G^{n}$ 到 M 的映射所成的群；令 $C^{n}(G, M) = 0$（对 n &lt; 0）。用下面的公式定义一个同态 $d^{n}: C^{n}(G, M) \to C^{n+1}(G, M)$：

$$
\begin{array}{c} (d ^ {n} c) (g _ {0}, \ldots , g _ {n}) = g _ {0}   c (g _ {1}, \ldots , g _ {n}) + \sum_ {i = 0} ^ {n - 1} (- 1) ^ {i + 1} c (g _ {0}, \ldots , g _ {i} g _ {i + 1}, \ldots , g _ {n}) \\ \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad + (- 1) ^ {n + 1} c (g _ {0}, \ldots , g _ {n - 1})  . \end{array}
$$

对任何整数 $n$，令 $Z^n(\mathrm{G},\mathrm{M}) = \operatorname{Ker} d^n$ 与 $B^n(\mathrm{G},\mathrm{M}) = \operatorname{Im} d^n$。

a) 证明 $\mathrm{B}^n (\mathrm{G},\mathrm{M})$ 包含于 $\mathbf{Z}^n (\mathbf{G},\mathbf{M})$。

令 $\mathrm{H}^{n}(\mathrm{G},\mathrm{M})=\mathrm{Z}^{n}(\mathrm{G},\mathrm{M})/\mathrm{B}^{n}(\mathrm{G},\mathrm{M})$。群 $\mathrm{H}^{0}(\mathrm{G},\mathrm{M})$ 是 M 中被 G 的作用固定的元素所成之集。群 $\mathrm{Z}^{1}(\mathrm{G},\mathrm{M})$ 是映射 $f:\mathrm{G}\to\mathrm{M}$ 所成的群，其中 f 满足 $f(gg')=f(g)+gf(g')$，而 $\mathrm{B}^{1}(\mathrm{G},\mathrm{M})$ 是如下映射 f 所成的子群：存在 $m\in M$ 使得 $f(g)=gm-m$（参看 I, §6, 第 148 页，习题 7）。

b) 设 N 是一个 Z[G]-模，并设 $u : M \to N$ 是一个 Z[G]-线性映射。对每个整数 n，映射 $c \mapsto u \circ c$ 是从 $C^{n}(G, M)$ 到 $C^{n}(G, N)$ 的同态，它把 $Z^{n}(G, M)$ 映入 $Z^{n}(G, N)$，把 $B^{n}(G, M)$ 映入 $B^{n}(G, N)$，从而诱导一个从 $H^{n}(G, M)$ 到 $H^{n}(G, N)$ 的同态，我们把它记作 $H^{n}(G, u)$ 或简记作 $H^{n}(u)$。若 $v : N \to P$ 是 Z[G]-模的一个同态，则我们有 $H^{n}(v \circ u) = H^{n}(v) \circ H^{n}(u)$。

c) 设 $0 \to M' \xrightarrow{\iota} M \xrightarrow{\pi} M'' \to 0$ 是 Z[G]-模的一个正合列。设 n 是一个整数，并设 $x''$ 是 $\mathrm{H}^{n}(\mathrm{G},\mathrm{M}'')$ 的一个元素，即元素 $c'' \in Z^{n}(\mathrm{G},\mathrm{M}'')$ 的类。设 $c \in \mathrm{C}^{n}(\mathrm{G},\mathrm{M})$ 满足 $\pi \circ c = c''$。证明存在一个元素 $c' \in \mathrm{Z}^{n+1}(\mathrm{G},\mathrm{M}')$ 使得 $\iota \circ c' = d^{n}(c)$，并且 $c'$ 在 $\mathrm{H}^{n+1}(\mathrm{G},\mathrm{M}')$ 中的类只依赖于 $x''$；我们把该类记作 $\partial^{n}(x'')$。映射 $\partial^{n}: \mathrm{H}^{n}(\mathrm{G},\mathrm{M}'') \to \mathrm{H}^{n+1}(\mathrm{G},\mathrm{M}')$ 是一个同态（“连接同态”）。证明序列

$$
\dots \longrightarrow \mathrm{H} ^ {n} (\mathrm{G}, \mathrm{M} ^ {\prime}) \stackrel {{\mathrm{H} ^ {n} (\iota)}} {{\longrightarrow}} \mathrm{H} ^ {n} (\mathrm{G}, \mathrm{M}) \stackrel {{\mathrm{H} ^ {n} (\pi)}} {{\longrightarrow}} \mathrm{H} ^ {n} (\mathrm{G}, \mathrm{M} ^ {\prime \prime}) \stackrel {{\partial^ {n}}} {{\longrightarrow}} \mathrm{H} ^ {n + 1} (\mathrm{G}, \mathrm{M} ^ {\prime}) \longrightarrow \dots
$$

是正合的。

## 解答

题面的边界应为 $B^n=\operatorname{Im}d^{n-1}$，因为 $\operatorname{Im}d^n\subset C^{n+1}$。

a) 将非齐次上链 $c$ 写成左等变的齐次上链
$$
F(x_0,\ldots,x_n)=x_0c(x_0^{-1}x_1,\ldots,x_{n-1}^{-1}x_n).
$$
在 $(1,g_1,g_1g_2,\ldots,g_1\cdots g_n)$ 上求值即反变换。此时 $d$ 变成对各坐标删除的交替求和，连续删除两坐标的两种次序给出相反符号，故 $d^2=0$。在 $n=0$，$(d^0m)(g)=gm-m$；在 $n=1$，$(d^1f)(g,h)=gf(h)-f(gh)+f(g)$，得题述描述。

b) $u$ 与作用及求和交换，所以 $u\circ d(c)=d(u\circ c)$。于是保闭链和边界，合成相容性在上链上已成立。

c) 对闭链 $c''$ 逐点选提升 $c$。因 $\pi(dc)=0$，唯一有 $dc=\iota c'$；由单射和 $d^2=0$ 得 $dc'=0$。若提升差 $\iota b'$，则 $c'$ 差 $db'$；若闭链代表改动 $db''$，将 $c$ 加上某提升的微分，$dc$ 不变。提升可以相加，故连接同态。若闭链 $c$ 的商像为 $db''$，减去合适的 $db$ 使其落在 $\iota$ 的像内；若 $\partial[c'']=0$，可从 $c$ 减去 $\iota b'$ 使提升闭；若 $\iota[c']=0$，写 $\iota c'=dc$，则 $\pi c$ 闭且连接像为 $[c']$。相邻箭头的复合均为零，因而长列正合。

---
