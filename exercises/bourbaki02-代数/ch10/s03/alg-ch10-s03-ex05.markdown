## 题面

a) 设 $0 \to K \to P \to M \to 0$ , $0 \to K' \to P' \to M \to 0$ 为两个 A-模的正合列，其中 $P$ 与 $P'$ 是投射的。证明存在一个交换图：

$$
\begin{array}{c c c}0 \rightarrow \mathrm{K} \oplus \mathrm{P} ^ {\prime} \rightarrow \mathrm{P} \oplus \mathrm{P} ^ {\prime} \rightarrow \mathrm{M} \rightarrow 0\\\downarrow^ {v}&\downarrow^ {u}&\downarrow^ {l _ {M}}\\0 \rightarrow \mathrm{P} \oplus \mathrm{K} ^ {\prime} \rightarrow \mathrm{P} \oplus \mathrm{P} ^ {\prime} \rightarrow \mathrm{M} \rightarrow 0\end{array}
$$

其中水平行是正合的，并且 $u$ 与 $v$ 是同构（参见 II，第 183 页，习题 4）。b) 设 $n$ 为一个整数 $\geqslant 0$ , $(\mathbf{P}, p)$ 与 $(\mathbf{P}', p')$ 为 A-模 M 的两个左分解，使得 $\mathbf{P}_j = \mathbf{P}_j' = 0$ （当 $j > n$ ）且 A-模 $\mathbf{P}_i$ 与 $\mathbf{P}_i'$ 对 $0 \leqslant i \leqslant n - 1$ 是投射的。证明 A-模 $\bigoplus_{i \geqslant 0} (\mathbf{P}_{2i} \oplus \mathbf{P}_{2i+1}')$ 与 $\bigoplus_{i \geqslant 0} (\mathbf{P}_{2j}^{\prime} \oplus \mathbf{P}_{2j+1})$ 是同构的。

c) 在 $b$ ) 的假设下，证明存在两个零同调的投射复形 $\mathbf{R}$ , $\mathbf{R}'$ ，使得 $\mathbf{R}_i = \mathbf{R}_i' = 0$ （当 $i \notin [0, n]$ ），以及分解之间的一个同构 $u: \mathbf{P} \oplus \mathbf{R} \to \mathbf{P}' \oplus \mathbf{R}'$ 。

## 解答

a) 记两个满射为 $p,p'$，用投射性取 $f:P\to P'$、$g:P'\to P$ 满足 $p'f=p$、$pg=p'$。先施行 $(x,y)\mapsto(x+gy,y)$，再施行 $(z,y)\mapsto(z,y-fz)$。两步是可逆的剪切变换，合成 $u$ 满足 $p'\operatorname{pr}_2u=-p\operatorname{pr}_1$。把最终第二坐标取负，便得到交换图的 $u$，在核上限制给出 $v$。

b) 对 $n$ 归纳。$n=0$ 时两项均同构于 $M$。设 $K,K'$ 为两个零次满射的核。由 a)，$K\oplus P'_0\simeq K'\oplus P_0$。把两个分解去掉零次，分别在新零次添 $P'_0,P_0$，就得到这个共同模的长度 $n-1$ 的分解。写出对它们的归纳等式并交换两端，恰得原式（去掉零次使奇偶互换）。

c) 在 $P$ 添 $P'_0$ 的两项可缩复形，在 $P'$ 添 $P_0$ 的两项可缩复形，均置于次数 $1,0$。用 a) 在次数零以及相应的核上辨认这两个增广。剩下的高次项是同一个核的长度 $n-1$ 的分解。归纳为它们添投射可缩项，将这些项的次数整体加一，再和既得零次同构拼接。$n=0$ 时无需添加。所得 $R,R'$ 是所添两项复形的直和，具有所要求的支撑和零同调。

---
