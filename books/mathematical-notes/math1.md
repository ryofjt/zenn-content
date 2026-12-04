---
title: "math1"
---

# これは何

https://zenn.dev/ryoaq/scraps/49d25b1a8a203e の続きです

# 射影による pushforward

$\mathcal{D}'_\Gamma$ は層をなす

$Z \subset X \times Y$: 閉集合
$\mathrm{pr}_X|_Z: Z \to X$ は proper とする
$\Gamma_Z(X \times Y, \mathcal{D}') \subset \mathcal{D}'(X \times Y)$ を $\mathrm{supp} \subset Z$ なものたちに相対位相を入れた空間とする
$\mathrm{pr}_{X, *}: \Gamma_Z(X \times Y, \mathcal{D}') \to \Gamma_{\mathrm{pr}_X(Z)}(X, \mathcal{D}')$ を

$$
(\mathrm{pr}_{X, *} u)(\varphi) = u(\chi_\varphi \mathrm{pr}_X^*\varphi) \quad (\varphi \in C^\infty_c(X))
$$

で定義する。ただし、$\chi_\varphi \in C^\infty_c(X \times Y)$ は $\mathrm{pr}_X^{-1}(\mathrm{supp} \varphi) \cap Z$ の近傍で $\equiv 1$。この定義は $\chi_\varphi$ に依らない。$\mathrm{pr}_{X, *}: \Gamma_Z(X \times Y, \mathcal{D}') \to \Gamma_{\mathrm{pr}_X(Z)}(X, \mathcal{D}')$ は連続

$\Gamma \subset T^*(X \times Y) \setminus \{0\}$: closed cone
$\pi(\Gamma) \subset Z \subset X \times Y$ は閉集合で、$\mathrm{pr}_X|_Z: Z \to X$ は proper とする
$\Gamma_Z(X \times Y, \mathcal{D}'_\Gamma) \subset \mathcal{D}'_\Gamma(X \times Y)$ を $\mathrm{supp} \subset Z$ なものたちに相対位相を入れた空間とする

$$
\mathrm{pr}_{X, *}\Gamma \coloneqq \{ (x, \xi) \in T^*X \setminus \{0\} \mid \exists y \in Y, (x, y, \xi, 0) \in \Gamma \}
$$

は closed cone
$\mathrm{pr}_{X, *}: \Gamma_Z(X \times Y, \mathcal{D}'_\Gamma) \to \Gamma_{\mathrm{pr}_X(Z)}(X, \mathcal{D}'_{\mathrm{pr}_{X, *}\Gamma})$ は連続

$x_0 \in X$ とする。closed cone $\Lambda \subset \mathbb{R}^n \setminus \{0\}$ は $\Lambda \cap (\mathrm{pr}_{X, *}\Gamma)_{x_0} = \emptyset$ とする。任意の $y_0 \in Y$ に対して、$(\Lambda \times \{0\}) \cap \Gamma_{(x_0, y_0)} = \emptyset$。開集合 $x_0 \in U_{y_0} \subset X$, $y_0 \in V_{y_0} \subset Y$ が存在して、$(\Lambda \times \{0\}) \cap \Gamma_{(x, y)} = \emptyset \ (x \in U_{y_0}, y \in V_{y_0})$。$Z_{x_0} \subset V_{y_1} \cup \cdots \cup V_{y_P}$ とする。$\psi_i \in C^\infty_c(V_{y_i})$ を $Z_{x_0}$ の近傍上 $\sum_{i = 1}^P \psi_i \equiv 1$ なるようにとる。開集合 $x_0 \in U \subset U_{y_1} \cap \cdots \cap U_{y_P}$ を $x \in U$ ならば $Z_x$ の近傍上 $\sum_{i = 1}^P \psi_i \equiv 1$ なるようにとる。$\varphi \in C^\infty_c(U)$ とする。$u \in \Gamma_Z(X \times Y, \mathcal{D}'_\Gamma)$ に対して、$\xi \in \Lambda$ ならば

$$
\begin{aligned}
  |\xi|^N |\widehat{\varphi \mathrm{pr}_*u}(\xi)| &= (2\pi)^{-n/2} |\xi|^N |\sum_{i = 1}^P u(\psi_i(y)\varphi(x)e^{-i\xi x})| \\
  &= (2\pi)^{m/2} |\xi|^N |\sum_{i = 1}^P \widehat{(\varphi \otimes \psi_i)u}(\xi, 0)| \\
  &\le (2\pi)^{m/2} \sum_{i = 1}^P \sup_{\xi \in \Lambda} |\xi|^N |\widehat{(\varphi \otimes \psi_i)u}(\xi, 0)|
\end{aligned}
$$

# Microlocal analysis へのメモ

https://webusers.imj-prg.fr/~pierre.schapira/LectNotes/MuShv.pdf

- Wave front set
- $\mathrm{SS}(F)$
- $\mathrm{Ch}(\mathcal{M})$
- $\mathrm{Ch}(\mathcal{M}) = \mathrm{SS}(F)$, Riemann$\text{--}$Hilbert 対応, 柏原の指数定理

# Kernel を用いた作用素

$K \in \mathcal{D}'(X \times Y) \simeq \mathcal{D}'(X) \hat{\otimes} \mathcal{D}'(Y) \simeq L_b(C^\infty_c(Y), \mathcal{D}'(X))$

$$
WF'(K) \coloneqq \{ (x, y, \xi, \eta) \mid (x, y, \xi, -\eta) \in WF(K) \}
$$

Closed cone $\Gamma \subset T^*Y \setminus \{0\}$ は $\Gamma \cap (0_X \circ WF'(K)) = \emptyset$ を満たすとする。閉集合 $\pi(\Gamma) \subset Z \subset Y$ は $\mathrm{pr}_X|_{\mathrm{supp} K \cap (X \times Z)}: \mathrm{supp} K \cap (X \times Z) \to X$ が proper だとする。$(WF'(K) \circ \Gamma) \cup (WF'(K) \circ 0_Z)$ は closed cone になる。連続な $\mathcal{K}: \Gamma_Z(Y, \mathcal{D}'_\Gamma) \to \Gamma_{\mathrm{supp} K \circ Z}(X, \mathcal{D}'_{(WF'(K) \circ \Gamma) \cup (WF'(K) \circ 0_Z)})$ が定まる

$$
\begin{aligned}
  \Gamma_Z(Y, \mathcal{D}'_\Gamma) \ni u &\mapsto 1 \otimes u \in \Gamma_{X \times Z}(X \times Y, \mathcal{D}'_{0_X \times \Gamma}) \\
  &\mapsto K \cdot (1 \otimes u) \in \Gamma_{\mathrm{supp} K \cap (X \times Z)}(X \times Y, \mathcal{D}'_{(WF(K) + (0_X \times \Gamma)) \cup WF(K) \cup (0_X \times \Gamma)}) \\
  &\qquad \simeq \Gamma_{\mathrm{supp} K \cap (X \times Z)}(X \times Y, \mathcal{D}'_{(WF(K)|_{X \times Z} + (0_X \times \Gamma)|_{\mathrm{supp} K}) \cup WF(K)|_{X \times Z} \cup (0_X \times \Gamma)|_{\mathrm{supp} K}}) \\
  &\mapsto \mathcal{K}u \in \Gamma_{\mathrm{supp} K \circ Z}(X, \mathcal{D}'_{(WF'(K) \circ \Gamma) \cup (WF'(K) \circ 0_Z)})
\end{aligned}
$$

# Closed cone に関する補題

$C \subset T^*X \times T^*Y$: closed cone

$\mathrm{pr}_{T^*X}|_C: C \to T^*X$ が proper $\Leftrightarrow$ $\mathrm{pr}_X|_{C \cap 0_{X \times Y}}: C \cap 0_{X \times Y} \to X$ が proper かつ $C \cap (0_X \times T^*Y) \subset 0_{X \times Y}$

$\Rightarrow$
$(x_n, y_n, 0, 0) \in C$ は $x_n \to x$ だとする。仮定から、部分列を取れば、$y_n \to y$。$(x, y, 0, \eta) \in C$ とする。$\eta \ne 0$ と仮定すると、$(x, y, 0, n\eta) \in C$ は収束部分列をもたず、矛盾する

$\Leftarrow$
$(x_n, y_n, \xi_n, \eta_n) \in C$ は $x_n \to x$ かつ $\xi_n \to \xi$ とする。$n$ を固定して、$(x_n, y_n, \xi_n / m, \eta_n / m) \in C$ を考えると、$(x_n, y_n, 0, 0) \in C$。よって、$y_n \to y$ として良い。$|\eta_n| \to \infty$ と仮定する。$\eta_n / |\eta_n| \to \beta$ として良い。$(x_n, y_n, \xi_n / |\eta_n|, \eta_n / |\eta_n|) \in C$ を考えると、$(x, y, 0, \beta) \in C \cap (0_X \times T^*Y)$ だが、$|\beta| = 1$ なので矛盾する

# 記法の整理

$K \in \mathcal{D}'(X \times Y)$

$$
\widetilde{WF}'(K) \coloneqq WF'(K) \cup (\mathrm{supp} K \times \{0\})
$$

Closed cone $\tilde{\Gamma} \subset T^*Y$ は $\mathrm{pr}_{T^*X}|_{\widetilde{WF}'(K) \cap (T^*X \times \tilde{\Gamma})}: \widetilde{WF}'(K) \cap (T^*X \times \tilde{\Gamma}) \to T^*X$ が proper だとする。$\widetilde{WF}'(K) \circ \tilde{\Gamma}$ は closed cone になる。連続な

$$
\mathcal{K}: \mathcal{D}'_{\tilde{\Gamma}}(Y) \to \mathcal{D}'_{\widetilde{WF}'(K) \circ \tilde{\Gamma}}(X)
$$

が定まる。ただし、$\mathcal{D}'_{\tilde{\Gamma}}(Y) \coloneqq \Gamma_{\tilde{\Gamma} \cap 0_Y}(Y, \mathcal{D}'_{\tilde{\Gamma} \cap (T^*Y \setminus \{0\})})$

$K$ は線形写像 $\mathcal{K}: C^\infty_c(Y) \to \mathcal{D}'(X)$ とみなせるが

$$
\mathcal{K}: \varinjlim_{\Gamma \text{ s.t. } \mathrm{pr}_{T^*X}|_{\widetilde{WF}'(K) \cap (T^*X \times \tilde{\Gamma})} \text{ is proper}} \mathcal{D}'_{\tilde{\Gamma}}(Y) \to \mathcal{D}'(X)
$$

は一意的な連続拡張になっている

# 合成

$K \in \mathcal{D}'(X \times Y)$, $L \in \mathcal{D}'(Y \times Z)$

$\mathrm{pr}_{T^*X \times T^*Z}|_{(\widetilde{WF}'(K) \times T^*Z) \cap (T^*X \times \widetilde{WF}'(L))}: (\widetilde{WF}'(K) \times T^*Z) \cap (T^*X \times \widetilde{WF}'(L)) \to T^*X \times T^*Z$ は proper とする。これは、$\mathrm{pr}_{X \times Z}|_{(\mathrm{supp} K \times Z) \cap (X \times \mathrm{supp} L)}: (\mathrm{supp} K \times Z) \cap (X \times \mathrm{supp} L) \to X \times Z$ が proper かつ $(0_X \circ WF'(K)) \cap (WF'(L) \circ 0_Z) = \emptyset$ と同値。このとき、$K \circ L \in \mathcal{D}'(X \times Z)$ が定まり

$$
\widetilde{WF}'(K \circ L) \subset \widetilde{WF}'(K) \circ \widetilde{WF}'(L)
$$

Closed cone $\tilde{\Gamma} \subset T^*Z$ は

$$
\begin{aligned}
  \mathrm{pr}_{T^*Y}|_{\widetilde{WF}'(L) \cap (T^*Y \times \tilde{\Gamma})}&: \widetilde{WF}'(L) \cap (T^*Y \times \tilde{\Gamma}) \to T^*Y \\
  \mathrm{pr}_{T^*X}|_{\widetilde{WF}'(K) \cap (T^*X \times (\widetilde{WF}'(L) \circ \tilde{\Gamma}))}&: \widetilde{WF}'(K) \cap (T^*X \times (\widetilde{WF}'(L) \circ \tilde{\Gamma})) \to T^*X
\end{aligned}
$$

の 2 つが proper だとする。このとき、$\mathrm{pr}_{T^*X}|_{(\widetilde{WF}'(K) \circ \widetilde{WF}'(L)) \cap (T^*X \times \tilde{\Gamma})}: (\widetilde{WF}'(K) \circ \widetilde{WF}'(L)) \cap (T^*X \times \tilde{\Gamma}) \to T^*X$ は自動的に proper

$$
\begin{aligned}
  \mathcal{L}&: \mathcal{D}'_{\tilde{\Gamma}}(Z) \to \mathcal{D}'_{\widetilde{WF}'(L) \circ \tilde{\Gamma}}(Y) \\
  \mathcal{K}&: \mathcal{D}'_{\widetilde{WF}'(L) \circ \tilde{\Gamma}}(Y) \to \mathcal{D}'_{\widetilde{WF}'(K) \circ \widetilde{WF}'(L) \circ \tilde{\Gamma}}(X)
\end{aligned}
$$

が定まり、合成は $K \circ L$ の定める作用素と一致する

# Pullback の kernel 表示

$f: X \to Y$: $C^\infty$ 級
$\delta(y - f(x)) \coloneqq (y - f(x))^*\delta \in \mathcal{D}'(X \times Y)$ は

$$
\begin{aligned}
  WF(\delta(y - f(x))) &\subset \{ (x, f(x), -df^*_x\eta, \eta) \mid \eta \ne 0 \} \\
  WF'(\delta(y - f(x))) &\subset \{ (x, f(x), df^*_x\eta, \eta) \mid \eta \ne 0 \} \\
  WF'(\delta(y - f(x))) \circ 0_Y &= \emptyset \\
  0_X \circ WF'(\delta(y - f(x))) &\subset \{ (y, \eta) \in T^*Y \setminus \{0\} \mid \exists x \in f^{-1}(y), df^*_x\eta = 0 \}
\end{aligned}
$$

を満たす。$\delta(y - f(x))$ が定める作用素を $u \in C^\infty_c(Y)$ に適用すると

$$
\begin{aligned}
  \varphi &\mapsto \delta(y - f(x))(\varphi \otimes u) \\
  &= (2\pi)^{-m/2} \int d\eta \, \hat{\delta}(\eta) \int e^{i\eta(y - f(x))}\varphi(x)u(y) \, dxdy \\
  &= (2\pi)^{-m} \int d\eta \int e^{i\eta(y - f(x))}\varphi(x)u(y) \, dxdy \\
  &= (2\pi)^{-m/2} \int d\eta \int e^{-i\eta f(x)}\varphi(x)\hat{u}(-\eta) \, dx \\
  &= \int \varphi(x)u(f(x)) \, dx
\end{aligned}
$$

よって、$f^*$ の kernel は $\delta(y - f(x))$

Closed cone $\tilde{\Gamma} \subset T^*Y$ が $f^{-1}\tilde{\Gamma} \cap N_f \subset 0_X$ を満たせば

$$
f^*: \mathcal{D}'_{\tilde{\Gamma}}(Y) \to \mathcal{D}'_{f^*\tilde{\Gamma}}(X)
$$

が定まる。ただし、$f^*\tilde{\Gamma} \coloneqq df^*(f^{-1}\tilde{\Gamma})$

# Pushforward

$f: X \to Y$: $C^\infty$ 級
$\delta(y - f(x)) \in \mathcal{D}'(Y \times X)$ は

$$
\begin{aligned}
  WF(\delta(y - f(x))) &\subset \{ (f(x), x, \eta, -df^*_x\eta) \mid \eta \ne 0 \} \\
  WF'(\delta(y - f(x))) &\subset \{ (f(x), x, \eta, df^*_x\eta) \mid \eta \ne 0 \} \\
  WF'(\delta(y - f(x))) \circ 0_X &\subset \{ (y, \eta) \in T^*Y \setminus \{0\} \mid \exists x \in f^{-1}(y), df^*_x\eta = 0 \} \\
  0_Y \circ WF'(\delta(y - f(x))) &= \emptyset
\end{aligned}
$$

を満たす

$\tilde{\Gamma} \subset T^*X$ は $f: \tilde{\Gamma} \cap 0_X \to Y$ が proper とする。$\delta(y - f(x)) \in \mathcal{D}'(Y \times X)$ が定める $f_*: \mathcal{D}'_{\tilde{\Gamma}}(X) \to \mathcal{D}'_{f_*\tilde{\Gamma}}(Y)$ を pushforward という。ただし

$$
f_*\tilde{\Gamma} \coloneqq \{ (y, \eta) \in T^*Y \mid \exists x \in f^{-1}(y), df^*_x\eta \in \tilde{\Gamma}_x \}
$$

以前に定義した射影による pushforward と整合的

$u \in C^\infty_c(X)$, $\varphi \in C^\infty_c(Y)$ ならば

$$
(f_*u)(\varphi) = \delta(y - f(x))(\varphi \otimes u) = (f^* \varphi)(u)
$$

# Pushforward の例

$i: \mathbb{R} \ni x \mapsto (x, 0) \in \mathbb{R}^2$ とすると

$$
i_* = \cdot \otimes \delta
$$

$u, \varphi, \psi \in C^\infty_c(\mathbb{R})$ とすると

$$
(i_*u)(\varphi \otimes \psi) = u(i^*(\varphi \otimes \psi)) = \psi(0)u(\varphi) = (u \otimes \delta)(\varphi \otimes \psi)
$$

# $\delta(f)$

$f: X \to \mathbb{R}^m$ は、$df_{x, *} \ (x \in f^{-1}(0))$ が全射とする。$\delta(f) \coloneqq f^*\delta$ が定義できる。$N \coloneqq f^{-1}(0)$ は閉部分多様体だが、$0 \to TN \to TX|_N \to (f|_N)^{-1}T(\mathbb{R}^m) \to 0$ は完全だから、$N$ 上の density $\sigma_{N}$ で

$$
f^*|dy| \cdot \sigma_N = |dx|
$$

を満たすものが一意的に存在する

$$
\delta(f)(\varphi) = \int \varphi|_N \sigma_N
$$

局所的に考えれば、$i: \mathbb{R}^{n + m} \ni (x, y) \mapsto y \in \mathbb{R}^m$ に対して、$(i^*\delta)(\varphi) = \int \varphi(x, 0) \, dx$ を示せば良いが

$$
(i^*\delta)(\varphi) = \delta(i_*\varphi) = \delta(\int \varphi(x, y) \, dx) = \int \varphi(x, 0) \, dx
$$

# $yu = 0$ ならば $u = v \otimes \delta$

$u \in \mathcal{D}'(\mathbb{R}^2)$ は $yu = 0$ を満たすとする。$\mathrm{supp} u \subset \mathbb{R} \times \{0\}$ だから、$v(\varphi) \coloneqq u(\varphi \otimes 1) \in \mathcal{D}'(\mathbb{R})$ が定まる

$$
\begin{aligned}
  u(\varphi \otimes \psi) &= u(\varphi \otimes (\psi(0) + y \int_0^1 \psi'(ty) \, dt)) \\
  &= \psi(0)u(\varphi \otimes 1) \\
  &= (v \otimes \delta)(\varphi \otimes \psi)
\end{aligned}
$$

よって、$u = v \otimes \delta$

# 自由スカラー場

$V \coloneqq (\mathbb{R}^d, dx_0^2 - dx_1^2 - \cdots - dx_{d - 1}^2)$
$\mathcal{F} \coloneqq C^\infty(V, \mathbb{R})$
$m > 0$

$$
L \coloneqq \left\{ \frac{1}{2} |d\varphi|^2 - \frac{m^2}{2} \varphi^2 \right\} |dx|
$$

$$
\begin{aligned}
  \delta L &= - \langle d \delta \varphi, d \varphi \rangle |dx| - m^2 \varphi \delta \varphi |dx| \\
  &= - d \delta \varphi \wedge * d \varphi - m^2 \varphi \delta \varphi |dx| \\
  &= - d (\delta \varphi \wedge * d \varphi) - \delta \varphi \wedge d * d \varphi - m^2 \varphi \delta \varphi |dx|
\end{aligned}
$$

$$
\underline{D} L = - \delta \varphi (\square + m^2) \varphi |dx|
$$

$$
\gamma = \delta \varphi \wedge * d \varphi
$$

$$
\omega = \delta \gamma = -\delta \varphi \wedge \delta * d \varphi \in \Omega^{2, |-1|}(\mathcal{F} \times V)
$$

# 解の空間

$$
\mathrm{Sol} \coloneqq \{ \Phi \in \mathcal{F} \mid (\square + m^2)\Phi = 0 \}
$$

$\mathrm{Sol} \times V$ 上 $d\tilde{\omega} = 0$ だから、$\Sigma$ を (空でない) 連結閉な spacelike 超曲面とすると

$$
\int_\Sigma \omega \in \Omega^2(\mathrm{Sol})
$$

は $\Sigma$ に依らない。各 $\Phi \in \mathrm{Sol}$ に対して

$$
[-, -]: T_\Phi\mathrm{Sol} \times T_\Phi\mathrm{Sol} \simeq \mathrm{Sol} \times \mathrm{Sol} \ni (\varphi_1, \varphi_2) \mapsto -\int_\Sigma *(\varphi_1 d\varphi_2 - \varphi_2 d\varphi_1) \in \mathbb{R}
$$

が定まるが、$\Phi$ に依らない。反転を伴う Fourier 変換を使うと

$$
\begin{aligned}
  &\{ \varphi \in \mathcal{S}'(V, \mathbb{R}) \mid (\square + m^2)\varphi = 0 \} \\
  &\quad \simeq \{ \psi \in \mathcal{S}'(V, \mathbb{C}) \mid \psi(-p) = \overline{\psi(p)}, (-p^2 + m^2)\psi = 0 \} \quad (\psi = \mathcal{F}\varphi(-p)) \\
  &\quad \simeq \{ f \in \mathcal{S}'(\mathcal{O}_m, \mathbb{C}) \mid f(-p) = \overline{f(p)} \}
\end{aligned}
$$

以降は、部分集合 $H \coloneqq \{ L^2(\mathcal{O}_m, \mathbb{C}) \mid f(-p) = \overline{f(p)} \}$ を考察する

# $H$ での $[-, -]$ の記述

$f_1, f_2 \in H$ とする

$$
\begin{aligned}
  \psi_i(\alpha) &= \int_{p \in \mathcal{O}_m} f_i(p)\alpha(p) \, d\mu(p) \\
  \varphi_i(u) &= (2\pi)^{-d/2} \int_{x, p \in \mathcal{O}_m} f_i(p)u(x)e^{-ipx} \, dx d\mu(p)
\end{aligned}
$$

$WF(\varphi_i) \subset V \times \{ v \in V \setminus \{0\} \mid v^2 = 0 \}$ を示す。$\rho \in C^\infty_c(V)$ に対して

$$
|\widehat{\rho\varphi_i}(q)| \le (2\pi)^{-d} \int_{x, p \in \mathcal{O}_m} f_i(p)\rho(x)e^{-i(q + p)x} \, dx d\mu(p)
$$

$q_0 \in V \setminus \{0\}$ は $q_0^2 \ne 0$ とする。ある $\varepsilon > 0$ と open cone $q_0 \in U \subset V \setminus \{0\}$ が存在して、$p \in \mathcal{O}_m$ が十分大きければ、$|q - p| \ge \varepsilon|q| \ (q \in U)$ を示せば良い。($\mathcal{O}_0$ に近い) open cone $C \subset V \setminus \{0\}$ が存在して、$q_0 \ne C$ かつ $p \in \mathcal{O}_m$ が十分大きければ $p \in C$。$\varepsilon > 0$ と 開集合 $q_0 \in S \subset S^{d - 1}$ が存在して、$|S - C| \ge \varepsilon$。$U \coloneqq \mathbb{R}_{>0} \cdot S$ とすれば良い

$p = (p_0, p')$, $x = (t, x')$ とすると

$$
\varphi_i|_{t = 0}(v) = \varphi_i(\delta \otimes v) = (2\pi)^{-d/2} \int_{x', p \in \mathcal{O}_m} f_i(p)v(x')e^{ip'x'} \, dx' d\mu(p)
$$

$$
\partial_t\varphi_i(u) = -(2\pi)^{-d/2}i \int_{x, p \in \mathcal{O}_m} p_0 f_i(p)u(x)e^{-ipx} \, dx d\mu(p)
$$

$$
WF(\partial_t\varphi_i) \subset WF(\varphi_i) \subset V \times \{ v \in V \setminus \{0\} \mid v^2 = 0 \}
$$

$$
(\partial_t\varphi_i|_{t = 0})(v) = -(2\pi)^{-d/2}i \int_{x', p \in \mathcal{O}_m} p_0 f_i(p)v(x')e^{ip'x'} \, dx' d\mu(p)
$$

$E(p') \coloneqq \sqrt{m^2 + p'^2}$ とすると、$\mathcal{O}_m^\pm \simeq \{ p' \in \mathbb{R}^{d - 1} \}$ によって $d\mu(p) = \frac{dp'}{2E}$

$$
\begin{aligned}
  \widehat{\varphi_i|_{t = 0}}(\beta) &= (2\pi)^{-1/2} \int_{p \in \mathcal{O}_m} f_i(p)\beta(p') \, d\mu(p) \\
  \widehat{\partial_t\varphi_i|_{t = 0}}(\beta) &= -(2\pi)^{-1/2}i \int_{p \in \mathcal{O}_m} p_0 f_i(p)\beta(p') \, d\mu(p)
\end{aligned}
$$

$$
\begin{aligned}
  \widehat{\varphi_i|_{t = 0}} &= (2\pi)^{-1/2} \frac{1}{2E} [f_i(E, p') + f_i(-E, p')] \in L^2(Edp') \\
  \widehat{\partial_t\varphi_i|_{t = 0}} &= -(2\pi)^{-1/2} \frac{i}{2} [f_i(E, p') - f_i(-E, p')] \in L^2\left(\frac{dp'}{E}\right)
\end{aligned}
$$

$$
\begin{aligned}
  &\int_{t = 0} *(\varphi_1|_{t = 0} \, d\varphi_2|_{t = 0}) \\
  &\quad = \int_{x'} \varphi_1|_{t = 0} \, \partial_t\varphi_2|_{t = 0} \, dx' \\
  &\quad = \int_{p'} \widehat{\varphi_1|_{t = 0}}(p')\widehat{\partial_t\varphi_2|_{t = 0}}(-p') \, dp' \\
  &\quad = -\frac{i}{8\pi} \int_{p'} \frac{1}{E} [f_1(E, p') + f_1(-E, p')] [f_2(E, -p') - f_2(-E, -p')] dp' \\
  &\quad = -\frac{i}{8\pi} \int_{p'} \frac{1}{E} [f_1(E, p')f_2(E, -p') - f_1(E, p')f_2(-E, -p') \\
  &\qquad + f_1(-E, p')f_2(E, -p') - f_1(-E, p')f_2(-E, -p')] \, dp'
\end{aligned}
$$

$$
\begin{aligned}
  &[\varphi_1, \varphi_2] \\
  &\quad = -\int *(\varphi_1|_{t = 0} \, d\varphi_2|_{t = 0} - \varphi_2|_{t = 0} \, d\varphi_1|_{t = 0}) \\
  &\quad = \frac{i}{4\pi} \int_{p'} \frac{1}{E} [-f_1(E, p')f_2(-E, -p') + f_1(-E, p')f_2(E, -p')] \, dp' \\
  &\quad = \frac{i}{2\pi} \int_{p \in \mathcal{\mathcal{O}_m^+}} [-f_1(p)f_2(-p) + f_1(-p)f_2(p)] \, d\mu(p) \\
  &\quad = \frac{1}{\pi} \int_{p \in \mathcal{\mathcal{O}_m^+}} \mathrm{Im}(f_1\bar{f_2}) \, d\mu(p)
\end{aligned}
$$

# 対称積のスペクトル測度

$V$: 有限次元 $\mathbb{R}$ 線形空間
$\pi_i(v) = \int_\xi e^{i\langle \xi, v \rangle} dE_i \ (i = 1, 2)$: $V$ のユニタリ表現
$\pi_1 \boxtimes \pi_2$ のスペクトル測度は $(E_1 \boxtimes E_2)(A \times B) = E_1(A) \otimes E_2(B)$ を満たす

$$
\begin{aligned}
  \langle (\pi_1(v) \otimes \pi_2(v))(f_1 \otimes f_2), g_1 \otimes g_2 \rangle &= \int_{\xi_1} e^{i\langle \xi_1, v \rangle} d(E_1)_{f_1, g_1} \int_{\xi_2} e^{i\langle \xi_2, v \rangle} d(E_2)_{f_2, g_2} \\
  &= \int_{\xi_1, \xi_2} e^{i\langle \xi_1 + \xi_2, v \rangle} d(E_1 \boxtimes E_2)_{f_1 \otimes g_1, f_2 \otimes g_2} \\
  &= \int_\xi e^{i\langle \xi, v \rangle} d(s_*(E_1 \boxtimes E_2))_{f_1 \otimes g_1, f_2 \otimes g_2}
\end{aligned}
$$

ただし、$s: V \times V \xrightarrow{+} V$。よって、$\pi_1 \otimes \pi_2$ のスペクトル測度 $E_1 \otimes E_2$ に対して

$$
E_1 \otimes E_2 = s_*(E_1 \boxtimes E_2)
$$

$\mathrm{supp}(E_1 \otimes E_2) = \overline{\mathrm{supp} E_1 + \mathrm{supp} E_2}$。同様にして、$V$ のユニタリ表現 $\pi(v) = \int_\xi e^{i\langle \xi, v \rangle} dE$ に対して

$$
\mathrm{supp}(S^n E) = \overline{\underbrace{\mathrm{supp} E + \cdots + \mathrm{supp} E}_n}
$$

# $\mathcal{S}_m$ の等質空間としての記述

https://zenn.dev/link/comments/6cc59876307ee9

$d \ge 3$, $m > 0$ とする

$$
\mathcal{S}_m \coloneqq \{ v \in V \mid v^2 = -m^2 \}
$$

$SO_0(V) \curvearrowright \mathcal{S}_m$ は推移的なことを示す。$v \in \mathcal{S}_m$ とする。$SO(d - 1)$ を作用させると、$v = (v_0, \sqrt{v_0^2 + m^2}, 0)$ として良い。さらに

$$
\begin{pmatrix}
  \mathrm{cosh}t & -\mathrm{sinh}t \\
-\mathrm{sinh}t & \mathrm{cosh}t \end{pmatrix} \in SO^+(1, 1) \quad (\mathrm{tanh}t = \frac{v_0}{\sqrt{v_0^2 + m^2}})
$$

を作用させると、$(0, m, 0, \dots, 0)$ に移る。$(0, m, 0, \dots, 0)$ の固定部分群は $SO_0(1, d - 2)$ だから

$$
\mathcal{S}_m \simeq SO_0(1, d - 1) / SO_0(1, d - 2)
$$

# 振動積分

$a(x, y): \mathbb{R}^n \times \mathbb{R}^m \to \mathbb{C}$ が $a(x, y) \in \mathcal{A}^{s, t}$ とは

$$
|\partial^\alpha a(x, y)| \le C_\alpha (1 + |x|)^s(1 + |y|)^t \quad (\alpha \in \mathbb{Z}_{\ge 0}^2)
$$

振動積分を

$$
\int_\mathrm{Os} e^{ixy} a(x, y) \, dxdy \coloneqq \lim_{\varepsilon \to +0} \int \varphi_\varepsilon(x, y) e^{ixy} a(x, y) \, dxdy
$$

で定義する。ただし、$\varphi \in \mathcal{S}(\mathbb{R}^{n + m})$ は $\varphi(0) = 1$ を満たすとし、$\varphi_\varepsilon(z) \coloneqq \varphi(\varepsilon z)$ とおく。振動積分は $\varphi$ の取り方に依らない

$L \coloneqq \frac{1}{1 + |x|^2 + |y|^2}(1 - \sum_i \partial_{x_i}^2 - \sum_j \partial_{y_j}^2)$ とすれば

$$
\begin{aligned}
  \int \varphi_\varepsilon(x, y) e^{ixy} a(x, y) \, dxdy &= \int L^N(e^{ixy}) \varphi_\varepsilon(x, y) a(x, y) \, dxdy \\
  &= \int e^{ixy} (L^*)^N(\varphi_\varepsilon(x, y) a(x, y)) \, dxdy \\
  &\xrightarrow{\varepsilon \to +0} \int e^{ixy} (L^*)^N(a(x, y)) \, dxdy
\end{aligned}
$$

$L^* = (1 - \sum_i \partial_{x_i}^2 - \sum_j \partial_{y_j}^2)\frac{1}{1 + |x|^2 + |y|^2}$ に注意

# Fourier 変換と振動積分

$u \in \mathcal{S}(\mathbb{R}^n)$ とすると

$$
\begin{aligned}
  \int e^{iy\xi} \, d\xi \int e^{-ix\xi} u(x) \, dx &= \int_{\mathcal{Os}} e^{-ix\xi} \underbrace{u(x) e^{iy\xi}}_{\mathcal{A}^{-\infty, 0}} \, dx d\xi \\
  &= \lim_{\varepsilon \to +0} \int \varphi_\varepsilon(\xi) e^{-ix\xi} u(x) e^{iy\xi} \, dx d\xi \\
  &= \lim_{\varepsilon \to +0} \varepsilon^{-n} \int u(x) \, dx \int \varphi(\xi) e^{\frac{i}{\varepsilon}(y - x)\xi} \, d\xi \\
  &= \lim_{\varepsilon \to +0} \int u(y - \varepsilon z) \, dz \int \varphi(\xi) e^{iz\xi} \, d\xi \\
  &= u(y) \int \varphi(\xi) e^{iz\xi} \, d\xi dz \\
\end{aligned}
$$

ただし、$\varphi \in \mathcal{S}(\mathbb{R}^n)$ は $\varphi(0) = 1$ を満たすとする。$C \coloneqq \int \varphi(\xi) e^{iz\xi} \, d\xi dz = \int_\mathrm{Os} e^{iz\xi} \, d\xi dz$ は $\varphi$ に依らない。$\varphi(\xi) = e^{-|\xi|^2}$ などで計算すれば、$C = (2\pi)^n$ がわかる

# Wightman の公理を満たすモデル

https://zenn.dev/link/comments/85b993ae05292a

https://zenn.dev/link/comments/98f3bdb80d8a33

$V$: 符号 $(1, d - 1)$ の Minkowski 空間
$G \coloneqq \mathrm{Spin}(V)$
$P \coloneqq G \ltimes V$

$\rho: G \curvearrowright \mathbb{R}$: 自明表現
$\mathcal{R} = P \times_G \rho = V \times \mathbb{R}$

$P \to SO_0(V) \ltimes V \curvearrowright V$ から $P \curvearrowright H = \{ h \in L^2(\mathcal{O}_m, \mathbb{C}) \mid h(-p) = \overline{h(p)} \}$ が誘導される

$$
\begin{aligned}
  (\Lambda, a)h &= (2\pi)^{-d/2} \int \tilde{h}(\Lambda^{-1}(x - a))e^{ipx} \, dx \quad (\tilde{h}(x) = (2\pi)^{-d/2} \int h(p)e^{-ipx} \, dp) \\
  &= (2\pi)^{-d/2} e^{ipa} \int \tilde{h}(\Lambda^{-1}x)e^{ipx} \, dx \\
  &= (2\pi)^{-d/2} e^{ipa} \int \tilde{h}(x)e^{i(\Lambda^{-1}p)x} \, dx \\
  &= e^{ipa}h(\Lambda^{-1}p)
\end{aligned}
$$

$I: H \to H$ を

$$
Ih(p) = \begin{cases}
  ih(p) &\quad (p \in \mathcal{O}_m^+) \\
  -ih(p) &\quad (p \in \mathcal{O}_m^-)
\end{cases}
$$

で定める。$H_\pm = L^2(\mathcal{O}_m^\pm, \mathbb{C})$。$H_+$ 上の Hermite 形式

$$
(h_1, h_2) = \frac{i}{2} [h_1(p), \overline{h_2(-p)}] = \frac{1}{4\pi} \int_{p \in \mathcal{O}_m^+} h_1(p)\overline{h_2(p)} \, d\mu(p)
$$

は正定値。$I$ は $P$ 同変だから、$P \curvearrowright H_+$ が誘導される。さらに、$U: P \curvearrowright \mathcal{H} \coloneqq \widehat{\bigoplus}_{n = 0}^\infty S^n H_+$ が誘導される。$D_+ \coloneqq \mathcal{S}(\mathcal{O}_m^+, \mathbb{C}) \subset H_+$ とする。$\mathcal{D} \coloneqq \bigoplus_{n = 0}^\infty S^n D_+ \subset \mathcal{H}$ と定義し、$\Omega \coloneqq 1 \in \mathcal{D}$ とする

$\varphi: \mathcal{S}(\mathcal{R}) \to \mathrm{End}(\mathcal{D})$ を

$$
\varphi(f) \coloneqq \varepsilon_{k_f} + \iota_{(\cdot, k_f)}
$$

で定義する。ただし、$k_f \coloneqq \mathcal{F}f(-p)|_{\mathcal{O}_m^+} \in D_+$。まず、$\varphi$ が $P$ 同変なことは

$$
\begin{aligned}
  k_{(\Lambda, a)f} &= (2\pi)^{-d/2} \int f(\Lambda^{-1}(x - a))e^{ipx} \, dx \\
  &= e^{ipa} \mathcal{F}f(-\Lambda^{-1}p) \\
  &= (\Lambda, a)k_f
\end{aligned}
$$

から従う

(2) $\varphi(f)$ は symmetric operator

$$
\varphi(f)^* = \iota_{(\cdot, k_f)} + \varepsilon_{k_f} = \varphi(f)
$$

${}$(3) $\mathcal{D}$ は $\varphi(f_1) \cdots \varphi(f_n)\Omega$ で生成される

$\{ k_f \mid f \in \mathcal{S}(\mathcal{R}) \} \otimes \mathbb{C} = D_+$ から従う

(1) $U|_V$ の同時スペクトル $\sigma(U) \subset V^*$ は

$$
\langle \sigma(U), \overline{V}_+ \rangle \ge 0
$$

$\sigma(U) \subset \overline{V}_+$ を示せば良い。$U_1: P \curvearrowright H_+$ は

$$
\begin{aligned}
  (U_1(a)h_1, h_2) &= \frac{1}{4\pi} \int_{p \in \mathcal{O}_m^+} e^{ipa}h_1(p)\overline{h_2(p)} \, d\mu(p) \\
  &= \int_{p \in \mathcal{O}_m^+} e^{ipa} \, dE_{h_1, h_2}
\end{aligned}
$$

ただし、$H_+$ 上の射影に値をとる $\mathcal{O}_m^+$ 上のスペクトル測度 $E$ を

$$
E(A)h \coloneqq h|_A \quad (h \in H^+)
$$

で定義する。$\mathrm{supp} \, U_1 = \mathcal{O}_m^+$。$U_n: P \curvearrowright S^n H_+$ の台は

$$
\mathrm{supp} \, U_n = \begin{cases}
  \{0\} &\quad (n = 0) \\
  \mathcal{O}_m^+ &\quad (n = 1) \\
  \underbrace{\mathcal{O}_m^+ + \cdots + \mathcal{O}_m^+}_n = \{ p \in V \mid p_0 > 0, p^2 \ge n^2m^2 \} &\quad (n \ge 2)
\end{cases}
$$

最後の等号を示す。まず、$\subset$ を示す。$p_1, \dots, p_n \in \mathcal{O}_m^+$ とすると

$$
p_ip_j = p_i^0p_j^0 - p_i'p_j' \ge \sqrt{\|p_i'\|^2 + m^2}\sqrt{\|p_j'\|^2 + m^2} - \|p_i'\|\|p_j'\| \ge m^2
$$

よって $(p_1 + \cdots + p_n)^2 \ge n^2m^2$。次に、$\supset$ を示す。$p \in V$ は $p_0 > 0$ かつ $p^2 \ge n^2m^2$ とする。$\Lambda \in SO_0(V)$ が存在して

$$
\Lambda p = (\sqrt{p^2}, 0)
$$

$p_1', \dots, p_n' \in \mathbb{R}^{d - 1}$ を $p_1 + \cdots + p_n = 0$ かつ $\|p_i'\| = \sqrt{p^2 / n^2 - m^2}$ にとる。$p_i \coloneqq (\sqrt{p^2} / n, p_i') \in \mathcal{O}_m^+$ とすると

$$
p = \Lambda^{-1}(\sqrt{p^2}, 0) = \sum_{i = 1}^n \Lambda^{-1}p_i
$$

総合すると

$$
\mathrm{supp} \, U = \{0\} \sqcup \mathcal{O}_m^+ \sqcup \{ p \in V \mid p_0 > 0, p^2 \ge 4m^2 \} \subset \overline{V}_+
$$

${}$(4) $f, g \in \mathcal{S}(\mathcal{R})$ が $\mathrm{supp} f - \mathrm{supp} g \subset V_\mathrm{space} = \{ v \in V \mid v^2 < 0 \}$ ならば

$$
[\varphi(f), \varphi(g)] = 0
$$

$$
\begin{aligned}
  [\varphi(f), \varphi(g)] &= [\iota_{(\cdot, k_f)}, \varepsilon_{k_g}] + [\varepsilon_{k_f}, \iota_{(\cdot, k_g)}] \\
  &= (k_g, k_f) - (k_f, k_g) \\
  &= \frac{1}{4\pi} \int_{p \in \mathcal{O}_m^+, x, y} f(x)g(y)[e^{-ip(x - y)} - e^{ip(x - y)}] \, d\mu(p)dxdy \\
  &= \frac{1}{4\pi} \int_{p \in \mathcal{O}_m^+, z} F(z)[e^{-ipz} - e^{ipz}] \, d\mu(p)dz \quad (F \coloneqq (x - y)_*(f(x)g(y)))
\end{aligned}
$$

https://zenn.dev/ryoaq/books/mathematical-notes/viewer/math3#%E5%89%8D%E9%80%B2%E5%9F%BA%E6%9C%AC%E8%A7%A3%E3%81%AE-%E3%81%AB%E3%82%88%E3%82%8B%E8%A1%A8%E7%A4%BA

$\Delta_+(x, m^2) \coloneqq (2\pi)^{-d/2} \int_{\mathcal{O}_m^+} e^{-ipx} \, d\mu(p)$ を使えば、$\Delta_+(x, m^2) - \Delta_+(-x, m^2)$ が $V_\mathrm{space}$ 上で消えることを示せば良い。$E_+(x, m^2) = i(2\pi)^{-d/2 + 1} \theta(x_0) (\Delta_+(x, m^2) - \Delta_+(-x, m^2))$ だから

$$
i(2\pi)^{-d/2 + 1} (\Delta_+(x, m^2) - \Delta_+(-x, m^2)) = E_+(x, m^2) - E_+(-x, m^2)
$$

よって、$\mathrm{supp} E_+(x, m^2) \subset \overline{V}_+$ から従う

# 平行移動不変な超関数

$u \in \mathcal{D}'(\mathbb{R}^2)$ は $y$ 方向に平行移動不変 $\Leftrightarrow$ $\partial_y u = 0$ とする。$v \in \mathcal{D}'(\mathbb{R})$ が一意的に存在して

$$
u = \mathrm{pr}_x^*v
$$

$\rho \in C^\infty_c(\mathbb{R})$ で $\int \rho \, dy = 1$ なものを固定する

$$
v \coloneqq u(\cdot \otimes \rho)
$$

が条件を満たすことを示す。$\varphi \in C^\infty_c(\mathbb{R}^2)$ とする

$$
j(x, y) \coloneqq \varphi(x, y) - (\int \varphi(x, y) \, dy) \otimes \rho
$$

とすると、$\int j(x, y) \, dy = 0$。よって、$\int_{-\infty}^y j(x, y) \, dy \in C^\infty_c(\mathbb{R}^2)$ であり、$u(j) = 0$

$$
u(\varphi) = u((\int \varphi(x, y) \, dy) \otimes \rho) = v(\int \varphi(x, y) \, dy)
$$
関連: Stone–von Neumann の定理

$(H, [-, -])$: real super symplectic space
$I: H \to H$ は $I^2 = -1$
$I_\mathbb{C}$ の $\pm i$ 固有空間を $H_\pm$ とする。$H_\pm$ は同形 $i_\pm: H \ni v \mapsto v \mp iI(v) \in H_\pm$ によって super space の構造を持つ。$H_+$ 上の super Hermite 形式 $(-, -)$ を

$$
(h_1, h_2) \coloneqq \frac{i}{2}[h_1, \bar{h}_2] \quad (h_1, h_2 \in H_+)
$$

で定義する。$(i_+(v), i_+(v)) = \frac{i}{2}[v - iI(v), v + iI(v)] = i[v^1, v^1] + [I(v^0), v^0]$ だから、$(-, -)$ が正定値 $\Leftrightarrow$ $[v^1, v^1] > 0 \ (v^1 \in H^1 \setminus \{ 0 \})$ かつ $[I(v^0), v^0] > 0 \ (v^0 \in H^0 \setminus \{ 0 \})$

$(-, -)$ は正定値だとする。$\mathcal{D} \coloneqq \bigoplus_{n = 0}^\infty S^n H_+ \simeq (\bigoplus_{n = 0}^\infty S^n H_+^0) \otimes (\bigoplus_{n = 0}^\infty \wedge^n H_+^1)$

$$
\begin{aligned}
  &(v^0_1 \cdots v^0_n \otimes v^1_1 \cdots v^1_m, w^0_1 \cdots w^0_n \otimes w^1_1 \cdots w^1_m) \\
  &\quad = \left( \sum_{\sigma \in \mathfrak{S}_n} (v^0_1, w^0_{\sigma(1)}) \cdots (v^0_n, w^0_{\sigma(n)}) \right) \left( \sum_{\tau \in \mathfrak{S}_m} (-1)^{\frac{1}{2}m(m - 1)}\mathrm{sgn}(\tau) (v^1_1, w^1_{\tau(1)}) \cdots (v^1_m, w^1_{\tau(m)}) \right) \\
  &\quad = i^{m^2} \left( \sum_{\sigma \in \mathfrak{S}_n} (v^0_1, w^0_{\sigma(1)}) \cdots (v^0_n, w^0_{\sigma(n)}) \right) \left( \sum_{\tau \in \mathfrak{S}_m} \mathrm{sgn}(\tau) (-i (v^1_1, w^1_{\tau(1)})) \cdots (-i (v^1_m, w^1_{\tau(m)})) \right)
\end{aligned}
$$

だから、$\mathcal{D}$ 上のペアリングは正定値。$j: H \ni v = v_+ + v_- \mapsto \varepsilon_{v_+} + \iota_{v_-} \in \mathrm{End}(\mathcal{D})$ は

$$
\begin{aligned}
  &(\varepsilon_{v_+} + \iota_{v_-})(\varepsilon_{w_+} + \iota_{w_-}) - (-1)^{|v||w|}(\varepsilon_{w_+} + \iota_{w_-})(\varepsilon_{v_+} + \iota_{v_-}) \\
  &\quad = [\varepsilon_{v_+}, \iota_{w_-}] + [\iota_{v_-}, \varepsilon_{w_+}] \\
  &\quad = [v_+, w_-] + [v_-, w_+] \\
  &\quad = [v, w]
\end{aligned}
$$

だから、$j: C(H) \to \mathrm{End}(\mathcal{D})$ に拡張する。ただし、$C(H) = T(H) / \langle vw - (-1)^{|v||w|}wv - [v, w]1 \rangle$
