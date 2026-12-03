## 题面

设 u : C' → C 是 A-复形的一个态射。记 v : C → Coker(u) 为商映射。考虑分次 A-同态

$$
\alpha : (\operatorname{Ker} u) (- 1) \rightarrow \operatorname{Con} (u) \quad \text { and } \quad \varphi : \operatorname{Con} (u) \rightarrow \operatorname{Coker} (u)
$$

由 $\alpha(x') = (x', 0)$ , $\varphi(x', x) = v(x)$ （对 $x' \in C'$ , $x \bullet C$ ）定义。证明 $\alpha, \varphi$ 是复形的态射，并且它们产生一个正合列

$$
\dots \rightarrow \mathrm{H} _ {n - 1} (\text { Ker } u) \xrightarrow {\mathrm{H} (\alpha)} \mathrm{H} _ {n} (\text { Con } (u)) \xrightarrow {\mathrm{H} (\varphi)} \mathrm{H} _ {n} (\text { Coker } u) \xrightarrow {\delta} \mathrm{H} _ {n - 2} (\text { Ker } u) \rightarrow \dots
$$

其中 δ 是相对于这两个正合列的连接同态的复合，

$$
0 \rightarrow \operatorname{Ker} u \rightarrow C ^ {\prime} \rightarrow \operatorname{Im} u \rightarrow 0 \quad \text { and } \quad 0 \rightarrow \operatorname{Im} u \rightarrow C \rightarrow \operatorname{Coker} u \rightarrow 0.
$$

## 解答

记 $K=\ker u$、$I=\operatorname{Im}u$、$Q=\operatorname{Coker}u$。在 $K(-1)$ 上微分为 $-d'$，而 $v u=0$，故所给两映射都是链映射。$\varphi$ 逐项满射。记 $L=\ker\varphi$，则 $L_n=C'_{n-1}\oplus I_n$，且 $L/K(-1)$ 是满射 $C'/K\to I$ 的锥，亦即恒等映射的锥。它可缩，所以 $H(K(-1))\simeq H(L)$。应用 $0\to L\to\operatorname{Con}(u)\to Q\to0$ 的长正合列即得各处的正合性。

为核对连接映射，设 $[v(x)]\in H_n(Q)$，取 $y'\in C'_{n-1}$ 使 $u(y')=dx$。此时 $(y',x)$ 是 $v(x)$ 的一个锥中提升，微分为 $(-d'y',0)$。用通常的两次连接映射分别取 $[dx]$ 和 $[d'y']$，得到题中的 $\delta$。因此把锥的连接项取负就恰得题给的复合，此符号选择保持正合。

---
