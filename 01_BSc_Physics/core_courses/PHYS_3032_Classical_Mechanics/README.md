# PHYS 3032 — Classical Mechanics

> HKUST undergraduate core course · Newtonian mechanics, rigid bodies, oscillations, gravitation, Lagrange and Hamilton equations, normal modes, and small oscillations. [1] [2]
>
> **經典力學自學指南 · Classical mechanics study guide**

## Course scope and measurable outcomes

HKUST describes PHYS 3032 as Newtonian mechanics with rigid bodies, oscillating systems, gravitation and planetary motion, Lagrange equations, Hamilton's equations, normal modes, and small oscillations. The official Spring 2025 syllabus identifies three intended outcomes: construct quantitative models, solve motion for standard idealized systems, and use problem-solving techniques on complex problems. [1] [2]

This guide organizes those outcomes around derivation and model selection. A successful solution states its system boundary, coordinates, assumptions, initial data, and units before integrating an equation.

Prerequisites in the 2025 syllabus are PHYS 1111 or PHYS 1112 or PHYS 1312, together with MATH 2023. The public course page lists a broader set of introductory physics alternatives. Follow the term-specific syllabus for enrollment details. [1] [2]

By the end of this study, a learner should be able to:

1. Draw a free-body diagram and derive the translational and rotational equations for a rigid body.
2. Reduce a holonomically constrained system to independent generalized coordinates.
3. Derive Euler–Lagrange equations from stationary action and check their dimensions.
4. Identify conserved quantities from cyclic coordinates and symmetries.
5. Transform a regular Lagrangian to a Hamiltonian and integrate Hamilton's equations.
6. Reduce a two-body central-force problem to relative motion with reduced mass.
7. Classify Kepler trajectories by energy and angular momentum.
8. Linearize a mechanical system near stable equilibrium and calculate its normal frequencies.
9. Compare an analytical solution against a numerical integration and a limiting case.
10. Explain when a model fails because of dissipation, non-inertial frames, relativistic speeds, or large-amplitude nonlinear motion.

MIT OCW 8.223 develops action, Lagrangian workflow, energy, center-of-mass motion, Kepler's laws, oscillators, and Hamiltonian mechanics. MIT OCW 8.09 extends the subject to constraints, rigid-body dynamics, central forces, Hamilton–Jacobi theory, perturbation theory, and nonlinear dynamics. These provide companion material, not a claim that every topic is included in HKUST PHYS 3032. [3] [4]

## 5 mental models: from forces to trajectories

### MM1 — Choose the system, then account for every momentum flux

For a fixed-mass point particle in an inertial frame, Newton's second law is

$$\mathbf F_{\mathrm{net}} = m\mathbf a = \frac{d\mathbf p}{dt}.$$

For several particles, internal forces cancel in the total momentum balance only when the interaction forces obey the assumed action–reaction pairing and the system boundary contains both partners. The center of mass obeys

$$M\ddot{\mathbf R}_{\mathrm{CM}}=\mathbf F_{\mathrm{external}},\qquad M=\sum_i m_i.$$

A rocket is an open system: mass crosses its boundary. The elementary equation $m\dot v=F$ must include momentum flux; blindly inserting variable $m(t)$ in the fixed-mass formula can omit thrust. Tsiolkovsky's ideal result is $\Delta v=v_e\ln(m_0/m_f)$ for constant exhaust speed relative to the rocket and negligible external forces. Newton's *Principia* (1687) established the classical force-and-motion framework. [5]

**How to use it.** Define whether the chosen system is a particle, body, collection of bodies, or open control volume. Mark external impulses and crossing mass before using a conservation law.

**中文說明：** 先界定系統，再寫動量平衡。火箭有質量流出，不能把固定質量的 $m\dot v=F$ 直接套到整支火箭而漏掉動量通量。只有清楚交代系統邊界，牛頓定律和守恆式才會一致。

### MM2 — Constraints remove coordinates; they do not remove physics

A configuration with $N$ Cartesian coordinates and $k$ independent holonomic constraints has $N-k$ local degrees of freedom. A bead constrained to a circular wire can be represented by one angle $\theta$, rather than two coordinates plus a constraint force. For an ideal pendulum of length $\ell$, choosing $\theta$ gives

$$T=\frac12m\ell^2\dot\theta^2,\qquad V=mg\ell(1-\cos\theta).$$

The coordinate is efficient because the string constraint is built in. Tension remains a real force, but it does no virtual work along the allowed tangential displacement. Lagrange's 1788 formulation systematized equations in generalized coordinates. [6]

**How to use it.** Count independent coordinates first. Encode ideal geometric constraints in the coordinate choice when possible. Keep multipliers when the constraint force itself is needed.

**中文說明：** 廣義座標將幾何約束直接放入位置表示，並非把約束力「變不見」。若要算繩張力或支承反力，仍要回到牛頓方程或求出乘子。

### MM3 — Action is stationary, not always a minimum

For a conservative system with fixed endpoint positions, the action is

$$S[q]=\int_{t_1}^{t_2}L(q,\dot q,t)\,dt,\qquad L=T-V.$$

Demanding $\delta S=0$ for variations that vanish at both endpoints yields

$$\frac{d}{dt}\frac{\partial L}{\partial\dot q_i}-\frac{\partial L}{\partial q_i}=0.$$

