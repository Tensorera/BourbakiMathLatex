## 题面

¶ (a) 设 G 是一个阶为 mn 的有限群，且存在 G 的一个正规子群 H，H 是 m 阶循环群，商群 G/H 是 n 阶循环群。证明 G 可由两个元素 a, b 生成，使得 $a^{m} = e$，$b^{n} = a^{r}$，$bab^{-1} = a^{s}$，其中 r 和 s 是两个整数，使得 $r(s - 1)$ 和 $s^{n} - 1$ 是 m 的倍数（取 a 为生成 H 的元素，b 为生成 G/H 的陪集中的一个元素；将元素 $b^{h}a^{k}b^{-h}$ 表示为 a 的幂，并特别应用于 h = n, k = 1 和 h = 1, k = r 的情形）。

(b) \*反之，设 G(m, n, r, s) 是由如下表现定义的群

$$
\langle a, b; a ^ {m} = e, b ^ {n} = a ^ {r}, b a b ^ {- 1} = a ^ {s} \rangle ,
$$

（其中 $m$ 和 $n$ 是两个整数 $\geqslant 0$，而 $r$ 和 $s$ 是任意整数（参见 § 7，第 6 号）；证明，如果 $m, r(s - 1)$ 和 $s^n - 1$ 并非全为零，则 $G(m, n, r, s)$ 是一个有限群，其阶为 $qn$，其中 $q$ 是 $m, |r(s - 1)|$ 和 $|s^n - 1|$ 的最大公约数；在这个群中，由 $a$ 生成的子群 H 是一个 $q$ 阶正规子群，且 G/H 是一个 $n$ 阶循环群（证明 $G(m, n, r, s)$ 的每个元素都可以写成 $a^x b^y$ 的形式，其中 $x$ 和 $y$ 是两个整数，使得 $0 \leqslant x \leqslant q - 1$，$0 \leqslant y \leqslant n - 1$，且 $G(m, n, r, s)$ 同构于由满足上述条件的整数有序对 $(x, y)$ 组成的群，其合成律为

