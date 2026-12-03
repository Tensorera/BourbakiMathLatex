## 题面

设 E 是复希尔伯特空间。直接证明 E 的自同态 $u$ 是弗雷德霍姆自同态，当且仅当 $\pi(u)$ 在 $\mathcal{C}alk(E)$ 中可逆（阿特金森定理）。（使用紧算子的谱性质，参见 IV 第 146 页第 1 节。）

## 解答

若 $u$ 是 Fredholm，沿分解 $E=\ker u\oplus(\ker u)^\perp=\operatorname{ran}u\oplus(\operatorname{ran}u)^\perp$ 定义 $v$ 为从 $\operatorname{ran}u$ 到 $(\ker u)^\perp$ 的有界逆，并在余空间上为零。$vu-1$、$uv-1$ 均为有限秩，故 Calkin 代数中 $v$ 给出逆。

反之，$\pi(v)$ 为逆时 $1-vu$、$1-uv$ 紧。在 $\ker u$ 上前一算子为恒等，所以 $\ker u$ 有限维。若 $u$ 在 $(\ker u)^\perp$ 上无正下界，取该子空间中单位向量 $x_n$ 满足 $ux_n\to0$，从 $x_n=vu x_n+(1-vu)x_n$ 提取范数收敛子序列，其极限同时为该子空间中单位向量及 $u$ 的核向量，矛盾。于是像闭。对 $u^*$ 使用同一核论证得 $\ker u^*$ 有限维，即像有限余维。

---
