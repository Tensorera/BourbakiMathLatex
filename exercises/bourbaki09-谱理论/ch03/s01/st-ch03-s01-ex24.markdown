## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 E 是一个实或复的巴拿赫空间，$u \in \mathcal{L}(\mathrm{E})$ 。假设序列 $(u^{n})_{n \in \mathbf{N}}$ 有界，且 u 从 E 到赋有弱拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$ 的 E 是紧的。对每个整数 $N \geqslant 1$，我们令

$$
v _ {\mathrm{N}} = \frac {1}{\mathrm{N}} (1 _ {\mathrm{E}} + u + \dots + u ^ {\mathrm{N-1}}) \in \mathcal {L} (\mathrm{E}).
$$

**a)** 设 F 是 $1_{\mathrm{E}} - u$ 的像的闭包。对每个 $x \in \mathrm{F}$ ，我们有 $v_{\mathrm{N}}(x) \to 0$（在 E 中，当 $\mathrm{N} \to +\infty$ 时）。

**b)** 设 $x \in E$ 。序列 $(v_{\mathrm{N}}(x))$ 收敛到一个元素 $y \in E$，使得 $u(y) = y$ 。（存在 $(v_{\mathrm{N}}(x))$ 的一个子序列，它弱收敛到 $y \in E$ ；利用哈恩–巴拿赫定理证明 $x - y \in F$ 。）

**c)** 映射 $w \colon \mathrm{E} \to \mathrm{E}$ 满足 $w(x)$ 是上一问题给出的元素 $y$，它是一个连续投影，其像是 $u$ 的对应于特征值 1 的特征空间。

$d)$ 设 $z \in \mathbf{C}$ 满足 $|z| = 1$ 。由下式定义的 $\mathcal{L}(\mathrm{E})$ 中的序列

$$
v _ {z, \mathrm{N}} = \frac {1}{\mathrm{N}} (1 _ {\mathrm{E}} + z ^ {- 1} u \dots + z ^ {- (\mathrm{N-1})} u ^ {\mathrm{N-1}})
$$

在赋有逐点收敛拓扑的 $\mathcal{L}(\mathrm{E})$ 中收敛。用 $w_{z}$ 表示它的极限。则 $w_{z}$ 是一个投影，我们有 $w_{z}w = ww_{z} = zw_{z}$，以及 $w_{z_1}w_{z_2} = 0$（若 $z_{1} \neq z_{2}$）。

## 解答

记 $M=\sup_{n\ge0}\|u^n\|$，因此 $\|v_N\|\le M$。

**a)** 在 $x=(1-u)t$ 时，$v_Nx=(1-u^N)t/N\to0$。由一致范数界，这个结论从像延伸到其范数闭包 $F$。

**b)** 写 $v_Nx=x/N+u((x+\cdots+u^{N-2}x)/N)$。括号内有界，故由 $u$ 的弱紧性，可取 $v_{N_j}x$ 弱收敛到 $y$（用 Eberlein–Šmulian 定理）。而 $(1-u)v_Nx=(1-u^N)x/N\to0$，故 $uy=y$。每个 $x-v_Nx$ 在 $(1-u)E$ 中，因为 $1-u^j=(1-u)(1+\cdots+u^{j-1})$。由 Hahn–Banach，闭子空间 $F$ 弱闭，故 $x-y\in F$。于是 a) 给出 $v_Nx=y+v_N(x-y)\to y$，即全列强收敛。

**c)** $w$ 是 $v_N$ 的逐点极限，故线性且 $\|w\|\le M$。其像由 b) 包含于 $\ker(1-u)$，而对其中的向量各 $v_N$ 均为恒等，故 $w$ 为到该空间的投影。

**d)** 在复空间对 $z^{-1}u$ 应用 a)–c)，即得 $w_z$，其像为 $\ker(u-z)$。因为每个 $v_{z,N}$ 与 $u$ 交换，得
$$
u w_z=w_z u=z w_z .
$$
这是印本误写为 $w_z w=w w_z=z w_z$ 的公式。若 $z_1\ne z_2$，在 $z_2$ 特征空间上，$v_{z_1,N}$ 是乘以 $N^{-1}\sum_{j=0}^{N-1}(z_2/z_1)^j$，极限为零，所以 $w_{z_1}w_{z_2}=0$。例如 $u=-1,z=-1$ 已反驳印本关于 $w=w_1$ 的等式。若 $E$ 是实空间，这一问可对 $z=\pm1$ 直接作答，对一般 $z$ 则在复化上使用上述证明。

---
