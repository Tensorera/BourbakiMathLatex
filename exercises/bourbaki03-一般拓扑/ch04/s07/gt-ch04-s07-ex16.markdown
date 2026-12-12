## 题面

设 $(u_n)$ 是有限实数的一个序列，使得通项为 $u_n$ 的级数收敛但不绝对收敛。试证：存在一个置换 $\sigma$ （ $\mathbf{N}$ 的），它满足第三章，§ 5，习题 6 $a$ ) 的条件，但使通项为 $u_{\sigma - 1(n)}$ 的级数不收敛。[设 $h, k, m$ 是具有下列性质的三个整数：若 $p_1, \ldots, p_r$ 是整数 $n$ （满足 $h \leqslant n < h + m$ 且 $u_n \geqslant 0$ ），则 $u_{p_1} + \cdots + u_{p_r} > 2$ 且 $h + m < k - r$ ；此外若 $\mu, \nu$ 是使 $h + m \leqslant \mu \leqslant \nu$ 的任意整数，则 $\left|\sum_{n = \mu}^{\nu} u_n\right| \leqslant 1$ 。令 $s = m - r$ ，并用 $q_1, \ldots, q_s$ 表示这些整数 $n$ （它们满足 $h \leqslant n < h + m$ 且 $u_n < 0$ ）。考察一个置换 $\pi$ ——区间 $[h, k + s]$ （ $\mathbf{N}$ 中的）的置换——它满足：$\pi(p_i) = k - i + 1$ （对 $i \leqslant i \leqslant r$ ）， $\pi(q_j) = k + j$ （对 $i \leqslant j \leqslant s$ ）， $\pi(k + j) = h + s - j$ （对 $i \leqslant j \leqslant s$ ）， $\pi(k - i + 1) = h + s + i - 1$ （对 $i \leqslant i \leqslant r$ ），最后 $\pi(n) = n$ （对 $h + m \leqslant n \leqslant k - r$ ）；试证我们有

$$
\left| \sum_ {i = h} ^ {k} u _ {i} - \sum_ {i = h} ^ {k} u _ {\pi^ {- 1} (i)} \right| \geqslant I.
$$

## 解答

构造连续相接的有限块 $[h,k+s]$。先取足够大的 $h$，使从 $h$ 起任意有限连续段的和绝对值 $\le1$，此前的有限前缀保持不变。在一块中，选 $m$ 使初段 $[h,h+m-1]$ 中非负项总和 $>3$。这是可能的，因为正部总和无穷。按其符号将该段指标列为 $p_1<\cdots<p_r$ 和 $q_1<\cdots<q_s$，分别对应非负与负项。选 $k>h+m+r$，在此块使用排列
\[
\begin{aligned}
p_i&\mapsto k-i+1,& q_j&\mapsto k+j,\\
k-i+1&\mapsto h+s+i-1,& k+j&\mapsto h+s-j.
\end{aligned}
\]
中段 $[h+m,k-r]$ 固定，下一块从 $k+s+1$ 起。初末两段互换，中段固定，确为排列。

任意初段前缀的像在 $k$ 左右各取得一段相邻整数，二者若非空则还彼此相邻。继而加入中段前缀的像只增加一个整数区间。末段的像按 $h+m-1,h+m-2,\ldots,h$ 的次序增加，再增加至多一个区间。加上前面各完整块形成的前缀，像总是至多四个区间之并，满足第 III 章的条件。

但对逆排列，在截点 $k$ 时，原前缀与逆像前缀相比，后者恰删掉 $q_1,\ldots,q_s$，并加入 $[k+1,k+s]$。因为初段和绝对值 $\le1$ 而非负项和 $>3$，删去负项使和增加 $>2$。加入的末段和绝对值 $\le1$，故逆排列的部分和比原来大 $1$ 以上。在同一块的终点 $k+s$，逆排列与原部分和相等。块无限递推，原部分和有极限，故逆排列的部分和不收敛。

---