The phrase “least action” is shorthand: the physical path makes the first variation vanish, while the second variation determines whether it is a local minimum, maximum, or saddle. For $L=\frac12m\dot x^2-V(x)$, the equation is $m\ddot x=-dV/dx$. Hamilton's 1834 work developed a variational formulation, while Lagrange's *Mécanique analytique* appeared in 1788. [6] [7]

**How to use it.** Write the Lagrangian in independent coordinates, take derivatives carefully, and verify that the result reproduces known force laws in a simple limit.

**中文說明：** 作用量的變分為零，意思是對微小路徑改動的一階變化消失；它不保證作用量必定取最小值。這個區分避免把變分原理說成不準確的「自然總是走最短路」。

### MM4 — Symmetry predicts conserved quantities before solving the motion

If $L$ is independent of coordinate $q_j$, then $q_j$ is cyclic and

$$p_j=\frac{\partial L}{\partial\dot q_j}=\text{constant}.$$

Time-translation invariance gives conserved energy for a time-independent Lagrangian. Spatial translation symmetry yields linear momentum; rotational symmetry yields angular momentum. Noether's 1918 theorem gives the general link between continuous symmetries of the action and conservation laws. [8]

For a central potential $V(r)$, the angular coordinate $\phi$ is cyclic. Thus $p_\phi=mr^2\dot\phi$ is conserved, and the orbit lies in a plane. This conclusion is available before solving the radial equation.

**How to use it.** Inspect coordinate and time dependence before integrating. Each symmetry can lower the effective order of the problem.

**中文說明：** 對稱性直接指出哪些廣義動量守恆，並可先把多自由度運動降階。中心力的旋轉對稱性給出角動量守恆。

### MM5 — Linear modes describe local motion, not every amplitude

Near a stable equilibrium $\mathbf q_0$, write $\boldsymbol\eta=\mathbf q-\mathbf q_0$ and expand the potential to quadratic order:

$$V\simeq V(\mathbf q_0)+\frac12\boldsymbol\eta^{\mathsf T}K\boldsymbol\eta.$$

With kinetic energy $T=\frac12\dot{\boldsymbol\eta}^{\mathsf T}M\dot{\boldsymbol\eta}$, the linear modes satisfy

$$K\mathbf a=\omega^2M\mathbf a,\qquad \det(K-\omega^2M)=0.$$

Positive eigenvalues $\omega^2$ indicate oscillatory linear modes when $M$ is positive definite. The approximation omits cubic and higher terms. It predicts small-amplitude behavior, not unrestricted large-angle motion. Fourier's 1822 mathematical work on periodic decomposition later became central to analyzing oscillatory signals; normal-mode mechanics uses eigenvectors rather than assuming all coordinates move together. [9]

**How to use it.** Find equilibrium first, calculate the Hessian there, solve the generalized eigenproblem, and state the amplitude range in which the quadratic expansion is plausible.

**中文說明：** 正常模態來自平衡點附近的二次近似。它能把線性耦合振子化成互不耦合的模態，但大振幅時非線性項可能令頻率隨振幅改變，甚至產生混沌。

## 3 methodological disagreements and their limits

These are choices of representation or modeling assumptions, not rival predictions for the same fully specified model. Each method must recover the same physical trajectory when its assumptions and initial data agree.

### DG1 — Newtonian forces or Lagrangian coordinates?

**Position A — Newtonian formulation.** Newton's laws (1687) expose forces and impulses directly. This is often the clearest route for a particle with simple Cartesian motion, collisions, or contact forces.

**Position B — Lagrangian formulation.** Lagrange (1788) uses scalar energies and generalized coordinates. It often handles ideal holonomic constraints with fewer equations, particularly for linkages and pendula.

**Core tension.** Force diagrams are physically transparent, while generalized coordinates can reduce algebra. The Lagrangian route still needs careful treatment of nonconservative forces and nonholonomic constraints. Choose by the structure of the problem, then cross-check where possible.

**中文：** 牛頓法直接列力，適合看清接觸作用；Lagrange 法把完整約束吸收到座標中，適合多連桿系統。兩者是互補工具，不是互相否定的物理定律。

### DG2 — Absolute space or relational descriptions?

**Position A — Newton's absolute framework.** Newton's *Principia* (1687) treats absolute space and time as the reference structure for defining inertial motion.

**Position B — Relational critique.** Leibniz argued in the seventeenth-century correspondence with Clarke that space is relational; Mach's *Science of Mechanics* (1883) later criticized the physical meaning assigned to absolute space and inertia.

**Core tension.** In elementary mechanics, inertial frames are operationally useful and yield accurate predictions for ordinary laboratory speeds. The deeper interpretation of inertial structure is foundational; elementary course equations alone do not settle it.

**中文：** 絕對空間與關係空間的爭論涉及慣性系的意義。日常計算可操作地使用慣性座標；這並不等同已解決空間本體的哲學問題。

### DG3 — Exact integrability or numerical trajectories?

**Position A — Analytical reduction.** Kepler's inverse-square problem has conserved energy and angular momentum and can be solved in closed form. Exact expressions expose parameter dependence and limiting cases.

**Position B — Numerical integration.** Coupled rigid bodies, driven oscillators, and many nonlinear systems lack a useful closed-form solution. Numerical integration can approximate trajectories over a specified interval.

