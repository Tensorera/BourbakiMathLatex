## 题面

设 $\Delta$ 是一个写成加法形式的交换幺半群，其单位元记为 0，且其所有元素都是可消去的。设 E 是一个类型为 $\Delta$ 的分次 A-代数，并假设 E 具有单位元 $e = \sum_{\alpha \in \Delta} e_{\alpha}$ （其中 $e_{\alpha} \in \mathbf{E}_{\alpha}$ ）。证明必然有 $e = e_0 \in \mathbf{E}_0$ 。

## 解答

任取 $\delta\in\Delta$、$x\in E_\delta$。在 $ex=\sum_\alpha e_\alpha x$ 中，$e_\alpha x$ 的度是 $\alpha+\delta$。由可消去性，这些度彼此不同，且只有 $\alpha=0$ 对应 $\delta$。比较 $ex=x$ 的 $\delta$ 次分量，得 $e_0x=x$。同理从 $xe=x$ 得 $xe_0=x$。齐次元素生成 $E$，所以 $e_0$ 是双侧单位元。由单位元唯一，$e=e_0$。

---
