# Physics

The equations every component obeys, as written in `modelica/PneumaticCircuits/` and,
independently, in `python/pneusim/model.py`. Symbols: $p$ absolute pressure, $\dot m$ mass flow,
$V$ volume, $x$ piston position (0 retracted), $v$ its velocity.

## 1. Air

Ideal gas, $R = 287.05$ J/(kg·K). Flows are referred to the ISO 8778 reference state (ANR):
$T_0 = 293.15$ K, $\rho_0 = 1.185$ kg/m³. The air temperature is taken as $T_0$ everywhere (no heat
balance); compression and expansion in a volume follow a polytropic law with exponent $n$
(section 3).

## 2. Restrictions: ISO 6358

Every valve path, fitting and throttle is a restriction with a **sonic conductance** C
(m³/(s·Pa)) and a **critical pressure ratio** b:

$$\dot m = C\,\rho_0\,p_{\mathrm{up}}\,\varphi(r), \qquad r = \frac{p_{\mathrm{down}}}{p_{\mathrm{up}}}$$

$$\varphi(r) = \begin{cases}
1 & r \le b \quad (\text{choked: independent of } p_{\mathrm{down}}) \\[4pt]
\sqrt{1 - \left(\dfrac{r - b}{1 - b}\right)^{2}} & b < r \le 0.999 \\[4pt]
\varphi(0.999)\,\dfrac{1 - r}{1 - 0.999} & r > 0.999 \quad (\text{laminar: linear to 0 at } r = 1)
\end{cases}$$

The last line replaces the square root's infinite slope at r = 1 by its secant: the flow there
is below 0.1 % of the choked flow, and the Jacobian stays finite. Reverse flow uses the same
law with the ports exchanged.

**From a datasheet to C.** Manufacturers give a *standard nominal flow rate* qn (l/min, ANR) at
6 bar inlet and 5 bar outlet (gauge). Then

$$C = \frac{q_n}{60000 \cdot p_1 \cdot \varphi(p_2/p_1)}, \qquad p_1 = 7.013\ \text{bar},\quad p_2 = 6.013\ \text{bar (absolute)}$$

With $b = 0.3$, $\varphi(0.857) = 0.605$: $q_n = 100$ l/min gives $C = 3.93\cdot10^{-9}$ m³/(s·Pa) $\approx 3.9$ l/(s·bar).

**An opening fraction** $s \in [0, 1]$ (a spool between its positions, a throttle setting) scales
the conductance: $C(s) = s\cdot C$. A throttle's setting in this repository is the fraction of its
largest nominal flow.

## 3. Volumes

Each connection net of a circuit (the tubes and fittings that join a set of ports) is one
volume $V = \pi D^2/4 \cdot L + V_{\mathrm{fittings}}$, with $D = 2.5$ mm (PUN 4 × 0.75 tubing):

$$\frac{dp}{dt} = \frac{n R T_0}{V} \cdot \sum \dot m_{\mathrm{in}}$$

$n = 1.2$ (between isothermal, 1.0, and adiabatic, 1.4). Every net joins exactly one volume with
restrictions: no two volumes touch directly, and no two restrictions meet without a volume
between them. The tube's own flow resistance is lumped into the restrictions on its ends.

## 4. Valves

**Spool.** A directional valve's spool position s follows its commanded position with a
first-order lag, $ds/dt = (s_{\mathrm{cmd}} - s)/\tau$ ($\tau$ = 5–8 ms). The paths open in proportion: a 3/2-way
valve passes $s\cdot C$ from 1 to 2 and $(1 - s)\cdot C$ from 2 to its exhaust.

**Pilot.** A pneumatic pilot is a small chamber (V = 0.5 cm³) filled through its own
restriction. The valve switches with **hysteresis**: on when the pilot pressure exceeds
$p_{\mathrm{on}} = 1.5$ bar, back only when it drops below $p_{\mathrm{off}} = 1.0$ bar (spring force against spool
friction). A double-pilot (memory) valve switches to a side only when that pilot is above $p_{\mathrm{on}}$
and the opposite pilot below $p_{\mathrm{off}}$: with both pilots pressurised it stays where it is.

**Two-pressure valve (AND)** and **shuttle valve (OR)**. The free shuttle connects the output
to the lower (AND) or higher (OR) input:

$$w = \tfrac{1}{2} + \tfrac{1}{2}\tanh\!\left(\frac{p_y - p_x}{\Delta}\right) \qquad (\text{AND: } w \to 1 \text{ when } x \text{ is the lower input})$$

$$\dot m_{x \to a} = w \cdot \dot m(C, x, a), \qquad \dot m_{y \to a} = (1 - w)\cdot \dot m(C, y, a)$$

