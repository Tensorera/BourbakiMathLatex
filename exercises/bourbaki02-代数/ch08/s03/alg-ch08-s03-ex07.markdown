## 题面

设 S 是一个单 A-模，其对偶 $S^{*}$ 与双对偶 $S^{**}$ 都是单模。证明映射 $u \mapsto {}^{t}u$ 是从 $\operatorname{End}_{\mathrm{A}}(\mathrm{S})$ 到 $\operatorname{End}_{\mathrm{A}}(\mathrm{S}^{*})$ 的反体的一个同构。

## 解答

取非零 $f\in S^*$，它对某个 $s\in S$ 取非零值。因此典范求值映射 $\eta:S\to S^{**}$ 非零，由两者简单而为同构。转置保持加法并反转复合。给定 $v\in\operatorname{End}_A(S^*)$，令 $u=\eta^{-1}v^t\eta$。对任意 $s\in S,f\in S^*$，有
$$
(u^t f)(s)=f(u(s))=(v^t\eta(s))(f)=(v f)(s),
$$
故 $u^t=v$。同一等式和 $\eta$ 的单射性也表明 $u$ 由 $u^t$ 唯一决定。两侧自同态环由 Schur 引理为体，所以得到反体同构。

---
