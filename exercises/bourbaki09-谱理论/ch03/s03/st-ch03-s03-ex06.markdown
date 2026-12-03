## 题面

设 E 是复希尔伯特空间。设 u 是 E 的一个弗雷德霍姆自同态。若 u 是正规的，则 $\text{ind}(u) = 0$ 。

## 解答

正规性给出 $\|ux\|^2=\langle x,u^*ux\rangle=\langle x,uu^*x\rangle=\|u^*x\|^2$，所以 $\ker u=\ker u^*$。由第 1 题，Fredholm 余核维数等于 $\dim\ker u^*$。因此 $\operatorname{ind}u=\dim\ker u^*-\dim\ker u=0$。

---
