## 题面

我们把 A-模的双复形称为一个三元组 (C, $d'$ , $d''$ )，其中 C 是一个类型为 $\mathbf{Z} \times \mathbf{Z}$ 的 A-分次模， $d': \mathbf{C} \to \mathbf{C}$ 是一个次数为 (-1, 0) 的分次 A-自同态，且 $d'': \mathbf{C} \to \mathbf{C}$ 是一个次数为 (0, -1) 的分次 A-自同态，满足 $d' \circ d' = d'' \circ d'' = d' \circ d'' + d'' \circ d' = 0$ 。我们还将使用由 $\mathbf{C}^{p,q} = \mathbf{C}_{-p,-q}$ （对 $p, q \in \mathbf{Z}$ ）定义的上升分次。

我们用 $Z'(C)$ , $Z''(C)$ , $B'(C)$ , $B''(C)$ 表示子双复形 $\text{Ker } (d')$ , $\text{Ker } (d'')$ , $\text{Im } (d')$ , $\text{Im } (d'')$ ，并用 $H'(C)$ （相应地， $H''(C)$ ）表示双复形 $Z'(C)/B'(C)$ （相应地， $Z''(C)/B''(C)$ ）。

a) 我们设 $d = d' + d''$ 。证明当 C 装备上与给定双分次相关联的全分次时（由 $\mathbf{C}_n = \bigoplus_{p+q=n} \mathbf{C}_{p,q}$ 定义，参见 II，第 164 页），二元组 (C, d) 是一个复形。它称为

与双复形 (C, $d'$ , $d''$ ) 相关联的复形；其同调记为 H(C)。

b) 设 (C, $d'$ , $d''$ ) 与 (K, $\delta'$ , $\delta''$ ) 是两个双复形。从 (C, $d'$ , $d''$ ) 到 (K, $\delta'$ , $\delta''$ ) 的一个态射是从 C 到 K 的一个次数为 (0, 0) 的分次 A-同态 $u$ ，满足： $\delta'\circ u = u \circ d'$ 与 $\delta''\circ u = u \circ d''$ 。证明 $u$ 诱导了相应复形之间的一个态射。

c) 设 $u, v$ 为从 C 到 K 的两个双复形的态射。称连接 $u$ 与 $v$ 的同伦为从 C 到 K 的一对 A-同态 $(s', s'')$ ，其次数分别为 (1, 0) 和 (0, 1)，使得

$$
g - f = d ^ {\prime} \circ s ^ {\prime} + s ^ {\prime} \circ d ^ {\prime} + d ^ {\prime \prime} \circ s ^ {\prime \prime} + s ^ {\prime \prime} \circ d ^ {\prime \prime}; \quad s ^ {\prime} \circ d ^ {\prime \prime} + d ^ {\prime \prime} \circ s ^ {\prime} = 0; \quad s ^ {\prime \prime} \circ d ^ {\prime} + d ^ {\prime} \circ s ^ {\prime \prime} = 0.
$$

证明 $s' + s''$ 是连接由 $u$ 与 $v$ 诱导的相应复形的态射的同伦。

## 解答

a) 总分次下两微分都降一次。平方按题设为 $d'^2+d'd''+d''d'+d''^2=0$，故得总复形。每个元素只有有限多个双齐次分量，故总直和上的映射有定义。

b) 分别对两微分的交换式相加，得到 $(\delta'+\delta'')u=u(d'+d'')$。

c) 将两端的微分区分开，题给第一式为 $v-u=\delta's'+s'd'+\delta''s''+s''d''$，而混合项 $\delta''s'+s'd''$ 和 $\delta's''+s''d'$ 分别为零。四项加回即得 $v-u=(\delta'+\delta'')(s'+s'')+(s'+s'')(d'+d'')$。

---
