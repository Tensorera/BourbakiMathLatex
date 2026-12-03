## 题面

¶ (a) 设 E, E' 是两个 A-模，N 是 E 的一个子模，N' 是 E' 的一个子模，使得 E 是投射的且 E/N 与 E'/N' 同构。证明存在一个正合序列

$$
0 \longrightarrow \mathrm{N} \stackrel {u} {\longrightarrow} \mathrm{E} \oplus \mathrm{N} ^ {\prime} \stackrel {v} {\longrightarrow} \mathrm{E} ^ {\prime} \longrightarrow 0.
$$

（注意存在一个同态 $f \colon \mathbf{E} \to \mathbf{E}'$ ，使得 $f(\mathbf{N}) \subset \mathbf{N}'$ ，它在取商后给出一个同构 $\mathbf{E} / \mathbf{N} \to \mathbf{E}' / \mathbf{N}'$ ；以与 §1 第 7 号中正合序列（29）所用方式类似的方式定义 $u$ 和 $v$ 。）

(b) 从（a）推出，如果 $\mathbf{E}'$ 是投射的， $\mathbf{E} \oplus \mathbf{N}'$ 和 $\mathbf{E}' \oplus \mathbf{N}$ 是同构的。

(c) 设 $0 \to \mathbf{E}_m \to \mathbf{E}_{m-1} \to \ldots \to \mathbf{E}_1 \to \mathbf{E}_0 \to 0$ 是 A-模的一个正合序列，使得 $\mathbf{E}_0, \mathbf{E}_1, \ldots, \mathbf{E}_{m-2}$ 是投射的。证明 A-模 $\bigoplus_{h \geqslant 0} \mathbf{E}_{m-2h}$ 和 $\bigoplus_{h \geqslant 0} \mathbf{E}_{m-2h+1}$ 是同构的（约定： $\mathbf{E}_i = \{0\}$ 对于 $i < 0$ ）.

## 解答

**(a)** 由投射性将 $E\to E/N\simeq E'/N'$ 提升为 $f:E\to E'$。取 $u(n)=(n,-f(n))$、$v(x,y)=f(x)+y$。$u$ 单射，$v$ 由取商后的满射性而满射。若 $v(x,y)=0$，则 $f(x)\in N'$，由取商后的单射性知 $x\in N$，从而 $(x,y)=u(x)$。故正合。

**(b)** 当 $E'$ 投射时，上述短正合序列分裂，给出 $E\oplus N'\simeq E'\oplus N$。

**(c)** 记 $Z_i=\ker(E_i\to E_{i-1})$，并设 $Z_{-1}=0$、$Z_0=E_0$。正合性给出 $0\to Z_i\to E_i\to Z_{i-1}\to0$。从 $Z_0$ 起归纳，每个 $Z_i$（$i\le m-2$）都是投射模 $E_i$ 的直因子，因而投射。因此对 $i\le m-1$ 有 $E_i\simeq Z_i\oplus Z_{i-1}$，且 $E_m\simeq Z_{m-1}$。每个 $Z_i$ 恰在相邻两项各出现一次，故两组直和同构。$m=1$ 时直接有 $E_1\simeq E_0$，$m=0$ 时 $E_0=0$。

---
