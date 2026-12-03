## 题面

设 A 是一个环，L 是一个 A-模，且 K 是复形 $\mathbf{S}(\mathbf{L})\otimes_{\mathbf{A}}\symbf{\Lambda}(\mathbf{L})$ （X，第 151 页，例 1）。

a) 证明存在 K 的一个 A-线性自同态 s，分次的且次数为零，使得

$$
d s (x) + s d (x) = (p + q) x
$$

对于所有整数 $p, q \geqslant 0$ 以及每个 $x \in \mathbf{S}^p L \otimes_{\mathbf{A}} \Lambda^q L$ .

b) 假设 A 是一个 Q-代数。证明 K 定义了 A-模 A 的一个分解。

## 解答

**(a)** 把 $L$ 在对称因子和外代数因子里的像分别记为 $x_{\mathrm{s}}$ 和 $x_{\wedge}$。定义奇导子 $s$ 使 $s(x_{\mathrm{s}})=x_{\wedge}$、$s(x_{\wedge})=0$，并用外次数的奇偶性写乘积法则。它确实下降到 $K$：对称生成元的交换关系导出的项成对消去；对混合关系 $x_{\mathrm{s}}y_\wedge=y_\wedge x_{\mathrm{s}}$，导出的关系是 $x_\wedge y_\wedge+y_\wedge x_\wedge=0$；对外生成元的关系，两边导数均为零。$s$ 的双次数为 $(-1,1)$，故保持总次数 $p+q$，在链次数上升一次。

原微分 $d$ 是奇导子，满足 $d(x_{\wedge})=x_{\mathrm{s}}$、$d(x_{\mathrm{s}})=0$。因此 $ds+sd$ 为偶导子，且在两类生成元上均为恒等。对由 $p+q$ 个生成元组成的乘积应用普通导子法则，即得 $(ds+sd)(x)=(p+q)x$。

**(b)** 总次数为 $N>0$ 的子复形上，以 $s/N$ 为收缩同伦。总次数为零的子复形是集中在链次数零的 $A$。所以增广 $K\to A$ 给出分解，且作为 $A$-复形有分裂同伦。

---
