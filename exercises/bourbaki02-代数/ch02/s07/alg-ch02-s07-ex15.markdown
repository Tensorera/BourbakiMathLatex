## 题面

设E，F是域K上的两个向量空间， $u: E \rightarrow F$ 是一个线性映射。

(a) 下列条件等价：（1） $\operatorname{Ker}(u)$ 是有限维的；（2）存在一个线性映射 $v$ （由 $\mathbf{F}$ 到 $\mathbf{E}$ ），使得 $v \circ u = 1_{\mathbf{E}} + w$ ，其中 $w$ 是 $\mathbf{E}$ 的一个有限秩自同态；（3）对每个向量空间 $\mathbf{G}$ （在 $\mathbf{K}$ 上）与每个线性映射 $f: \mathbf{G} \to \mathbf{E}$ ，关系 $\operatorname{rg}(u \circ f) < +\infty$ 蕴含 $\operatorname{rg}(f) < +\infty$ 。

(b) 以下条件等价：（1）Coker(u)是有限维的；（2）存在一个线性映射v：F→E，使得 $u \circ v = 1_{F} + w$ ，其中w是F的一个有限秩自同态；（3）对于K上的每个向量空间G和每个线性映射 $g: F \to G$ ，关系 $\operatorname{rg}(g \circ u) < +\infty$ 蕴含 $\operatorname{rg}(g) < +\infty$ .

## 解答

**(a)** 若 $\ker u$ 有限维，取其补空间 $E_0$，再取 $\operatorname{Im}u$ 在 $F$ 中的补空间。令 $v$ 在 $\operatorname{Im}u$ 上为 $u|_{E_0}$ 的逆，在所取补空间上为零。则 $vu=1_E-p$，其中 $p$ 为投影到 $\ker u$ 的有限秩映射，故 (1) 推出 (2)。若 (2) 成立，则对任意 $f$，
$$
f=vuf-wf.
$$
当 $uf$ 有限秩时，右边两项都有限秩，故 $f$ 有限秩，得 (3)。将 (3) 用于 $\ker u\hookrightarrow E$，其与 $u$ 的复合是零，便得 (1)。

**(b)** 使用同一个 $v$，有 $uv=1_F-q$，其中 $q$ 是到 $\operatorname{Im}u$ 补空间的投影。若余核有限维，此补空间有限维，故得 (2)。若 (2) 成立，则 $g=guv-gw$，当 $gu$ 有限秩时，右边两项都有限秩，推出 (3)。对 (3) 取 $g:F\to F/\operatorname{Im}u$ 为商映射，则 $gu=0$，故商空间有限维，得到 (1)。

---
