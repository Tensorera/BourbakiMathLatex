## 题面

¶ 设 $\Gamma$ 是 $r$ -重传递的置换群，作用于集合 $\mathbf{E}$（具有 $n$ 个元素）上；对于不同于恒等置换的置换 $\sigma \in \Gamma$，设 $n - s$ 为 $\mathbf{E}$ 中在 $\sigma$ 下不变的元素的个数。若 $s > r$，证明存在一个置换 $\tau \in \Gamma$ 使得 $\sigma^{-1}\tau \sigma \tau^{-1}$ 不同于恒等置换，且它在 $\mathbf{E}$ 中保持不变的元素的个数 $\geqslant n - 2(s - r + 1)$（利用 $\sigma$ 分解为其分支轮换）。如果 $s = r$，类似地证明存在 $\tau \in \Gamma$ 使得 $\sigma^{-1}\tau \sigma \tau^{-1}$ 是一个 3 阶轮换。由此推出，如果 $r \geqslant 3$ 且 $\Gamma$ 不包含交错群 $\mathfrak{A}_n$，则 $s \geqslant 2r - 2$ 对 $\Gamma$ 中每一个置换成立（利用习题 10）。最后得出结论：如果 $\Gamma$ 不等于 $\mathfrak{A}_n$ 或 $\mathfrak{S}_n$，则 $r \leqslant n/3 + 1$。

## 解答

先说明范围。若 $r=1$，第一断言一般不成立。三阶循环群在自身上的正则作用恰为一重传递，其非恒等元移动三个点，但交换子都为恒等。下面证明所需的 $r\geqslant2$ 的断言。

设 $S$ 是 $\sigma$ 的支集，$|S|=s$，并记 $\sigma'=\tau\sigma\tau^{-1}$。交换子 $\sigma^{-1}\sigma'$ 移动的点恰是 $\sigma'$ 与 $\sigma$ 取值不同的点。设 $\sigma,\sigma'$ 在 $S\cap\tau S$ 的至少 $q$ 个点取值相同，则该交换子至多移动

$$
2s-|S\cap\tau S|-q
$$

个点。特别地，若 $\tau$ 逐点固定 $J\subseteq S$，每条两端均在 $J$ 的箭头 $a\mapsto\sigma(a)$ 都贡献一个这样的相同取值。

设 $s>r$。沿 $\sigma$ 的不相交轮换选 $r-1$ 个点，逐个取整轮换，最后若还需取点则在下一轮换中取一段连续的点。记选出的集合为 $J$。

- 若取了严格短于最后一个轮换的一段，则 $J$ 内至少有 $r-2$ 条箭头。可取 $a\in J$ 使 $u=\sigma(a)\in S\setminus J$，并取 $v\in S\setminus(J\cup\{u\})$。由 $r$ 重传递性，可选 $\tau$ 逐点固定 $J$ 且 $\tau(u)=v$。这时 $\sigma'(a)=v\ne\sigma(a)$，且 $J\cup\{v\}\subseteq S\cap\tau S$。因此交换子非恒等，移动点数至多为 $2s-r-(r-2)=2(s-r+1)$。
- 若 $J$ 由整轮换组成，且 $S\ne E$，取 $u\in S\setminus J$ 和 $v\in E\setminus S$，令 $\tau$ 逐点固定 $J$ 并把 $u$ 送到 $v$。此时 $\sigma'$ 移动 $v$，而 $\sigma$ 固定 $v$，故两者不同。由于 $J$ 内有 $r-1$ 条箭头且 $J\subseteq S\cap\tau S$，同样得到所求界。
- 若 $J$ 由整轮换组成且 $S=E$，从 $J$ 的一个轮换中删去一点 $u$，从 $S\setminus J$ 的一个轮换中加入一点 $b$，得到 $J'$。$J'$ 内还有至少 $r-3$ 条箭头。$u$ 在原轮换中的前驱 $a$ 仍在 $J'$，而 $v=\sigma(b)$ 不在 $J'$ 且不同于 $u$。令 $\tau$ 逐点固定 $J'$，并把 $u$ 送到 $v$。则 $\sigma'(a)=v\ne u$。现在 $S\cap\tau S=E$，其基数 $s\geqslant r+1$，故交换子移动的点数至多为 $2s-(r+1)-(r-3)=2(s-r+1)$。

当 $s=r$ 时，选 $u\in S$ 和 $v\notin S$，令 $\tau$ 逐点固定 $S\setminus\{u\}$ 并把 $u$ 送到 $v$。这也是 $r$ 重传递性所允许的。写 $a=\sigma^{-1}(u)$、$b=\sigma(u)$，其中 $a,b\in S\setminus\{u\}$。$\sigma'$ 将该轮换中的 $u$ 换成 $v$，所以在 $a,v,u$ 处的像依次为 $v,b,u$，其余各点与 $\sigma$ 的像相同。故 $\sigma^{-1}\sigma'=(a\,v\,u)$。同一论证也适用于 $s<r$，因为 $r$ 重传递性蕴含 $s$ 重传递性。

若 $r\geqslant3$，一个三轮换在 $\Gamma$ 中的各共轭元包含所有三轮换，由第 12 题 (a) 可生成 $\mathfrak A_n$。因此若 $\Gamma$ 不包含 $\mathfrak A_n$，所有非恒等元的支集都大于 $r$。取支集最小的非恒等元，其支集大小记为 $s_0$。上面的交换子仍属于 $\Gamma$，故 $s_0\leqslant2(s_0-r+1)$，从而 $s_0\geqslant2r-2$。于是每个非恒等元都满足该下界。

若 $\Gamma$ 既非 $\mathfrak A_n$ 又非 $\mathfrak S_n$，则它不包含 $\mathfrak A_n$，因为后者指数为 $2$。$r$ 重传递性使 $r-1$ 个点的逐点稳定子在其余 $n-r+1$ 个点上传递。由定义 $r<n$，故这个稳定子有非恒等元，其支集至多为 $n-r+1$。当 $r\geqslant3$，结合下界得 $2r-2\leqslant n-r+1$，即 $r\leqslant n/3+1$。当 $r\leqslant2$，该式也成立，对 $r=2$ 只需用 $n\geqslant3$。

---
