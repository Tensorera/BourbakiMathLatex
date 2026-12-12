## 题面

**第 17 题**

设 A 为 Noether 环，M 为有限生成 A-模。证明 M 是自反的，当且仅当下列两个条件被满足：

**(i)** 对每个 $\mathfrak{p} \in \operatorname{Spec}(A)$ （满足 $\operatorname{prof}(A_{\mathfrak{p}}) \leqslant 1$ ），$A_{\mathfrak{p}}$ -模 $M_{\mathfrak{p}}$ 是自反的；

**(ii)** 对每个 $\mathfrak{p} \in \operatorname{Spec}(\mathrm{A})$ （满足 $\operatorname{prof}(A_{\mathfrak{p}}) \geqslant 2$ ），有 $\operatorname{prof}_{\mathrm{A}_{\mathfrak{p}}} (M_{\mathfrak{p}}) \geqslant 2$ 。

（在条件 (i) 与 (ii) 之下，证明典范同态 $M \to M^{**}$ 的核、然后其余核，都没有相伴素理想。）

## 解答

双对偶与局部化交换。对任意有限模 $L$，自由表示取对偶给 $0\to L^*\to F_0^*\to F_1^*$。若局部环深度至少二，最后一映射的像作为自由模的子模有深度至少一；深度引理给 $L^*$ 深度至少二。于是自反模自动满足 (i)、(ii)。

反之，典范映射的核若非零，任取它的相伴素理想。由 (i) 其局部环深度至少二；作为 $M$ 的子模，相伴性迫使该处 $M$ 深度零，与 (ii) 矛盾。因此映射单射。若余核非零，取其相伴素点。仍由 (i) 局部环深度至少二，此处 $M$ 与 $M^{**}$ 均有深度至少二。对正合列用深度引理，余核深度至少一，又与相伴性矛盾。

---
