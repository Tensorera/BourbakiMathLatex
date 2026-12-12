## 题面

**第 2 题**

设 G 是一个 C＾r 类群, 其中 $G$$C^r$$r \geqslant 2$.

**(a)** 设 $t \in \mathcal{T}^{(s)}(\mathrm{G})$, $t' \in \mathcal{T}^{(s')}(\mathrm{G})$. 若 $s + s' \leqslant r$, 按照 § 3 第 1 号定义 $t * t' \in \mathcal{T}^{(s + s')}(\mathrm{G})$. 若 t 和 t' 都没有常数项, 则 t * t' 也没有常数项. t 在从 $t$$t'$$t * t'$$t$$x \mapsto x^{-1}$$\mathrm{G}$ 到 $\mathrm{G}$ 的映射  下的像记为 $t^{\vee}$; 于是 $t^{\vee} \in \mathcal{T}^{(s)}(\mathrm{G})$. 若 f 是 $f$ 上取值于 Hausdorff 多赋范空间的 $\mathrm{C}^r$ 类函数, 则 f * t 表示 $\mathrm{G}$$f * t$$\mathrm{G}$ 上定义为 $(f * t)(x) = \langle \varepsilon_x * t'^{\nu}, f \rangle$ 的函数, 对所有 $x \in \mathrm{G}$ 都如此; 当 $\mathrm{C}^r - s$$s < \infty$ 时, 该函数是  类的. 证明仿照 § 3 第 4 号可得 $f * (t * t') = (f * t) * t'$.

**(b)** 若 $t \in \mathrm{T}_e(\mathrm{G})$, 则  上的向量场 $x \mapsto \varepsilon_x * t$ 记为 $\mathbf{G}$$\mathbf{L}_t$. 证明仿照 § 3 第 6 号, 对于 $t, t'$$\mathrm{T}_e(\mathrm{G})$ 中的 t, t', 有 $\mathrm{L}_{t^* t'} = \mathrm{L}_t \circ \mathrm{L}_{t'}$, 因而

$$
\mathrm{L} _ {t ^ {*} t ^ {\prime} - t ^ {*} t} = \left[ \mathrm{L} _ {t}, \mathrm{L} _ {t ^ {\prime}} \right].
$$

$$
t * t ^ {\prime} - t ^ {\prime} * t
$$

$$
\mathrm{T} _ {e} (\mathrm{G})
$$

**(c)** 使用练习 1 (a) 的记号, 若 $t \in \mathrm{T}_e(\mathrm{G})$, 则

$$
[ t, t ^ {\prime} ]
$$

$$
\mathrm{L} _ {t} (x) = (\mathrm{D} _ {2} \mathrm{P} (x, 0)) (t)
$$

当 x 充分接近 0 时成立. 推出 $x$$[t, t'] = \mathbf{B}(t, t') - \mathbf{B}(t', t)$.

**(d)** 证明 $\mathrm{T}_e(\mathrm{G})$, 取括号 $(t, t') \mapsto [t, t']$, 是一个可赋范李代数. (证明 Jacobi 恒等式时, 使用 (c)、练习 1 (b) 以及《代数》第 I 章 §6 第 2 号的恒等式 (5).)

(关于本练习的后续内容, 参见 § 8, 练习 6.)

## 解答

**(a)** 将阶不超过 $s$ 的切分布视为单位处对 $C^s$ 芽的线性泛函。定义
$$
\langle t*t',f\rangle=\langle t_x,\langle t'_y,f(xy)\rangle\rangle.
$$
链式法则表明其阶至多 $s+s'$，所用导数在 $r\ge s+s'$ 时存在且连续。若两分布无常数项，代入常值函数便得卷积也无常数项。反演推送 $t^\vee$ 保持阶，因为反演为 $C^r$，并由 $(xy)^{-1}=y^{-1}x^{-1}$ 得 $(t*t')^\vee=t'^\vee*t^\vee$。

定义式中应为 $(f*t)(x)=\langle\varepsilon_x*t^\vee,f\rangle$。执行 $t^\vee$ 所需的 $s$ 阶导数后，剩下关于 $x$ 的连续导数可取至 $r-s$ 阶，故有相应正则性（若 $r=\infty$ 且 $s$ 有限则仍光滑）。利用反演交换次序及乘法结合性，
$$
((f*t)*t')(x)
=\langle\varepsilon_x*t'^\vee*t^\vee,f\rangle
=\langle\varepsilon_x*(t*t')^\vee,f\rangle
=(f*(t*t'))(x).
$$
相应多线性导数的交换由 $s+s'\le r$ 保证。这也适用于题中所给取值空间，因计算在各连续半范数下成立。

**(b)** 左平移推送切向量给出 $L_t(x)$。对 $C^2$ 函数 $f$，逐次沿 $x$ 后乘两个单位邻域变量求导，得
$$
L_t(L_{t'}f)(x)=
\langle t_u,\langle t'_v,f(xuv)\rangle\rangle
=L_{t*t'}f(x).
$$
交换两切向量再相减，混合的 $D^2f$ 项因对称性抵消，故 $t*t'-t'*t$ 只依赖 $f$ 在单位的一阶微分，无常数项，是一个切向量。它的左场等于场括号 $[L_t,L_{t'}]$。题式中第二项应为 $t'*t$。

**(c)** 左平移在坐标中是 $y\mapsto P(x,y)$，切映射即 $L_t(x)=D_2P(x,0)t$。因此 $DL_{t'}(0)(t)=B(t,t')$，反向同理。按向量场的括号公式在单位取值，得 $[t,t']=B(t,t')-B(t',t)$。

**(d)** 此括号是连续且交错的双线性映射。即使 $r=2$，Jacobi 也可用群恒等式证明而不需取三个导数。记群交换子为 $(x,y)=x^{-1}y^{-1}xy$，共轭 $u^v=v^{-1}uv$。使用 Hall–Witt 恒等式
$$
((x,y^{-1}),z)^y\,((y,z^{-1}),x)^z\,((z,x^{-1}),y)^x=1.
$$
在单位坐标取 $x=\tau a,y=\tau b,z=\tau c$ 并令实数 $\tau\to0$。由第 1 题 (b) 的乘积型余项，内交换子 $(x,y^{-1})=-\tau^2[a,b]+o(\tau^2)$，故外交换子为 $-\tau^3[[a,b],c]+o(\tau^3)$。再以 $y$ 共轭只改变 $o(\tau^3)$，因为它的共轭修正受两个参数范数积控制。对其余两项循环使用同式；群乘法在这个阶数上只把三项相加。将恒等式的三次首项除以 $-\tau^3$ 后取极限，即得 Jacobi 恒等式。因此切空间带这一连续括号确为可赋范李代数。

---
