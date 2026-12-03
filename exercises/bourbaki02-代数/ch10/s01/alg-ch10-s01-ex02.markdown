## 题面

设 $u: \mathbf{M} \to \mathbf{N}, v: \mathbf{N} \to \mathbf{P}$ 为 A-模的两个同态。证明存在正合列：

$$
0 \rightarrow \operatorname{Ker} (u) \rightarrow \operatorname{Ker} (v \circ u) \rightarrow \operatorname{Ker} (v) \rightarrow \operatorname{Coker} (u) \rightarrow \operatorname{Coker} (v \circ u) \rightarrow \operatorname{Coker} v \rightarrow 0.
$$

## 解答

中间箭头依次取
$$
x\mapsto u(x),\qquad
y\mapsto y+\operatorname{Im}u,\qquad
[y]\mapsto[v(y)],\qquad
[z]_{\operatorname{Im}(vu)}\mapsto[z]_{\operatorname{Im}v},
$$
首箭头为包含。它们按定义良定义。在 $\ker(vu)$ 处，核恰为 $\ker u$；在 $\ker v$ 处，核恰为 $\ker v\cap\operatorname{Im}u=u(\ker(vu))$。若 $[y]$ 被第三个中间箭头消去，则 $v(y)=vu(x)$ 对某个 $x$，故 $[y]=[y-u(x)]$ 来自 $\ker v$。最后一个箭头满射，其核为 $\operatorname{Im}v/\operatorname{Im}(vu)$，正是前箭头的像。故列正合。

---