**Core tension.** A numerical curve is not automatically trustworthy. Step size, energy drift, stability, and convergence require checks. Symplectic integrators are often preferred for long-time conservative Hamiltonian dynamics because they preserve geometric structure approximately; they do not make every numerical error vanish.

**中文：** 可解析解便於看出守恆量和參數依賴；數值解可處理複雜模型，但必須做步長收斂及守恆量檢查。兩者通常互相驗證。

## 10 probing questions with worked answers

### Q1. Why does the Lagrangian use $T-V$ rather than $T+V$?

**Question / 問題：** Use a one-dimensional conservative particle to determine the relative sign, and explain why adding a constant to $V$ does not change the motion.

**Answer / 解答：** Let $L=\frac12m\dot x^2-V(x)$. Then $\partial L/\partial\dot x=m\dot x$, so its time derivative is $m\ddot x$. Also $\partial L/\partial x=-V'(x)$. Euler–Lagrange therefore gives $m\ddot x+V'(x)=0$, or $m\ddot x=F$ with $F=-V'(x)$. If one used $T+V$ without changing the variational convention, the force sign would be wrong. Replacing $V$ by $V+C$ changes $L$ by a constant; the action changes by $C(t_1-t_0)$, whose variation is zero for fixed endpoints. Hence the force and trajectory do not change. The physical test is recovery of Newton's law, not memorizing a sign.

**中文推理：** 由 $F=-dV/dx$ 代入 Euler–Lagrange 式，必須得到 $m\ddot x=F$。位能加常數不影響導數，因此不改變運動。

### Q2. When does a generalized coordinate truly reduce a constrained problem?

**Question / 問題：** A point mass moves on a fixed circle of radius $a$. Compare Cartesian coordinates with the angle coordinate and identify what information is lost or retained.

**Answer / 解答：** Cartesian coordinates obey $x^2+y^2=a^2$, so only one coordinate is independent. Set $x=a\sin\theta$ and $y=-a\cos\theta$ for a pendulum convention. The speed is $v^2=a^2\dot\theta^2$, leaving $T=\frac12ma^2\dot\theta^2$. Gravitational potential relative to the bottom is $V=mga(1-\cos\theta)$. The angle formulation enforces the fixed-length constraint exactly and yields one equation. It does not directly give the string tension. To find tension, use the radial component of Newton's law after solving $\theta(t)$, or retain a multiplier in the Cartesian formulation.

**中文推理：** 角度座標只有一個自由度，已自動滿足 $x^2+y^2=a^2$。張力是徑向反力，不會由切向單一方程直接提供；需另用徑向牛頓方程求出。

### Q3. Derive the small-angle pendulum frequency and state its regime.

**Question / 問題：** Starting from the exact equation, show how the period near equilibrium depends on length and gravity.

**Answer / 解答：** The Lagrangian is $L=\frac12m\ell^2\dot\theta^2-mg\ell(1-\cos\theta)$. Euler–Lagrange gives $\ddot\theta+(g/\ell)\sin\theta=0$. For $|\theta|\ll1$ radians, $\sin\theta\simeq\theta$, so the equation is that of a harmonic oscillator with $\omega_0=\sqrt{g/\ell}$. Therefore $T_0=2\pi\sqrt{\ell/g}$. With $\ell=1.00\,\mathrm m$ and standard $g=9.81\,\mathrm{m\,s^{-2}}$, $T_0\simeq2.01\,\mathrm s$. Mass cancels. At finite amplitude the period increases, so this approximation is not exact for large swings.

**中文推理：** 小角近似把正弦恢復力線性化，週期只依賴擺長與重力。$1.00\,\mathrm m$ 單擺約為 $2.01\,\mathrm s$；大振幅會有修正。

### Q4. Why does angular momentum reduce a central-force problem to a plane?

**Question / 問題：** Use the torque equation and interpret the geometrical result.

**Answer / 解答：** For $\mathbf F=f(r)\hat{\mathbf r}$, torque about the force center is $\boldsymbol\tau=\mathbf r\times\mathbf F=0$. Thus $d\mathbf L/dt=\boldsymbol\tau=0$ and $\mathbf L=\mathbf r\times m\mathbf v$ is fixed. Since $\mathbf r\cdot\mathbf L=0$ at every instant, all positions lie in the fixed plane perpendicular to $\mathbf L$. In plane polar coordinates the conserved scalar is $L=mr^2\dot\phi$. The radial dynamics is equivalent to one-dimensional motion in $V_{\rm eff}=V(r)+L^2/(2mr^2)$. If $L=0$, the orbit is radial and the plane is not uniquely selected.

**中文推理：** 中心力對力心的力矩為零，所以角動量向量固定。位置向量永遠垂直於角動量，軌道因此在固定平面內。

### Q5. Derive the effective potential for a two-body inverse-square attraction.

**Question / 問題：** Reduce masses $m_1,m_2$ interacting through $V(r)=-k/r$ to relative radial motion.

**Answer / 解答：** Separate center-of-mass motion by defining $\mathbf r=\mathbf r_1-\mathbf r_2$ and reduced mass $\mu=m_1m_2/(m_1+m_2)$. The relative Lagrangian is $L=\frac12\mu(\dot r^2+r^2\dot\phi^2)+k/r$. Since $\phi$ is cyclic, $L_z=\mu r^2\dot\phi$ is constant. Substitute $\dot\phi=L_z/(\mu r^2)$ into the radial energy to obtain $E=\frac12\mu\dot r^2+V_{\rm eff}(r)$, where $V_{\rm eff}=L_z^2/(2\mu r^2)-k/r$. The positive $1/r^2$ term grows faster than attraction as $r\to0$ when $L_z\ne0$, creating a centrifugal barrier. The formula uses $L_z$ for angular momentum, not the Lagrangian.

