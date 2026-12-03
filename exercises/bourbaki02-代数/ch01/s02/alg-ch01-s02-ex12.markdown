## 题面

¶ 在 E 上的一个乘法律下，设 $a \in E$ 使得 $\gamma_{a}$ 是满射的。

(a) 证明，若存在 $u$ 使得 $ua = a$ ，则 $ux = x$ 对所有 $x \in E$ 成立。

(b) 要使元素 $b \in E$ 满足 ba 是左可消去的，必要且充分的是 $\gamma_{a}$ 是满射的且 b 是左可消去的。

## 解答

**(a)** 对任意 $x\in E$，由满射性写成 $x=ay$，于是 $ux=(ua)y=ay=x$。

**(b)** 原书在此同样写作“$\gamma_a$ 满射且 $b$ 左可消去”，该条件不足。取 $E$ 为 $\mathbb N$ 上所有自映射构成的复合幺半群，令 $a(n)=\lfloor n/2\rfloor$，$b$ 为恒等映射。映射 $r(n)=2n$ 满足 $a\circ r=\operatorname{id}$。对任意 $f\in E$，有 $a\circ(r\circ f)=f$，所以 $\gamma_a$ 满射，$b$ 也左可消去。但是 $ba=a$，两个分别常值于 $0$、$1$ 的映射左复合 $a$ 后相同，故 $ba$ 不左可消去。

准确的条件由 $\gamma_{ba}=\gamma_b\circ\gamma_a$ 给出。复合单射当且仅当 $\gamma_a$ 单射且 $\gamma_b$ 在 $aE$ 上单射。题设已给 $aE=E$，所以在这里 $ba$ 左可消去当且仅当 $a,b$ 都左可消去。

---
