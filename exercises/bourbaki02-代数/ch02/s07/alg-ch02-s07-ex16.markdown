## 题面

设 E、F 是 K 上的两个向量空间， $u: E \to F$ 是一个线性映射。若 $\operatorname{Ker}(u)$ 和 $\operatorname{Coker}(u)$ 都是有限维的，则称 u 具有有限指标，且数 $d(u) = \dim(\operatorname{Ker}(u)) - \dim(\operatorname{Coker}(u))$ 称为 u 的指标。

设G是K上的第三个向量空间， $v: F \rightarrow G$ 一个线性映射。证明：如果三个线性映射 u, v, $v \circ u$ 中有两个具有有限指标，则第三个也具有有限指标，且 $d(v \circ u) = d(u) + d(v)$ （利用习题13(a)）。

## 解答

有如下正合序列（写 $vu=v\circ u$）：
$$
0\longrightarrow\ker u
\longrightarrow\ker(vu)
\xrightarrow{u}\ker v
\longrightarrow\operatorname{coker}u
\xrightarrow{\overline v}\operatorname{coker}(vu)
\longrightarrow\operatorname{coker}v
\longrightarrow0.
$$
其中 $\ker v\to\operatorname{coker}u$ 取在 $F/\operatorname{Im}u$ 的商类，$\overline v$ 由 $v$ 诱导，最后一箭是更大的商投影。$u(\ker(vu))=\ker v\cap\operatorname{Im}u$，给出前部正合。若 $v(y)\in\operatorname{Im}(vu)$，可写成 $vu(x)$，于是 $y-u(x)\in\ker v$，给出在 $\operatorname{coker}u$ 处正合。最后的投影的核正是 $\operatorname{Im}v/\operatorname{Im}(vu)$，是 $\overline v$ 的像。

若 $u,v$ 指标有限，$\ker(vu)$ 是 $\ker u$ 与 $\ker v$ 的一个子空间的扩张，而 $\operatorname{coker}(vu)$ 是 $\operatorname{coker}u$ 的一个商与 $\operatorname{coker}v$ 的扩张，故有限维。若 $u,vu$ 指标有限，$\ker v$ 的维数由 $\ker(vu)$ 和 $\operatorname{coker}u$ 控制，$\operatorname{coker}v$ 是 $\operatorname{coker}(vu)$ 的商。若 $v,vu$ 指标有限，$\ker u$ 是 $\ker(vu)$ 的子空间，$\operatorname{coker}u$ 的维数由 $\ker v$ 和 $\operatorname{coker}(vu)$ 控制。故三种情形下六个空间都有限维。

有限维正合序列的交错维数和为零（可以把每一空间的维数写成入箭像和出箭像的维数之和，再逐项抵消）。应用于上式即得
$$
d(vu)=d(u)+d(v).
$$

---