$$
(x, y). (x ^ {\prime}, y ^ {\prime}) = \left\{ \begin{array}{l l} (x + x ^ {\prime} s ^ {y}, y + y ^ {\prime}) & \text { if } y + y ^ {\prime} \leqslant n - 1 \\ (x + x ^ {\prime} s ^ {y} + r, y + y ^ {\prime} - n) & \text { if } y + y ^ {\prime} \geqslant n \end{array} \right.
$$

右端的第一坐标是模 $q$ 的和。考察 $m = r(s - 1) = s^n - 1 = 0$ 的情形。

群 G(n, 2, 0, -1) 称为 2n 阶二面体群，记作 $\mathbf{D}_{n}$；群 G(4, 2, 2, -1) 是一个 8 阶群，称为四元数群，记作 $\mathfrak{Q}$。证明在 $\mathfrak{Q}$ 中每个子群都是正规的，并且异于 $\{e\}$ 的诸子群之交是一个异于 $\{e\}$ 的子群。证明 $\mathbf{D}_{4}$ 不同构于 $\mathfrak{Q}.$ \*

## 解答

**(a)** 取 $a$ 生成 $H$，取 $b$ 的像生成 $G/H$，则任意 $g\in G$ 可写为 $a^ib^j$。有 $a^m=e$、$b^n=a^r$，且因 $H$ 正规，存在 $s$ 使 $bab^{-1}=a^s$。归纳得 $b^ja^kb^{-j}=a^{ks^j}$ 对 $j\geqslant0$ 成立。取 $j=n,k=1$，因 $b^n=a^r$ 可得 $a^{s^n}=a$。又 $b$ 与 $b^n=a^r$ 交换，故 $a^{rs}=a^r$。于是 $m$ 整除 $s^n-1$ 和 $r(s-1)$。

**(b)** 有限阶结论须假定 $n>0$。先在此前提下证明。由给定关系重复 (a) 的等式得到 $a^{r(s-1)}=a^{s^n-1}=e$，故 $a^q=e$，其中 $q=\gcd(m,|r(s-1)|,|s^n-1|)$。$q=0$ 时，$a^q=e$ 是空条件。令 $A=\mathbf Z/q\mathbf Z$，其中 $q=0$ 表示 $\mathbf Z$，令乘以 $s$ 的自同构为 $\psi$。若 $q>0$，因 $s^n\equiv1\pmod q$，乘以 $s$ 可逆。若 $q=0$，则 $s^n=1$，同样可逆。在两种情形，$\psi^n=1$ 且 $\psi(r)=r$。

在 $A\rtimes_\psi\mathbf Z$ 中，$(-r,n)$ 中心化全群，故可取其生成子群的商。记此商为 $L$。$(1,0)$ 和 $(0,1)$ 的像分别满足 $a^m=e$、$b^n=a^r$、$bab^{-1}=a^s$，因而给出满同态 $G(m,n,r,s)\to L$。反过来，$(x,y)\mapsto a^xb^y$ 是 $A\rtimes_\psi\mathbf Z$ 到表现群的同态，因为 $a^q=e$，且 $b$ 在 $\langle a\rangle$ 上的共轭与 $\psi$ 相容。它消去 $(-r,n)$，诱导的同态与前一个满同态在生成元上互逆。因此 $G(m,n,r,s)\simeq L$。

每个商元素唯一可用 $0\leqslant y<n$ 的 $(x,y)$ 表示，其中若 $q>0$，还取 $0\leqslant x<q$。这是因为乘以 $(-r,n)$ 的幂会把第二坐标改变 $n$ 的相应倍数。两个这样的代表元相乘，先得 $(x+s^yx',y+y')$。若 $y+y'\geqslant n$，乘以 $(r,-n)$ 可把第二坐标减去 $n$，第一坐标加 $r$，因为 $\psi(r)=r$。这就是题中的合成律。$q>0$ 时群阶为 $qn$，$\langle a\rangle$ 的阶为 $q$，正规且商为 $n$ 阶循环群。

当 $n>0$ 且 $m=r(s-1)=s^n-1=0$，上述模型给出无限群。若 $s=1$，则群是 $\mathbf Z^2$ 除以向量 $(-r,n)$ 生成的子群。把此向量除以 $d=\gcd(n,|r|)$ 得原始整向量，可用裴蜀等式将其扩充为 $\mathbf Z^2$ 的一组基，因此群同构于 $\mathbf Z\times\mathbf Z/d\mathbf Z$。其余情形为 $s=-1$、$n$ 偶且 $r=0$，群是 $\mathbf Z\rtimes(\mathbf Z/n\mathbf Z)$，商循环群的生成元以取负作用于 $\mathbf Z$。

若 $n=0$，只需将 $b^n=a^r$ 读成 $a^r=e$；把 $a$ 送到 $0$、把 $b$ 送到 $1$ 给出到 $\mathbf Z$ 的满同态，所以群总是无限。更具体地，令 $d=\gcd(m,|r|)$。若 $d>0$，$\operatorname{ord}(a)$ 整除 $d$ 且与 $s$ 互素，因为 $a$ 与 $a^s$ 共轭。令 $d_0$ 为 $d$ 的最大与 $s$ 互素的因子，则表现等价于 $\langle a,b\mid a^{d_0}=e,\ bab^{-1}=a^s\rangle$，这是 $\mathbf Z/d_0\mathbf Z\rtimes\mathbf Z$，后一因子作用为乘 $s$。若 $d=0,s=0$，关系迫使 $a=e$，故群为 $\mathbf Z$。若 $d=0,s\ne0$，则群为 $\mathbf Z[1/s]\rtimes\mathbf Z$，后一因子仍作用为乘 $s$。为见最后的同构，把 $a,b$ 分别送到 $(1,0),(0,1)$。反向把 $k/s^i$ 送到 $b^{-i}a^kb^i$，关系 $b a^k b^{-1}=a^{sk}$ 保证此定义不依赖分母选取且保持加法。连同 $1\in\mathbf Z$ 送到 $b$，得到互逆同态。

在 $\mathfrak Q=G(4,2,2,-1)$ 中，$a$ 的阶为 $4$，而 $(a^ib)^2=a^2$。因此 $a^2$ 是唯一的二阶元素，且位于中心，其他非单位元的阶都是 $4$。每个非平凡子群都包含 $\langle a^2\rangle$，故这些子群的交就是这个二阶子群。任一四阶子群指数为 $2$ 而正规，唯一的二阶子群也正规，故每个子群都正规。在 $\mathbf D_4=G(4,2,0,-1)$ 中，$a^2$ 与 $b$ 是两个不同的二阶元素，故 $\mathbf D_4$ 与 $\mathfrak Q$ 不同构。

---