**中文推理：** 質心運動與相對運動分離後，相對座標的慣性質量是約化質量。守恆角動量代入能量式，便得到一維有效位能。

### Q6. How do energy and eccentricity classify Kepler orbits?

**Question / 問題：** Relate the sign of orbital energy to conic type for an attractive inverse-square potential.

**Answer / 解答：** The orbit equation is $r=p/(1+e\cos\phi)$, where $p=L_z^2/(\mu k)$ and $e^2=1+2EL_z^2/(\mu k^2)$. For $E<0$, $0\le e<1$ and the orbit is an ellipse, including a circle at $e=0$. At $E=0$, $e=1$ and the limiting orbit is parabolic. For $E>0$, $e>1$ and the orbit is hyperbolic. This classification assumes an ideal two-body inverse-square force and no collisions or perturbing bodies. The force law determines the conic; energy alone does not provide orientation or phase.

**中文推理：** 能量符號與偏心率共同決定軌道是否束縛。負能量為橢圓，零能量為拋物線，正能量為雙曲線；軌道方位還要初始條件。

### Q7. What does a cyclic coordinate conserve, and what if the coordinate origin moves?

**Question / 問題：** State the cyclic-coordinate result and explain why coordinate choice matters.

**Answer / 解答：** If $\partial L/\partial q_j=0$, Euler–Lagrange gives $d p_j/dt=0$, with $p_j=\partial L/\partial\dot q_j$. For a central potential in polar coordinates, $\phi$ is cyclic and $p_\phi=mr^2\dot\phi$ is angular momentum. A different coordinate chart can hide that symmetry, but cannot remove the physical conservation law. A time-dependent coordinate transformation can make the transformed Lagrangian explicitly time dependent. In that coordinate description, the energy-like canonical quantity may not be constant even though inertial-frame mechanical energy is conserved. Distinguish a physical symmetry from an algebraic feature of one coordinate representation.

**中文推理：** 循環座標的共軛動量守恆。變換座標可讓對稱性較難看見；若座標本身隨時間變化，新的 Hamiltonian 也可能顯含時間。

### Q8. Derive normal frequencies for two identical masses joined by three identical springs.

**Question / 問題：** Two masses $m$ lie between fixed walls; each of the three springs has stiffness $k$. Find the in-phase and out-of-phase frequencies.

**Answer / 解答：** Let displacements be $x_1,x_2$. Then $T=\frac12m(\dot x_1^2+\dot x_2^2)$ and $V=\frac12k[x_1^2+(x_2-x_1)^2+x_2^2]$. The stiffness matrix is $K=k\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$ and $M=mI$. The vector $(1,1)$ has eigenvalue $k/m$, giving $\omega_1=\sqrt{k/m}$. The vector $(1,-1)$ has eigenvalue $3k/m$, giving $\omega_2=\sqrt{3k/m}$. In the first mode the center spring does not extend; in the second it extends twice as much in relative displacement. Eigenvectors are mode shapes, not arbitrary initial positions.

**中文推理：** 將動能與位能寫成矩陣形式後解 $K\mathbf a=\omega^2M\mathbf a$。同相模態不拉伸中間彈簧；反相模態的頻率較高。

### Q9. When is angular momentum conserved for a rigid body?

**Question / 問題：** Relate torque, angular momentum, inertia tensor, and the common scalar formula.

**Answer / 解答：** About a fixed inertial origin, $\boldsymbol\tau_{\rm ext}=d\mathbf L/dt$. For a rigid body rotating about its center of mass, $\mathbf L=\mathbf I\boldsymbol\omega$ in general, where $\mathbf I$ is a tensor. The kinetic energy is $T=\frac12\boldsymbol\omega\cdot\mathbf I\boldsymbol\omega$. Only along a principal axis is $\mathbf L$ parallel to $\boldsymbol\omega$ and a scalar moment $I$ sufficient. Even when external torque is zero, the body-frame components of angular momentum can change as the body rotates; the inertial vector remains constant. Euler's rigid-body equations describe this body-frame evolution.

**中文推理：** 無外力矩時，守恆的是慣性座標中的角動量向量。一般剛體的 $\mathbf L$ 與 $\boldsymbol\omega$ 不平行，因此必須保留慣性張量。

### Q10. What does a numerical energy error tell you in a conservative simulation?

**Question / 問題：** Describe a practical validation protocol for integrating a nonlinear pendulum.

**Answer / 解答：** Integrate $\ddot\theta=-(g/\ell)\sin\theta$ from specified initial data with an adaptive solver or fixed-step method. Compute $E(t)=\frac12m\ell^2\dot\theta^2+mg\ell(1-\cos\theta)$ at every stored step. Halve the step size and compare the trajectory and maximum relative energy error. For a long conservative run, a symplectic method often bounds energy error in an oscillatory way rather than producing secular drift; it does not guarantee exact energy at each step. Verify the small-angle limit against $\theta(t)=\theta_0\cos(\sqrt{g/\ell}\,t)$ when $\theta_0$ is small. Report solver, step size, duration, and error measure.

