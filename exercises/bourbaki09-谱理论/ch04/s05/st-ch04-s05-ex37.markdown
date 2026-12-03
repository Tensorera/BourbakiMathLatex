## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 与 F 为复希尔伯特空间，u 为从 E 到 F 的稠定闭部分算子。若 u 是满射的，则存在 $v \in \mathcal{L}(\mathrm{F}; \mathrm{E})$ 使 $u \circ v = 1_{F}$ 。

## 解答

$\ker u$ 是 $E$ 的闭子空间，因为 $u$ 闭。对 $x\in\operatorname{dom}u$，将它分解为 $x=x_0+x_1$，其中 $x_0\in\ker u$、$x_1\perp\ker u$，则 $x_1\in\operatorname{dom}u$ 且 $ux_1=ux$。因此 $u_1=u|_{\operatorname{dom}u\cap(\ker u)^\perp}$ 是到 $F$ 的双射。给其定义域赋予图范数，这个空间是完备的，因为它是闭算子图范数空间的闭子空间。$u_1$ 连续，故由有界逆定理，其逆连续到图范数空间。再复合到 $E$ 的连续包含得到 $v\in\mathcal L(F,E)$，满足 $uv=1_F$。

---
