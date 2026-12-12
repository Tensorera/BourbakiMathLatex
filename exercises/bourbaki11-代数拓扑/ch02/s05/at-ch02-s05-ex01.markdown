## 题面

设 G 是一个群胚，X 是一个集合，f 是从 Som(G) 到 X 的一个映射。

**a)** 证明存在一个对 $(K,\alpha)$，其中 K 是以 X 为顶点集的群胚，$\alpha: G \rightarrow K$ 是满足 $\mathrm{Som}(\alpha)=f$ 的群胚态射，且满足下列泛性质：对每个以 X 为顶点集的群胚 H 及每个态射 $\varphi:G\to H$（满足 $\mathrm{Som}(\varphi)=f$），存在唯一的群胚态射 $\psi:K\to H$ 使 $\alpha\circ\psi=\varphi$。（若 S 是一个集合，用 $S_{d}$ 表示一个以 S 为顶点集、其轨道与迷向群都化为单独一个元素的群胚。设 $G'$ 是族 $(\mathrm{G},\mathrm{X}_{\mathrm{d}})$ 的不交并群胚，设 $\varphi$ 与 $\psi$ 是从群胚 $\mathrm{Som}(\mathrm{G})_{\mathrm{d}}$ 到 $G'$ 的态射，分别满足 $\mathrm{Som}(\varphi)$ 是 $\mathrm{Som}(\mathrm{G})$ 到 $\mathrm{Som}(\mathrm{G}')$ 中的典范单射与 $\mathrm{Som}(\psi)=f$。令 $K=\mathrm{Coeg}(\varphi,\psi).$。）

**b)** 由此推出，对每个以 X 为顶点集的群胚 H，有从 $\operatorname{Hom}(G, f^{*}H)$ 到 $\operatorname{Hom}(K, H)$ 上的一个双射。

## 解答

**a)** 在固定对象集 $X$ 的范畴中，所求因子必须在对象上一律取恒等，等式的次序应为 $\psi\circ\alpha=\varphi$。取题示和群胚 $G\sqcup X_d$，再以两条离散群胚态射取余均衡子。可将它具体看成在 $X$ 上加进 $G$ 原有箭的形式像（端点由 $f$ 指定），并仅施加 $G$ 的单位和复合关系。其对象等同于把每个旧顶点 $a$ 与 $f(a)\in X$ 识别后的 $X$。给定 $\varphi$，在 $G$ 部分用 $\varphi$、在 $X_d$ 部分用对象恒等及相应单位箭，二者对两条离散态射等化，故由余均衡子的泛性质唯一因子化。若不限定 $\psi$ 的对象映射，唯一性可失败，例如 $G$ 为空而 $X$ 有至少两点；若 $f$ 满射，复合条件自动强制 $\psi$ 在对象上恒等。

**b)** 函子 $G\to f^*H$ 若在对象上为 $\mathrm{id}_{\operatorname{Som}G}$，等价于对象映射为 $f$ 的函子 $G\to H$，因为拉回群胚在一对对象间的箭就是 $H$ 在其像之间的箭。由 (a)，这又等价于对象恒等的函子 $K\to H$，给所求的固定对象 Hom 双射。若把两处都读成允许任意对象映射的通常 Hom，则字面命题失败：取 $G$ 单点离散、$X$ 两点、$H=X_d$，左侧一个元素，右侧四个元素。

---