**中文推理：** 能量漂移可能來自積分器誤差，也可能表示模型含有未建模耗散或實作出錯。改變步長並與小角解析解比較，才能判斷數值可信度。

## Five bilingual deep dives

### Deep dive 1 — Action and Euler–Lagrange derivation

Let $q(t)$ vary by $q+\epsilon\eta$, with $\eta(t_1)=\eta(t_2)=0$. Differentiating the action at $\epsilon=0$ gives $\delta S=\int(\partial L/\partial q\,\eta+\partial L/\partial\dot q\,\dot\eta)dt$. Integration by parts moves the derivative from $\eta$ to its coefficient. The boundary term vanishes because endpoint variations vanish. Since $\eta$ is otherwise arbitrary, its coefficient must be zero, yielding Euler–Lagrange.

This derivation identifies the assumptions: smooth enough paths, fixed endpoints, and a differentiable Lagrangian. For dissipative forces not represented by a potential, add generalized forces $Q_i$ on the right-hand side: $d(\partial L/\partial\dot q_i)/dt-\partial L/\partial q_i=Q_i$. Rayleigh's dissipation function is useful for linear viscous damping, but is not a universal friction model.

**中文深入：** 變分推導的關鍵步驟是分部積分，將 $\dot\eta$ 移回到作用量係數。端點固定令邊界項消失；任意內部變分則迫使 Euler–Lagrange 係數為零。

若有不由位能描述的非保守廣義力 $Q_i$，方程右側要加入 $Q_i$。Rayleigh 耗散函數適用於線性黏滯阻尼等特定情況，不能取代所有摩擦模型。

### Deep dive 2 — Hamiltonian structure and canonical momentum

Define $p_i=\partial L/\partial\dot q_i$. If the velocity-to-momentum map is invertible, the Legendre transform gives $H(q,p,t)=\sum_i p_i\dot q_i-L$. Hamilton's equations are $\dot q_i=\partial H/\partial p_i$ and $\dot p_i=-\partial H/\partial q_i$. For a particle with $L=\frac12m\dot x^2-V(x)$, $p=m\dot x$ and $H=p^2/(2m)+V(x)$.

The Hamiltonian equals mechanical energy for this familiar time-independent natural system. In a time-dependent coordinate system or with explicit time dependence, that identification needs care. Hamiltonian mechanics describes motion in phase space and makes symplectic structure explicit; it is not simply $H=T+V$ for every Lagrangian. Hamilton's canonical formulation dates to 1834. [7]

**中文深入：** 正則動量由 Lagrangian 對速度微分而得，不一定等於直覺的 $m\mathbf v$，例如帶電粒子在電磁勢中。Legendre 變換要求速度—動量關係可逆。

對一般時間無關的自然系統，Hamiltonian 等於機械能；時間相依座標或顯含時間的 Lagrangian 會令這個等同需要重新檢查。

### Deep dive 3 — Kepler motion and the reduced-mass model

For masses $m_1,m_2$, introduce center-of-mass coordinate $\mathbf R$ and relative coordinate $\mathbf r=\mathbf r_1-\mathbf r_2$. The kinetic energy separates as $T=\frac12M\dot{\mathbf R}^2+\frac12\mu\dot{\mathbf r}^2$, where $M=m_1+m_2$ and $\mu=m_1m_2/M$. The two-body problem becomes free center-of-mass motion plus a single particle of mass $\mu$ in the mutual potential.

For $V=-k/r$, angular momentum makes the orbit planar, and the inverse-square force gives a conic. In gravitational applications $k=Gm_1m_2$. Treating one body as fixed is accurate only when one mass is much larger; the reduced-mass model is exact for an isolated Newtonian two-body system.

**中文深入：** 約化質量的分離不是把較輕物體當作唯一運動者，而是精確改寫兩體相對運動。當 $m_2\gg m_1$ 時，$\mu\simeq m_1$，固定重物的近似才成立。

逆平方吸引力的軌道是圓錐曲線。若存在第三體、阻力或非牛頓修正，能量和角動量可能不再足以維持理想 Kepler 軌道。

### Deep dive 4 — Rigid-body inertia and Euler equations

For mass elements $dm$ at position $\mathbf r$ from the chosen origin, $\mathbf I=\int(r^2\mathbf 1-\mathbf r\mathbf r^{\mathsf T})dm$. The kinetic energy is $T=\frac12\boldsymbol\omega^{\mathsf T}\mathbf I\boldsymbol\omega$. Diagonalizing the symmetric inertia tensor yields principal axes and moments $I_1,I_2,I_3$.

In body coordinates the torque-free Euler equations include $I_1\dot\omega_1=(I_2-I_3)\omega_2\omega_3$, with cyclic permutations. Rotation about the largest or smallest principal moment is stable in the ideal torque-free problem; rotation about the intermediate principal axis is unstable. The inertia tensor depends on the origin, so the parallel-axis theorem is needed when shifting from the center of mass.

**中文深入：** 慣性張量由質量分布決定，並依所選轉軸原點而變。主軸座標可對角化它，讓旋轉能量寫成三個主慣量的加權平方。

自由剛體的慣性座標角動量仍守恆，但物體座標中的角速度分量依 Euler 方程變化。中間主軸附近的旋轉具有不穩定性，這與「無外力矩便所有角速度分量不變」不同。

