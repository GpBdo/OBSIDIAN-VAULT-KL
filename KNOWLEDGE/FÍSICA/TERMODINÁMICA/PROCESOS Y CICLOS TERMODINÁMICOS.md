# PROCESOS TERMODINÁMICOS
Un proceso termodinámico es un cambio de estado de las variables termodinámicas de un sistema.
## Proceso isobárico
En un proceso isobárico la presión del sistema se mantiene constante.
### Trabajo en un proceso isobárico:
- Del trabajo de frontera obtenemos:
$$\delta W=P\,\mathrm dV\implies\int\delta W=P\int^{V_2}_{V_1}\mathrm
dV$$
$$ \bbox[10px, border: 1.5px solid currentColor]{W_{1\to2}=P(V_2-V_1)} $$
## Proceso isotérmico
En un proceso isotérmico la temperatura del sistema se mantiene constante.
### Trabajo en un proceso isotérmico:
- Del trabajo en frontera obtenemos:
$$\delta W=P\,\mathrm dV$$
- De la ecuación universal de los gases ideales:
$$P=\frac{nRT}{V}$$
- Reemplazando:
$$\delta W=\frac{nRT}{V}\,\mathrm dV\implies\int\delta W=nRT\int^{V_2}_{V_1}\frac{1}{V}\,\mathrm dV$$
$$ \bbox[10px, border: 1.5px solid currentColor]{W_{1\to2}=nRT\ln\left(\frac{V_2}{V_1}\right)} $$
## Proceso isocórico
En un proceso isocórico el volumen del sistema se mantiene constante
### Trabajo en un proceso isocórico
- Dado que el volumen $V$ es constante, entonces $\mathrm dV=0$:
$$\delta W=P\,\mathrm dV=0$$
$$ \bbox[10px, border: 1.5px solid currentColor]{W_{1\to2}=0} $$
## Proceso adiabático
En un proceso adiabático el sistema no recibe ni expulsa energía térmica en forma de calor.
### Trabajo en un proceso adiabático
- De la primera ley de la termodinámica obtenemos:
$$\delta Q=\delta W+\mathrm dU$$
- El calor transferido o recibido es 0 y de la definición de capacidad calorífica molar a volumen constante, entonces:
$$\delta W=-nC_V\,\mathrm dT\implies\int\delta W=-nC_V\int^{T_2}_{T_1}\mathrm dT$$
$$W_{1\to2}=-nC_V(T_2-T_1)=-nC_V\left(\frac{P_2V_2}{nR}-\frac{P_1V_1}{nR}\right)$$
$$W_{1\to2}=-\frac{C_V}{R}(P_2V_2-P_1V_1)=-\frac{C_V}{C_P-C_V}(P_2V_2-P_1V_1)$$
$$ \bbox[10px, border: 1.5px solid currentColor]{W_{1\to2}=-\frac{P_2V_2-P_1V_1}{\gamma-1}} $$
### Relación con índice adiabático
- De la ecuación universal de los gases ideales:
$$PV=nRT\implies V\,\mathrm dP+P\,\mathrm dV=nR\,\mathrm dT$$
- Reemplazando en la primera ley de la termodinámica:
$$0=nC_V\left(\frac{P\,\mathrm dV+V\,\mathrm dP}{nR}\right)+P\,\mathrm dV$$
$$0=C_V(P\,\mathrm dV+V\,\mathrm dP)+RP\,\mathrm dV=C_VV\,\mathrm dP+C_PP\,\mathrm dV$$
$$0=\frac{\mathrm dP}{P}+\gamma\frac{\mathrm dV}{V}\implies\int 0=\int\frac{\mathrm dP}{P}+\gamma\int\frac{\mathrm dV}{V}$$
$$\text{cte}=\ln(P)+\gamma\ln(V)$$
$$ \bbox[10px, border: 1.5px solid currentColor]{PV^\gamma=\text{constante}} $$
