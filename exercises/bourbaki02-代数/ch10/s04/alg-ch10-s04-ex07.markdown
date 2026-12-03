## 题面

设 C 是右 A-模的复形，M 是左 A-模。C 与 M 的挠积是分次 k-模 $\mathcal{T}or^{\mathbf{A}}(\mathbf{C},\mathbf{M})=\mathrm{H}(\mathbf{C}\otimes_{\mathbf{A}}\mathbf{L}(\mathbf{M}))$ 如果 $f:C\to C'$ 是一个复形的态射且 $g:M\to M'$ 一个A-模的同态，我们记 $\mathcal{T}or^{\mathbf{A}}(f,g)=\mathrm{H}(f\otimes\mathbf{L}(g))$ 。 a) 如果 $f:C\to C'$ 是一个拟同构， $\mathcal{T}or^{\mathbf{A}}(f,1)$ 是一个同构；如果C是平坦的且在右边有界，则分次k-模 $\mathcal{T}or^{\mathbf{A}}(\mathbf{C},\mathbf{M})$ 同构于 $\mathrm{H}(\mathbf{C}\otimes_{\mathbf{A}}\mathbf{M})$ 。

b) 若 $0 \to C' \to C \to C'' \to 0$ 是右A-模复形的一个正合序列，且若M是一个A-模，证明存在一个正合序列

$$
\dots \rightarrow \mathcal {T} o r _ {n} ^ {\mathrm{A}} (\mathrm{C} ^ {\prime}, \mathrm{M}) \rightarrow \mathcal {T} o r _ {n} ^ {\mathrm{A}} (\mathrm{C}, \mathrm{M}) \rightarrow \mathcal {T} o r _ {n} ^ {\mathrm{A}} (\mathrm{C} ^ {\prime \prime}, \mathrm{M}) \rightarrow \mathcal {T} o r _ {n - 1} ^ {\mathrm{A}} (\mathrm{C} ^ {\prime}, \mathrm{M}) \rightarrow \dots .
$$

若 $0 \to M' \xrightarrow{i} M \xrightarrow{p} M'' \to 0$ 是A-模的一个正合序列，证明存在一个正合序列：

$$
\dots \rightarrow \mathcal {T} o r _ {n} ^ {\mathrm{A}} (\mathrm{C}, \mathrm{M} ^ {\prime}) \rightarrow \mathcal {T} o r _ {n} ^ {\mathrm{A}} (\mathrm{C}, \mathrm{M}) \rightarrow \mathcal {T} o r _ {n} ^ {\mathrm{A}} (\mathrm{C}, \mathrm{M} ^ {\prime \prime}) \rightarrow \mathcal {T} o r _ {n - 1} ^ {\mathrm{A}} (\mathrm{C}, \mathrm{M} ^ {\prime}) \rightarrow \dots .
$$

（注意存在一个从L(M'')到L(i)的锥的同伦映射）。

c) 证明存在一个谱序列 'E（X，第175–177页，习题14–17）收敛到 $\mathcal{T}or^{\mathrm{A}}(\mathrm{C},\mathrm{M})$ ，使得 $E_{pq}^{2} = \mathrm{Tor}_{p}^{\mathrm{A}}(\mathrm{H}_{q}(\mathrm{C}),\mathrm{M})$ 此外，若复形 C 右有界，证明存在一个谱序列 E 收敛到 $\mathcal{T}or^{\mathrm{A}}(\mathrm{C},\mathrm{M})$ ，使得 $E_{pq}^{2} = H_{p}(\mathrm{Tor}_{q}^{\mathrm{A}}(\mathrm{C},\mathrm{M}))$ （考虑双复形 $\mathrm{C}\otimes_{\mathrm{A}}\mathrm{L}(\mathrm{M})$ ）。

## 解答

**(a)** 记 $L=L(M)$ 为从零次开始的投射分解。若 $D$ 无同调，按 $L$ 的次数截取 $D\otimes L$ 的有限过滤段，其各次商为移位后的 $D\otimes L_p$，皆无同调。使用长正合列和滤过直极限的正合性，$D\otimes L$ 也无同调。取 $D=\operatorname{Cone}(f)$ 即得所求同构。同一论证说明右有界平坦复形 $C$ 张量任何无同调复形仍无同调，故 $C\otimes L\to C\otimes M$ 是拟同构。

**(b)** 对复形的短正合列，逐项与平坦模 $L_p$ 张量并取直和，仍短正合，对应的同调长列即第一条。对模的短正合列，马蹄引理给出逐项分裂的三个投射分解的短正合列。张量 $C$ 后仍短正合，得到第二条。分解间的比较映射在同伦意义下唯一，张量保持同伦，故所得同调映射就是题设的映射。

**(c)** 取双复形 $C_q\otimes_A L_p$。先对 $q$ 取同调，由 $L_p$ 平坦，第一页为 $H_q(C)\otimes_A L_p$；再对 $p$ 取同调，得到 $\operatorname{Tor}_p^A(H_q(C),M)$。按 $p$ 由小到大过滤全复形，此过滤在 $p<0$ 为零，并且每个链只有有限个分量。固定过滤次数的外出微分在充分大的页消失；稳定循环由真实循环表示，边界的并由有限支撑的边界见证。因此无穷页是全同调的过滤次商，过滤穷尽且在低端为零，满足题引的收敛条件。若 $C_q=0$ 对所有充分低的 $q$ 成立，交换方向先对 $p$ 取同调便给出 $\operatorname{Tor}_p^A(C_q,M)$，再对 $q$ 取同调给出题列第二页（将两个下标互换）。各全次数只有有限条非零对角分量，两种过滤均收敛。

---
