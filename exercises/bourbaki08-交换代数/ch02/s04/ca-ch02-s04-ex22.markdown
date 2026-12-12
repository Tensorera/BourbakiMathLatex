## 题面

**第 22 题**

**(a)** 设 M 是一个 A-模，$(\mathbf{N}_{i})$ 是 M 的子模的一个有限族。证明 $\operatorname{Supp}\left(\mathbf{M}/\bigcap_{i}\mathbf{N}_{i}\right)=\bigcup_{i}\operatorname{Supp}(\mathbf{M}/\mathbf{N}_{i})$ （注意 $M/\bigcap_{i}N_{i}$ 同构于诸 $M/N_{i}$ 的直和的一个子模）。

**(b)** 设 $p$ 是一个素数；$\mathbf{Z}$ -模 $\mathbf{Z}$ 的支撑集不同于诸 $\mathbf{Z}$ -模 $\mathbf{Z} / p^k\mathbf{Z}$ （ $k \in \mathbf{N}$ ）的支撑集的并的闭包。

**(c)** 设 M 是诸 Z-模 $Z/p^{k}Z$ （ $k \in N$ ）的直和；证明 Supp(M) 是闭的，但不同于 V(a)，其中 a 是 M 的零化子。

**(d)** 设 $\mathbf{N}$ 是诸 $\mathbf{Z}$ -模 $\mathbf{Z} / n\mathbf{Z}$ （ $n \geqslant 1$ ）的直和；证明 $\operatorname{Supp}(\mathbf{N})$ 在 $\operatorname{Spec}(\mathbf{Z})$ 中不是闭的。

**(e)** 由 (c) 与 (d) 推出一个 A-模 M 的例子，使得：若 a 是它的零化子，则 Supp(M) 不是闭的，且其闭包不同于 V(a)。

**(f)** 证明 $\mathbf{Z}$ -模 $\prod_{k=1}^{n} (\mathbf{Z}/p^k\mathbf{Z})$ 的支撑集不同于诸因子模 $\mathbf{Z}/p^k\mathbf{Z}$ 的支撑集的并的闭包。

## 解答

**(a)** $M/\bigcap_i N_i$ 嵌入有限直和 $\bigoplus_i M/N_i$，故其支撑包含于右边之并。反之它满射到每个 $M/N_i$，故其支撑包含该并。这两步均由局部化正合性成立。

**(b)** $\operatorname{Supp}\mathbb Z=\operatorname{Spec}\mathbb Z$，而对每个 $k\ge1$，$\mathbb Z/p^k$ 的支撑是闭点 $(p)$，其并的闭包仍只是这一点。

**(c)** 局部化与直和交换，故 $M=\bigoplus_{k\ge1}\mathbb Z/p^k$ 的支撑仍为闭集 $\{(p)\}$。然而 $\operatorname{Ann}M=\bigcap_{k\ge1}(p^k)=0$，相应的 $V(0)$ 是全谱。

**(d)** $N=\bigoplus_{n\ge1}\mathbb Z/n$ 是挠模，故其在 $(0)$ 处局部化为零；而每个 $(q)$ 处有非零的 $\mathbb Z/q$ 分量。支撑正是所有极大理想，交为零，所以其闭包为全谱，严格更大。

**(e)** 取 $A=\mathbb Z\times\mathbb Z$，让 $E=M\oplus N$ 的两项分别由两个坐标作用，其中 $M,N$ 如 (c)、(d)。两项的零化子均为零（后一项因含所有素数阶分量），故 $\operatorname{Ann}_A E=0$。谱是两个 $\operatorname{Spec}\mathbb Z$ 的不交并，支撑在第一项上只含 $(p)$，在第二项上由所有极大理想组成。所以支撑不闭，而闭包在第一项仍只包含 $(p)$，故不同于 $V(0)$。

**(f)** 若题面的积确实止于有限的 $n$，结论不成立：有限积即有限直和，支撑等于闭集 $\{(p)\}$。若改作无穷积 $\prod_{k\ge1}\mathbb Z/p^k$，其中的元 $(1\bmod p^k)_k$ 无有限阶，故在 $(0)$ 处的局部化非零。因此无穷积的支撑包含 $(0)$，与各因子支撑并的闭包 $\{(p)\}$ 不同。

---
