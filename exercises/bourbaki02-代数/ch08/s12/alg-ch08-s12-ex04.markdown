## 题面

给出一个交换域 K 与 K 的两个扩张 E 和 F 的例子，使得环 $A = E \otimes_{K} F$ 是半单的但不是域（相应地，不是半单的）。推出 A-模 $A_{s} = E_{s} \otimes_{K} F_{s}$ 是半单的但不是单的（相应地，不是半单的）。

## 解答

半单但非域的例子取 $K=\mathbb R$、$E=F=\mathbb C$。则
$$
E\otimes_K F\simeq\mathbb C[T]/(T^2+1)\simeq\mathbb C\times\mathbb C
$$
由中国剩余定理成立。它半单，但两个因子均非零，所以不是域，正则模半单且不是单模。

非半单例子取 $K=\mathbb F_p(s)$，其中 $s$ 不定，并取 $E=F=K(u)$，$u^p=s$。因 $s$ 不是 $K$ 中的 $p$ 次幂，此扩张次数为 $p$。在 $E[T]$ 中有 $T^p-s=(T-u)^p$，所以
$$
E\otimes_K F\simeq E[T]/((T-u)^p).
$$
这是一个根非零的局部环，故非半单。在两个例子中，$E_s\otimes F_s$ 正是张量积环的正则左模，给出相应的模性质。

---