$\Delta = 5$ kPa is the pressure difference over which the shuttle travels. With one input vented,
the output is connected to that input and vents too: the other input is blocked.

**One-way flow control valve.** Check valve in parallel with a throttle, modelled from the
datasheet as a direction-dependent conductance: free direction $q_n = 100 + 10\cdot s$ l/min (check
open above 0.1 bar), throttled direction $q_n = 85\cdot s$ l/min, blended by the check valve's state
$w = \tfrac{1}{2} + \tfrac{1}{2}\tanh((\Delta p - p_{\mathrm{crack}})/\Delta)$.

**Quick-exhaust valve.** Two seats: the lip seal passes air from port 1 (the directional valve)
to port 2 (the cylinder) only, $w_{12} = \tfrac{1}{2} + \tfrac{1}{2}\tanh((p_1 - p_2)/\Delta)$; the disc opens the exhaust 2 → 3
once port 2 exceeds port 1 by 0.1 bar, $w_{23} = \tfrac{1}{2} + \tfrac{1}{2}\tanh((p_2 - p_1 - 0.1\ \text{bar})/\Delta)$. At rest
($p_1 = p_2$) the exhaust is sealed; when the directional valve vents port 1, the cylinder's air
leaves at the cylinder through a large conductance instead of passing back through the line and
the directional valve.

**Pressure sequence valve.** A 3/2-way valve switched by the pressure at its control port 12:
on above $p_{\mathrm{set}}$, off below $p_{\mathrm{set}} - 0.2$ bar.

## 5. Double-acting cylinder

Two chambers, cap (A, area $A_1 = \pi D^2/4$) and rod (B, $A_2 = \pi(D^2 - d^2)/4$), each a variable volume
behind its port's restriction:

$$
\begin{aligned}
V_A &= V_{0A} + A_1 x & \frac{dp_A}{dt} &= \frac{n}{V_A}\left(R T_0\,\dot m_A - p_A A_1 v\right)\\[4pt]
V_B &= V_{0B} + A_2 (L - x) & \frac{dp_B}{dt} &= \frac{n}{V_B}\left(R T_0\,\dot m_B + p_B A_2 v\right)
\end{aligned}
$$

$$m\,\frac{dv}{dt} = p_A A_1 - p_B A_2 - p_{\mathrm{atm}}(A_1 - A_2) - F_f(v) - F_{\mathrm{load}} + F_{\mathrm{end}} + m g \sin\alpha$$

$$F_f(v) = \left(F_c + (F_s - F_c)\,e^{-(v/v_s)^{2}}\right)\tanh(v/v_\varepsilon) + b_v v$$

$F_{\mathrm{end}}$: the end stops and an optional workpiece, stiff spring-dampers that can only push
($k = 10^7$ N/m, about critically damped at the stops; the workpiece $2\cdot10^5$ N/m). The tanh
regularises the friction's sign change: below $v_\varepsilon = 1$ mm/s the piston creeps instead of
sticking.

## 6. Results this predicts in closed form

**Meter-out speed.** With the exhaust throttle choked (the chamber above $p_{\mathrm{atm}}/b \approx 3.4$ bar
absolute) and the pressure steady, the chamber equation gives $R T_0\,\dot m = p A v$, and the choked
flow is $\dot m = C \rho_0 p$. The pressure cancels:

$$v = \frac{C\,\rho_0\,R\,T_0}{A} \qquad (\rho_0 R T_0 = 99.7\ \text{kPa})$$

The return speed depends only on the throttle's conductance and the piston area: not on the
supply pressure, the load (while the throttle stays choked) or $n$. At 30 % ($q_n = 25.5$ l/min):
$C = 1.00\cdot10^{-9}$ m³/(s·Pa), $v = 0.318$ m/s for the cap side of the 20 mm cylinder.

**Meter-in speed.** Throttling the inflow instead: $\dot m = C \rho_0 p_{\mathrm{supply}}$ (choked), and the chamber
holds only the pressure the load needs, $p_{\mathrm{ch}}$. Then $v = C \rho_0 R T_0\,p_{\mathrm{supply}} / (p_{\mathrm{ch}} A)$: faster
than meter-out at the same setting by $p_{\mathrm{supply}}/p_{\mathrm{ch}}$, and dependent on the load through $p_{\mathrm{ch}}$.
This is why meter-in gives a speed that varies with the load, and why it cannot hold back a
load that pulls the piston (an overrunning load): nothing resists on the outflow side.

**Forces.** Holding, extended, at supply pressure $p_s$: $F = p_s A_1 - F_f$. At 6 bar,
$6\cdot10^5 \cdot 3.142\cdot10^{-4} = 188.5$ N (the datasheet states 189 N). Retracting: $p_s A_2 = 158.3$ N
(datasheet 158 N).
