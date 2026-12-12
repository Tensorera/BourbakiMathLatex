## 题面

**第 10 题**

第 4 节的约定除非另有说明均有效。

令$\mathcal{D}$为$\mathfrak{g}_4$的导子李代数。证明$\mathcal{D}$的维数为 7、中心为零，并且内导子理想$\mathcal{D}' \subset \mathcal{D}$在$\mathcal{D}$中没有补子代数。

## 解答

记第 9 题的基为 $x_1,\ldots,x_4$。用由 $x_1,x_2$ 生成的两个非零关系依次求 $Dx_3,Dx_4$，再由 $[x_2,x_3]=0$ 得 $Dx_2$ 没有 $x_1$ 分量。完整结果是
$$
\begin{aligned}
Dx_1&=a x_1+b x_2+c x_3+d x_4,\quad
Dx_2=f x_2+g x_3+h x_4,\\
Dx_3&=(a+f)x_3+g x_4,\quad Dx_4=(2a+f)x_4.
\end{aligned}
$$
代回其余零括号可知这七个参数任意。记分别只取 $a,f,b,h,c,d,g$ 为 $1$ 的七个导子为 $A,B,E,H,C,L,G$。内导子理想为 $\langle C,L,G\rangle$，因 $\operatorname{ad}x_1=G,\operatorname{ad}x_2=-C,\operatorname{ad}x_3=-L$。

与两个对角导子 $A,B$ 同时交换的导子是 $A,B$ 的线性组合，特征 $2$ 时还可以有 $H$ 分量。由 $[B,C]=C,\ [A,G]=G,\ [E,H]=-L$ 和其余相应用零关系可知中心为零。

若有补子代数，商映射在其上为同构，因而可取其中提升 $B,E,H$ 的元素 $B',E',H'$，它们各与原元素差一个内导子。商中 $B,H$ 及 $E,H$ 的括号为零，所以 $[B',H']=[E',H']=0$。写 $H'=H+c'C+d'L+g'G$。由 $[E,G]=-C,\ [E,H]=-L,\ [G,C]=L$，且 $H$ 与各内导子交换，$[E',H']$ 的 $C$ 系数为 $-g'$，故 $g'=0$。再由 $[B,C]=C$ 及内导子之间的交换子只落在 $KL$，$[B',H']$ 的 $C$ 系数为 $c'$，故 $c'=0$。现在 $H'=H+d'L$，而 $L$ 与 $E,C,L,G$ 都交换，得到 $[E',H']=-L\ne0$，矛盾。

---