### Deep dive 5 — Small oscillations, stability, and mode coordinates

At equilibrium, first derivatives of $V$ vanish. The Hessian matrix $K_{ij}=\partial^2V/\partial q_i\partial q_j$ supplies leading restoring forces. With a positive-definite mass matrix, solve $K\mathbf a=\omega^2M\mathbf a$. Eigenvectors can be chosen orthogonal under the mass-weighted inner product for a symmetric conservative system.

A negative eigenvalue of $M^{-1}K$ produces exponential growth rather than oscillation and signals linear instability. A zero eigenvalue can indicate a free translation or neutral direction; interpret it using the system's symmetries and boundary conditions. Damping makes the eigenvalue problem complex or requires a state-space formulation. The harmonic approximation is local, and its accuracy must be tested against the original nonlinear equations.

**中文深入：** 位能 Hessian 描述平衡點附近的曲率。正曲率方向提供恢復力；負曲率方向代表微小偏移會增長；零模態可能是平移對稱造成的自由運動。

阻尼會改變模態頻率及衰減率。不能只因為解出一組特徵值，就假設它們都是實數振動頻率。

## Ten worked solutions and computational checks

### Solution 1 — Block sliding down a frictionless incline

**Given / 已知：** Mass $m$ on a fixed plane inclined by angle $\alpha$, with no friction.

Resolve gravity into normal and tangential components. The normal acceleration is zero, so $N=mg\cos\alpha$. Along the plane, $m\ddot s=mg\sin\alpha$, hence $\ddot s=g\sin\alpha$. For release from rest, $s(t)=\frac12g\sin\alpha\,t^2$. At $\alpha=30^\circ$, acceleration is $g/2=4.905\,\mathrm{m\,s^{-2}}$ for $g=9.81\,\mathrm{m\,s^{-2}}$.

**Check / 檢查：** At $\alpha=0$, acceleration vanishes; at $90^\circ$, it becomes free fall. These endpoint limits test the sign and trigonometric component.

### Solution 2 — Atwood machine with a massive pulley

Two masses $m_1>m_2$ connect over a pulley of radius $R$ and moment $I$. Assume a massless inextensible string and no slip. Let $a$ be downward acceleration of $m_1$. Equations are $m_1g-T_1=m_1a$, $T_2-m_2g=m_2a$, and $(T_1-T_2)R=I(a/R)$. Adding gives

$$a=\frac{(m_1-m_2)g}{m_1+m_2+I/R^2}.$$

The term $I/R^2$ has units of mass and represents rotational inertia in the acceleration balance. If $I\to0$, the massless-pulley result is recovered. If $I$ is large, acceleration decreases.

**中文檢查：** 兩側張力不同，差值提供滑輪轉矩。不可先假設 $T_1=T_2$，除非滑輪轉動慣量可忽略。

### Solution 3 — Simple harmonic oscillator from an energy model

For $V(x)=\frac12kx^2$, the equation is $m\ddot x+kx=0$. Define $\omega=\sqrt{k/m}$. The solution for initial data $x(0)=A$ and $\dot x(0)=0$ is $x=A\cos\omega t$. Its conserved energy is $E=\frac12m\dot x^2+\frac12kx^2=\frac12kA^2$.

For $m=0.50\,\mathrm{kg}$ and $k=200\,\mathrm{N\,m^{-1}}$, $\omega=20\,\mathrm{rad\,s^{-1}}$ and period is $2\pi/20\simeq0.314\,\mathrm s$. Amplitude affects energy, not frequency, only for an ideal linear oscillator.

**中文檢查：** $k/m$ 的單位為 $\mathrm{s^{-2}}$，所以其平方根是角頻率。若彈簧力非線性，頻率可能依振幅而變。

### Solution 4 — Damped, driven oscillator and steady-state amplitude

Use $m\ddot x+b\dot x+kx=F_0\cos\Omega t$. For steady state, write $x=X\cos(\Omega t-\delta)$. Substitution in complex form gives

$$X=\frac{F_0}{\sqrt{(k-m\Omega^2)^2+(b\Omega)^2}},\qquad \tan\delta=\frac{b\Omega}{k-m\Omega^2}.$$

At low driving frequency, $X\to F_0/k$. Near $\Omega=\sqrt{k/m}$, damping keeps the amplitude finite. The maximum response frequency is slightly below $\sqrt{k/m}$ when damping is nonzero. A phase quadrant check is needed when interpreting the arctangent.

**中文檢查：** 阻尼耗散能量，外力持續輸入能量後形成穩態。共振不是所有情況下都精確發生於無阻尼固有頻率。

### Solution 5 — Center-of-mass and relative coordinates

For two masses, set $\mathbf R=(m_1\mathbf r_1+m_2\mathbf r_2)/M$ and $\mathbf r=\mathbf r_1-\mathbf r_2$. Invert to obtain $\mathbf r_1=\mathbf R+(m_2/M)\mathbf r$ and $\mathbf r_2=\mathbf R-(m_1/M)\mathbf r$. Substitution into kinetic energy cancels cross terms and yields

$$T=\frac12M\dot{\mathbf R}^{2}+\frac12\mu\dot{\mathbf r}^{2},\qquad \mu=\frac{m_1m_2}{M}.$$

