## 题面

设 X 为集合的正向系统 $(\mathbf{X}_{i}, f_{ji})$ 关于右有向集 I 的正向极限。设 $F_{i}$ （相应地，F）为在 $X_{i}$ （相应地，X）上构造的自由群；每个 $f_{ji}$ 可扩张为一个同态 $\phi_{ji}: F_{i} \to F_{j}$ 。

(a) 证明 $(\mathbf{F}_i,\phi_{ji})$ 是一个群的正向系统。

(b) 设 $\varepsilon_{i}$ 为复合映射 $\mathbf{X}_{i} \to \mathbf{F}_{i} \to \lim \mathbf{F}_{i}$ 。证明 $\varepsilon_{j} \circ \phi_{ji} = \varepsilon_{i}$ 当 $j \geqslant i$ 时成立。设 $\varepsilon$ 为 $\mathbf{X}$ 到 $\varinjlim \mathbf{F}_{i}$ 中的、由诸 $\varepsilon_{i}$ 所定义的映射。证明 $\varepsilon$ 可扩张为 $\mathbf{F}$ 到 $\varinjlim \mathbf{F}_{i}$ 上的一个同构（因此 $\mathbf{F}(\varinjlim \mathbf{X}_{i})$ 可与 $\lim \mathbf{F}(\mathbf{X}_{i})$

(c) 等同）。对自由广群、自由幺半群、自由交换群、自由交换幺半群，陈述并证明类似的结果。

## 解答

记 $i_i\colon X_i\to F_i$ 为生成元映射，$p_i\colon X_i\to X$ 为极限映射。

**(a)** 由自由群泛性质，$\phi_{ji}i_i=i_jf_{ji}$ 唯一确定 $\phi_{ji}$。在生成元上，$\phi_{ii}$ 等于恒等映射，且当 $k\ge j\ge i$ 时，$\phi_{kj}\phi_{ji}$ 与 $\phi_{ki}$ 取值相同。故相等，构成群的正向系统。

**(b)** 令 $L=\varinjlim F_i$，其结构映射为 $q_i\colon F_i\to L$。题面 $\varepsilon_j\circ\phi_{ji}$ 的定义域不匹配，因为 $\varepsilon_j$ 定义在 $X_j$ 上。准确的式子是

$$
\varepsilon_j f_{ji}=q_j i_j f_{ji}=q_j\phi_{ji}i_i=q_i i_i=\varepsilon_i.
$$

若把 $\varepsilon_i$ 延拓为 $q_i$，则对应的式子是 $q_j\phi_{ji}=q_i$。于是有集合映射 $\varepsilon\colon X\to L$，并由自由群性质延拓为 $u\colon F\to L$。

令 $i\colon X\to F$ 为生成元映射。各 $i p_i$ 延拓为同态 $v_i\colon F_i\to F$，并因在生成元上相容而满足 $v_j\phi_{ji}=v_i$。正向极限给出 $v\colon L\to F$，满足 $v q_i=v_i$。复合 $vu$ 在所有生成元 $p_i(x)$ 上为恒等，故 $vu=1_F$。对每个 $i$，$(uv)q_i$ 与 $q_i$ 在 $i_i(X_i)$ 上相同，因而相等。极限泛性质给出 $uv=1_L$。

**(c)** 对自由广群、自由幺半群、自由交换群和自由交换幺半群，各有典范同构

$$
\mathcal F(\varinjlim X_i)\ \simeq\ \varinjlim \mathcal F(X_i),
$$

其中每次取相应范畴的自由对象和极限。这些范畴都有有向极限。可在代表元的共同后继级上定义乘法，有单位元或逆元时也在各级取对应的运算。如更换代表，移到更高一级后运算结果相同，且每个有限等式可在同一级检验。相容的同态逐代表定义极限同态。因而上述 (a)、(b) 的延拓、相容性与互逆证明在四种情形中均适用。

---
