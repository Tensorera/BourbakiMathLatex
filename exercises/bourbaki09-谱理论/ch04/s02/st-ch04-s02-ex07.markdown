## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $u$ 与 $v$ 是 E 的连续自同态。

**a)** 证明 $\operatorname{Im}(u) + \operatorname{Im}(v) = \operatorname{Im}((u \circ u^* + v \circ v^*)^{1/2})$ 。

**b)** 若 $u$ 是正的且具有闭像，证明 $\operatorname{Im}(u) = \operatorname{Im}(u^{1/2})$ 。

**c)** 若 $u, v$ 是正的且具有闭像，并且 $u + v$ 也具有闭像，则我们有 $\operatorname{Im}(u + v) = \operatorname{Im}(u) + \operatorname{Im}(v)$ 。

## 解答

a) 令 $T:E\oplus E\to E$，$T(x,y)=ux+vy$，则 $TT^*=uu^*+vv^*$。极分解 $T=(TT^*)^{1/2}V$ 给出 $\operatorname{ran}T\subset\operatorname{ran}(TT^*)^{1/2}$；反方向由 $(TT^*)^{1/2}=TV^*$。等式这里是实际像的等式。

b) 正算子 $u$ 限制在 $(\ker u)^\perp$ 上时，下有正界且满射到该子空间，因为假设像闭。$u^{1/2}$ 在同一空间亦可逆，而两者在核上均为零，所以像相同。

c) 正性给 $\ker(u+v)=\ker u\cap\ker v$，故闭像条件给 $\operatorname{ran}(u+v)=(\ker u\cap\ker v)^\perp$，包含两者的像。反向由 $(u+v)x=ux+vx$。

---