For $m_1=2\,\mathrm{kg}$ and $m_2=3\,\mathrm{kg}$, $M=5\,\mathrm{kg}$ and $\mu=1.2\,\mathrm{kg}$. If there is no external force, $\ddot{\mathbf R}=0$; interaction controls only relative motion.

**中文檢查：** 約化質量小於任一總質量，且量綱為質量。若只研究相對距離，質心自由運動可以獨立處理。

### Solution 6 — Circular orbit and Kepler's third law

For a circular orbit under gravity, $mv^2/r=GMm/r^2$, so $v^2=GM/r$. The period is $P=2\pi r/v$. Squaring gives

$$P^2=\frac{4\pi^2}{GM}r^3.$$

For an ellipse, replacing $r$ with semi-major axis $a$ gives the two-body result $P^2=4\pi^2a^3/[G(m_1+m_2)]$. The often-used $GM$ denominator assumes the orbiting mass is negligible relative to the central mass. This distinction matters for comparable-mass binaries.

**中文檢查：** $G(m_1+m_2)$ 的單位為 $\mathrm{m^3\,s^{-2}}$，故右側確為時間平方。橢圓半長軸不是瞬時距離。

### Solution 7 — Moment of inertia of a uniform slender rod

A uniform rod of length $L$ and mass $M$ rotates about its center, perpendicular to its length. Linear density is $\lambda=M/L$. Thus

$$I=\int_{-L/2}^{L/2}x^2\lambda\,dx=\frac{ML^2}{12}.$$

About an end, the parallel-axis theorem gives $I_{\rm end}=I_{\rm CM}+M(L/2)^2=ML^2/3$. The end-axis value is four times the center-axis value. The axis must be stated because moment of inertia is not a property of mass alone.

**中文檢查：** 質量集中在離軸較遠處時 $I$ 較大。平行軸定理只適用於平行軸，其中一軸通過質心。

### Solution 8 — Torque-free symmetric top about a principal axis

For rotation exactly about a principal axis with moment $I_3$, angular velocity is constant in the torque-free idealization. Angular momentum is $L=I_3\omega$ and rotational energy is $T=\frac12I_3\omega^2=L^2/(2I_3)$. A small disturbance generally introduces components along the other axes, so the simple scalar expression no longer supplies the complete vector dynamics.

For a body with principal moments $I_1,I_2,I_3$, use Euler's equations rather than assuming $\mathbf L=I\boldsymbol\omega$ with a single scalar $I$. The principal-axis solution is an exact special case; stability depends on which principal moment is selected.

**中文檢查：** 單一 $I$ 的公式依賴主軸旋轉。一般方向必須使用張量關係，並檢驗微擾穩定性。

### Solution 9 — Two coupled equal oscillators

Let two masses $m$ be coupled by spring $k_c$ and each attached to a wall by spring $k_w$. Equations are $m\ddot x_1=-(k_w+k_c)x_1+k_cx_2$ and $m\ddot x_2=k_cx_1-(k_w+k_c)x_2$. In-phase motion $(1,1)$ has $\omega_+^2=k_w/m$, since the coupling spring is unextended. Out-of-phase motion $(1,-1)$ has $\omega_-^2=(k_w+2k_c)/m$.

If $k_c\to0$, the two frequencies become degenerate. If $k_c>0$, the out-of-phase mode is faster. Initial conditions determine amplitude and phase of each mode, not the mode frequencies themselves.

**中文檢查：** 對稱性使模態容易辨認。頻率平方量綱為 $\mathrm{s^{-2}}$，耦合彈簧只提高反相模態的有效剛度。

### Solution 10 — Numerical verification of a pendulum trajectory

The following Python program integrates the exact nonlinear equation and evaluates energy drift. It uses SI units and is executable with SciPy installed.

```python
import numpy as np
from scipy.integrate import solve_ivp

g = 9.81       # m s^-2
ell = 1.0      # m
m = 0.2        # kg
theta0 = 0.4   # rad
omega0 = 0.0   # rad s^-1

def rhs(t, y):
    theta, omega = y
    return (omega, -(g / ell) * np.sin(theta))

sol = solve_ivp(rhs, (0.0, 20.0), (theta0, omega0),
                rtol=1e-10, atol=1e-12, max_step=0.01,
                dense_output=False)
theta, omega = sol.y
energy = 0.5 * m * ell**2 * omega**2 + m * g * ell * (1 - np.cos(theta))
relative_drift = np.max(np.abs(energy - energy[0])) / energy[0]
print(f"steps={len(sol.t)}, max relative energy deviation={relative_drift:.3e}")
```

Repeat with `max_step=0.005` and compare the reported deviation and sampled trajectory. The printed number is produced only when the script is run in an environment with SciPy; the method and expected diagnostic are specified here, not represented as an executed test result.

**中文檢查：** 這段程式保留完整的 $\sin\theta$ 非線性項。比較兩個最大步長可檢查收斂；能量誤差數字需實際執行後才可報告。

## Five course-specific Mermaid diagrams

### Diagram 1 — From modeling assumptions to equations of motion

