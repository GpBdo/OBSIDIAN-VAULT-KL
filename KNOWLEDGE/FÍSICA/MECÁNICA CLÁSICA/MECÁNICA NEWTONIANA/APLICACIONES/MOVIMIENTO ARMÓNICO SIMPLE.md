Se considera como movimiento armónico simple al movimiento de un cuerpo que experimenta una fuerza y dicha fuerza depende de la posición de dicho cuerpo de la siguiente manera:
$$\vec F=-k\vec x$$
# Ecuación del movimiento del M.A.S.
La posición respecto al tiempo del cuerpo en un movimiento armónico simple es:
$$x(t)=A\cos(\omega t+\phi),\quad \omega=\sqrt{\frac{k}{m}}$$
### Demostración
- Usando la segunda ley de newton en la condición del M.A.S.:
$$m\frac{\mathrm d^2x}{\mathrm dt^2}=-kx$$
$$\frac{\mathrm d^2x}{\mathrm dt^2}+\frac{k}{m}x=0$$
- Sea $\omega =\sqrt{\dfrac{k}{m}}$ (Frecuencia angular)
$$\frac{\mathrm d^2x}{\mathrm dt^2}+\omega ^2x=0$$
$$x(t)=c_1e^{i\omega t}+c_2e^{-i\omega t},\quad c_1,c_2\in\mathbb C,\quad \overline c_1=c_2$$
$$x(t)=(c_1+c_2)\cos(\omega t)+i(c_1-c_2)\sin(\omega t)$$
$$x(t)=C_1\cos(\omega t)+C_2\sin(\omega t)$$
- Sea $A=\sqrt{C_1^2+C_2^2}$, $\tan(\phi_1)=\dfrac{C_1}{C_2}$ y $\tan(\phi_2)=-\dfrac{C_2}{C_1}$    
$$x(t)=A\sin(\omega t+\phi_1)=A\cos(\omega t+\phi_2)$$
$$\blacksquare$$
# Energía mecánica de M.A.S.
Por definición de energía mecánica:
$$E_m=K+U$$
$$E_m=\frac{1}{2}m{\dot{x}}^2+\frac{1}{2}kx^2$$
$$E_m=\frac{1}{2}kA^2=\frac{1}{2}mv_{max}^2$$
La energía mecánica es constante.

---
**Consecuencias:**
- La velocidad máxima es: $v_{max}=\omega A$ 
