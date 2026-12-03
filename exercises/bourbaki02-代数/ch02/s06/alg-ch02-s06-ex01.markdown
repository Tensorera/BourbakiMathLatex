## 题面

设 $(\mathbf{E}_n, f_{nm})$ 是 $\mathbf{Z}$ -模的逆向系统，其指标集为 $\mathbf{N}$ ，使得 $\mathbf{E}_n = \mathbf{Z}$ （对于所有 $n$ ），并且对于 $n \leqslant m$ ， $f_{nm}$ 是映射 $x \mapsto 3^{m - n}x$ 。对所有 $n$ ，设 $u_n$ 为典范映射 $\mathbf{E}_n \to \mathbf{Z}/2\mathbf{Z}$ 。证明 $(u_n)$ 是由满射线性映射组成的逆向系统，但 $\lim u_n$ 不是满射。

## 解答

在 $\mathbf Z/2\mathbf Z$ 上取各过渡映射为恒等。因 $3^{m-n}\equiv1\pmod2$，有 $u_n f_{nm}=u_m$，所以各 $u_n$ 构成逆系统间的态射，且都满射。

若 $(x_n)\in\varprojlim E_n$，则对固定 $n$ 及任意 $m\ge n$，有 $x_n=3^{m-n}x_m$，故整数 $x_n$ 被 $3$ 的任意次幂整除，只能为 $0$。所以源极限为零。靶极限是常值序列组成的群，等同于 $\mathbf Z/2\mathbf Z$，非零。因此 $\varprojlim u_n$ 不满射。

---