```mermaid
flowchart TD
    A[Define body and inertial frame] --> B[Draw forces and torques]
    B --> C{Independent coordinates?}
    C -->|Cartesian forces simple| D[Newton: sum F = m a]
    C -->|Ideal holonomic constraints| E[Choose generalized q]
    E --> F[Build T and V]
    F --> G[L = T - V]
    G --> H[Euler-Lagrange equations]
    D --> I[Check constraints and reaction forces]
    H --> J{Need canonical phase space?}
    J -->|Yes| K[Legendre transform to H of q and p]
    J -->|No| L[Integrate generalized coordinates]
    K --> M[Hamilton equations]
    M --> L
    I --> N[Check units and limiting cases]
    L --> N
```

### Diagram 2 — Pendulum energy and turning points

```mermaid
stateDiagram-v2
    [*] --> Release
    Release --> Swinging: E = m g ell (1 - cos theta0)
    Swinging --> TurningPoint: omega = 0
    TurningPoint --> Swinging: gravity restores motion
    Swinging --> Bottom: theta = 0, speed maximal
    Bottom --> Swinging: inertia carries bob upward
    Swinging --> SmallAngleModel: abs(theta) much less than 1 rad
    SmallAngleModel --> HarmonicMotion: omega_n = sqrt(g / ell)
    HarmonicMotion --> Swinging: finite-angle model required
```

### Diagram 3 — Central-force reduction algorithm

```mermaid
flowchart LR
    A[Radial potential V of r] --> B[Rotational symmetry]
    B --> C[Conserve angular momentum L]
    C --> D[Restrict orbit to a plane]
    D --> E[Construct effective potential V plus L squared over 2 mu r squared]
    E --> F[Use radial energy equals mu rdot squared over 2 plus effective potential]
    F --> G{Energy relative to zero at infinity}
    G -->|E less than 0| H[Bound ellipse for inverse distance attraction]
    G -->|E equals 0| I[Parabolic escape threshold]
    G -->|E greater than 0| J[Hyperbolic scattering]
```

### Diagram 4 — Rigid-body rotation taxonomy

```mermaid
classDiagram
    class RigidBody {
      position_cm: vector m
      angular_velocity: vector rad/s
      inertia_tensor: matrix kg m^2
    }
    class PrincipalAxisState {
      principal_moment: I_i kg m^2
      energy: I_i omega_i^2 / 2 J
    }
    class GeneralRotation {
      angular_momentum: I times omega
      torque: dL/dt
    }
    class TorqueFreeDynamics {
      euler_equations: body_frame evolution
      conserved_inertial_L: vector
    }
    RigidBody <|-- PrincipalAxisState
    RigidBody <|-- GeneralRotation
    GeneralRotation --> TorqueFreeDynamics
```

### Diagram 5 — Normal-mode experiment and analysis sequence

```mermaid
sequenceDiagram
    participant Lab as Mechanical system
    participant Sensor as Position sensors
    participant Model as Mass and stiffness model
    participant Solver as Eigenvalue solver
    participant Analyst as Learner
    Analyst->>Lab: Displace near stable equilibrium
    Lab->>Sensor: Record x_i(t) in m
    Sensor->>Model: Estimate coordinates and uncertainties
    Model->>Solver: Supply M (kg) and K (N/m)
    Solver->>Analyst: Return omega_i (rad/s) and mode vectors
    Analyst->>Lab: Excite one predicted mode
    Lab->>Sensor: Measure modal response
    Analyst->>Solver: Compare measured and predicted frequencies
```

## Source-grounded study route

1. Read the HKUST course description and term syllabus first. Map each problem to an intended outcome: model, solve, or explain a method. [1] [2]
2. Use MIT OCW 8.223 for a paced route through action, Lagrangians, energy, center-of-mass motion, Kepler's laws, oscillators, and introductory Hamiltonian mechanics. [3]
3. Use MIT OCW 8.09 when extending into rigid bodies, constraints, Hamilton–Jacobi theory, action-angle variables, perturbation methods, or nonlinear dynamics. [4]
4. For every derivation, check dimensions, initial conditions, symmetry, and at least one limiting case. For numerical work, report method, tolerance or step, integration interval, and a conservation diagnostic.
5. Separate a model's prediction from its assumptions. A frictionless pendulum, rigid body, two-body orbit, and linear normal-mode model each idealize a different physical feature.

## References

[1]: https://physics.hkust.edu.hk/phys-3032-classical-mechanics "HKUST PHYS 3032 Classical Mechanics course page"
[2]: https://physics.hkust.edu.hk/sites/default/files/course%20outlines%20202511/PHYS3032_syllabus.pdf "HKUST PHYS 3032 Spring 2025 course syllabus"
[3]: https://ocw.mit.edu/courses/8-223-classical-mechanics-ii-january-iap-2017/pages/lecture-notes/ "MIT OpenCourseWare 8.223 lecture notes"
[4]: https://ocw.mit.edu/courses/8-09-classical-mechanics-iii-fall-2014/ "MIT OpenCourseWare 8.09 Classical Mechanics III"
[5]: https://doi.org/10.5479/sil.52126.39088000644684 "Newton, Philosophiæ Naturalis Principia Mathematica, 1687"
[6]: https://archive.org/details/mecaniqueanalyti00lagr "Lagrange, Mécanique analytique, 1788"
[7]: https://doi.org/10.1098/rstl.1834.0014 "Hamilton, On a General Method in Dynamics, 1834"
[8]: https://doi.org/10.1007/BF01448839 "Noether, Invariante Variationsprobleme, 1918"
[9]: https://archive.org/details/theoryofheat00four "Fourier, Théorie analytique de la chaleur, 1822"
