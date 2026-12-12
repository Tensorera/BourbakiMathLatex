## 题面

设 F、G 是两个 Hausdorff 局部凸空间，其中 G 假设为拟完备的；设 u 是 F 到 G 中的连续线性映射；其转置 $^{t}u$ 是强连续的，故转置 $^{t}(^{t}u)$ 是 F' ' 到 G' ' 中的强连续且弱连续的线性映射。试证下列条件等价：

$\alpha)$ $u$ 把 $\mathbf{F}$ 的每个有界子集变为 $\mathbf{G}$ 中对 $\sigma(\mathbf{G},\mathbf{G}')$ 相对紧的子集。

$\beta)^{t}(^{t}u)$ 把 $\mathbf{F}^{\prime \prime}$ 映到 G 中。

$\gamma)\ ^{t}u$ 对拓扑 $\sigma(\mathrm{G}^{\prime},\mathrm{G})$ 与 $\sigma(\mathrm{F}^{\prime},\mathrm{F}^{\prime\prime})$ 连续。

$\delta)^{t}u$ 把 $\mathrm{G}'$ 的每个等度连续子集变为对 $\sigma (\mathbf{F}',\mathbf{F}'')$ 相对紧的集。

（利用下述事实：F 的每个有界子集在 $F''$ 中对 $\sigma(F'', F')$ 相对紧。为看出 $\delta$ 蕴含 $\gamma$，先考虑 G 完备的情形，并用 TVS，III，§3，第 6 号定理 2 的推论 1。为过渡到一般情形，把 G 嵌入其完备化空间，并注意 $F''$ 的每个点都在 F 的某个有界子集的闭包中（对拓扑 $\sigma(F'', F')$）。）

## 解答

记 $v={}^{t}u$。每个 $x''\in F''$ 按定义受 $F$ 的某个有界集 $B$ 上的一致收敛半范数控制；将 $B$ 改成绝对凸包并伸缩，由双极定理得 $x''\in\overline B^{\,\sigma(F'',F')}$。每个有界集也总在代数双对偶中有弱紧闭包，且闭包落在 $F''$。

由转置的弱连续性及这些紧闭包，$\alpha$ 给出 $u''x''\in G$，而 $\beta$ 使所有 $\overline B$ 的像成为 $G$ 中弱紧集，故给出 $\alpha$。对偶判据直接给出 $\beta\Leftrightarrow\gamma$。由 $\gamma$，$G'$ 的弱星紧极集在 $v$ 下有弱紧像，故有 $\delta$。

反之假设 $\delta$。在弱星紧极集 $P\subset G'$ 上，$v(P)$ 对 $\sigma(F',F)$ 紧。它的 $\sigma(F',F'')$ 闭包紧且仍在 $v(P)$ 内，因为后者对较粗的 $\sigma(F',F)$ 闭。因此二拓扑在该像上相同。遂对每个 $x''\in F''$，$y'\mapsto\langle x'',v(y')\rangle$ 在每个 $P$ 上弱星连续。完备化 $\widehat G$ 的正则对偶连续性判据（TVS III §3 定理 2 的推论 1）将该泛函表示为 $\widehat G$ 中的点。由第一段，它在 $\widehat G$ 中是某个有界绝对凸集 $u(B)$ 的弱闭包中的点；这样的闭包等于原拓扑闭包，并因 $G$ 拟完备而属于 $G$。故 $\beta$ 成立。

---
