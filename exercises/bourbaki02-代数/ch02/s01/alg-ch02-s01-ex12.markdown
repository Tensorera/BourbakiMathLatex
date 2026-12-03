## 题面

设 $\mathbf{G}$ 为一个模，且 $\mathbf{E}, \mathbf{F}$ 为两个子模，使得 $\mathbf{E} \subset \mathbf{F}$ .

(a) 若 F 是 G 的直因子，则 F/E 是 G/E 的直因子。若同时 E 是 F 的直因子，则 E 是 G 的直因子。

(b) 若E是G的一个直因子，则E也是F的一个直因子。若进一步F/E是G/E的一个直因子，则F是G的一个直因子。

(c) 给出两个子模 $\mathbf{M}, \mathbf{N}$ （ $\mathbf{Z}$ -模 $\mathbf{E} = \mathbf{Z}^2$ 的）的例子，使得 $\mathbf{M}$ 和 $\mathbf{N}$ 都是 $\mathbf{E}$ 的直因子，但 $\mathbf{M} + \mathbf{N}$ 不是 $\mathbf{E}$ 的直因子.

(d) 设 $p$ 是一个素数， $U_p$ 是 $\mathbf{Z}$ -模 $\mathbf{Q} / \mathbf{Z}$ 的子模，由模 $\mathbf{Z}$ 的类（对应于形如 $k / p^n$ 的有理数）组成 ( $k \in \mathbf{Z}$ , $n \in \mathbf{N}$ )。设 $E$ 为积 $\mathbf{Z}$ -模 $M \times N$ ，其中 $M$ 和 $N$ 都同构于 $U_p$ ，且 $M$ 和 $N$ 被典范地等同于 $E$ 的子模。考虑自同态 $u: (x, y) \mapsto (x, y + px)$ （ $E$ 的）；证明 $u$ 是双射。若 $M' = u(M)$ ，证明 $M$ 和 $M'$ 都是 $E$ 的直因子，但 $M \cap M'$ 不是 $E$ 的直因子（利用 (b)，并证明 $Z$ -模 $U_p$ 除自身和 {0} 外没有其他直因子）.

## 解答

**(a)** 若 $G=F\oplus H$，则 $G/E=(F/E)\oplus (H+E)/E$。两项的和显然是全部，交为零是因为 $F\cap H=0$。若另有 $F=E\oplus K$，就有 $G=E\oplus(K\oplus H)$。

**(b)** 若 $G=E\oplus H$，每个 $x\in F$ 分解为 $x=e+h$ 时，因 $e\in E\subseteq F$，所以 $h\in F\cap H$。故 $F=E\oplus(F\cap H)$。在 $G/E\simeq H$ 下，$F/E$ 对应 $F\cap H$。若 $F/E$ 是直因子，取 $H=(F\cap H)\oplus K$，便有 $G=F\oplus K$。

**(c)** 取 $M=\mathbb Z(1,0)$、$N=\mathbb Z(1,2)$。二者都与 $\mathbb Z(0,1)$ 互补。可是 $M+N=\mathbb Z\times2\mathbb Z$，其商模是非零的挠模 $\mathbb Z/2\mathbb Z$。若它有互补子模，该商模就同构于 $\mathbb Z^2$ 的一个子模，因而无挠，矛盾。

**(d)** 固定 $M,N$ 与 $U_p$ 的识别。$u$ 的逆是 $(x,y)\mapsto(x,y-px)$，故 $M'=u(M)$ 与 $u(N)$ 互补。$M$ 则与 $N$ 互补。交由满足 $px=0$ 的 $(x,0)$ 组成，是 $M$ 中阶为 $p$ 的子群，非零且真。

$U_p$ 中元素的阶都是某个 $p$ 的幂。任意非零子群只要含有一个阶为 $p^n$ 的元素，就含有其阶为 $p$ 的倍数。$U_p$ 中阶为 $p$ 的所有元素及 $0$ 组成唯一的阶 $p$ 子群。因此两个非零子群必有非零交，$U_p$ 没有非平凡直和分解。若 $M\cap M'$ 是 $E$ 的直因子，则由 (b) 也是 $M$ 的直因子，矛盾。

---
