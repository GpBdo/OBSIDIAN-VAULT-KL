# DENSIDAD
## OBJETIVO
Determinar la densidad media de algunos cuerpos mediante la aplicación del Principio de Arquímedes.

---
## EXPERIMENTO N°1
### MATERIALES
- Tres objetos cuyas densidades se determinarán
- Un vaso grande
- Un recipiente
- Una pipeta sin graduar
- Una balanza con dos jinetillos de $10\,\text g$ y uno de $1\,\text g$  
---
## FUNDAMENTO TEÓRICO
### DENSIDAD
La densidad de un material se define matemáticamente como la relación entre la masa y su volumen, esto nos indica físicamente la cantidad de masa que hay en una unidad de volumen. La densidad de un cuerpo no homogéneo varía de una parte del cuerpo a otra parte del mismo. 
$$\rho=\frac mV=\lim_{\Delta V\to\in^3}\frac{\Delta m}{\Delta V}\quad (kg\cdot m^{-3})$$
Para $T=0^{\circ}$ y $P=1\,\text{atm}$, en unidades del SI:
- Agua: $1000$
- Fierro: $7960$
- Mercurio: $13600$
- Aire: $1.293$
- Aluminio: $2700$
- Cobre: $8930$
- Alcohol: $806$
- Helio: $0.178$
- Oro: $19300$
- Plomo: $11300$
- Gasolina: $680$
- Hidrógeno: $0.089$
### DENSIDAD MEDIA
La densidad media de un cuerpo es la relación entre la masa total y el volumen total de dicho cuerpo. Este nos indica la densidad promedio de las densidades de cada parte del cuerpo.
$$\rho_{media}=\frac {m_{\text{total}}}{V_{\text{total}}}$$
### PROPAGACIÓN DE ERRORES
Cuando se presentan errores en mediciones directas, estas propagan el error al calcular mediciones indirectas.
Sean $x$ e $y$ medidas indirectas y $V$ una medida indirecta donde $V=V(x,y)$, además se aproxima que $\Delta x\approx\mathrm dx$ y $\Delta y\approx\mathrm dy$, que son los errores obtenidos durante la medición, entonces:
$$\mathrm dV=\frac{\partial V}{\partial x}\mathrm dx+\frac{\partial V}{\partial y}\mathrm dy,\qquad\mathrm dV:\text{Error de la medida }V$$
#### Operaciones de los errores experimentales de 2 magnitudes
- Suma $=x+y\pm(\Delta x+\Delta y)$ 
- Resta $=x-y\pm(\Delta x+\Delta y)$  
- Producto $=xy\pm xy\left(\dfrac{\Delta x}{x}+\dfrac{\Delta y}{y}\right)$
- Cociente $=\dfrac xy\pm \dfrac xy\left(\dfrac{\Delta x}{x}+\dfrac{\Delta y}{y}\right)$
### FUNCIONAMIENTO DE LA BALANZA MOHR-WESTPHAL CON CONTRAPESO
La balanza de Mohr-Westphal consiste de un soporte regulable, cuyo extremo superior tiene una palanca con brazos desiguales. En el lado corto hay una estructura curva en forma de C con una aguja que sirve como referencia de nivel, acompañada de un contrapeso. En el lado largo se tiene una varilla delgada con 10 ranuras equidistantes, donde al final de dicha varilla hay un gancho del cual suspende una muestra .
El funcionamiento de esta balanza se basa en el equilibrio rotacional respecto al punto de apoyo de la palanca y con el principio de Arquímedes. 
Se coloca en un recipiente el líquido en el lado de la muestra y este se sumerge. Se busca que la aguja de la palanca y de la aguja de la estructura en C este alineada horizontalmente, probando con los jinetillos de diferentes pesos en la varilla de 10 ranuras.
$$\sum\tau=0\implies\sum_i m_i\cdot g\cdot x_i=E\cdot d$$
### EMPUJE
La fuerza ejercida por la presión hidrostática a un cuerpo sumergido en un fluido es (Principio de Arquímedes)
$$E=\rho_{\text{fluido}}\cdot V_{\text{sumergido}}\cdot g\quad(N)$$
### PROBLEMA DE ARQUÍMEDES
Sea las muestras $1$ y $2$ con densidades $\rho_1$ y $\rho_2$, entonces:
$$W_1=\rho_1V_1g\quad\ldots(\text I)$$
$$W_2=\rho_2V_2g\quad\ldots(\text{II})$$
- Del principio de Arquímedes:
$$E=\rho_f(V_1+V_2)g\quad\ldots(\text{III})$$
- Del peso del conjunto:
$$W=W_1+W_2$$
- Reemplazando $(\text I)$ y $(\text{II})$ en $(\text{III})$, entonces:
$$\frac{W_1}{\rho_1}+\frac{W_2}{\rho_2}=\frac{E}{\rho_f}$$
- Se obtiene el sistema para hallar los pesos de cada muestra del conjunto:
$$\begin{cases} W_1 + W_2 = W \\ \dfrac{W_1}{\rho_1} + \dfrac{W_2}{\rho_2} = \dfrac{E}{\rho_f} \end{cases}$$
$$\frac{W_1}{\rho_1}+\frac{W-W_1}{\rho_2}=\frac{E}{\rho_f}$$
$$W_1\left({\frac{1}{\rho_1}-\frac{1}{\rho_2}}\right)+\frac{W}{\rho_2}=\frac{E}{\rho_f}$$
$$W_1=\dfrac{\dfrac{E}{\rho_f}-\dfrac{W}{\rho_2}}{\dfrac{1}{\rho_1}-\dfrac{1}{\rho_2}}$$
---
## EXPERIMENTO N°1
### PROCEDIMIENTOS 
#### DETERMINACIÓN DE LA MASA DEL CUERPO
- Colocar el objeto $Q$ suspendido en el brazo mayor de la balanza
- Equilibrar mediante el contrapeso $C$
- Retirar el objeto sin tocar el contrapeso
- Restablecer el equilibrio de la balanza usando los jinetillos 
- Anotar la posición de los jinetillos
#### DETERMINACIÓN DEL EMPUJE
- Equilibrar la balanza con el peso $Q$ utilizando solamente el contrapeso $C$
- Colocar bajo $Q$ un recipiente con agua para sumergirlo totalmente
- Restablecer el equilibrio con los jinetillos
- Anotar la posición de los jinetillos
### CÁLCULOS Y RESULTADOS
- Determinar la densidad de cada una de las muestras usando los procedimientos anteriores.
- Unir ambas muestras y suponer desconocidos sus pesos y volúmenes individuales, medir el peso total y el empuje sobre el conjunto. Calcular el peso usando solo densidades relativas.
- Determinar la densidad de un cuerpo de menor densidad que la del agua. Se unirá el cuerpo con cada una de las muestras anteriores y realizar los procedimientos anteriores.

---
## BIBLIOGRAFÍA
Facultad de Ciencias. (2009). Experimento 17: Densidad y tensión superficial. En _Manual de laboratorio de física general_ (pp. 76–77). Universidad Nacional de Ingeniería.

$$\rho_{agua}Vg=E\quad\land\quad E+\text{peso}_{\text{agua}}=\text{peso}_{\text{aire}}$$
---
$$\rho_{\text{agua}}Vg=\text{peso}_{\text{aire}}-\text{peso}_{\text{agua}}$$
$$\rho_{\text{agua}}\frac{m}{\rho_{\text{cuerpo}}}g=\text{peso}_{\text{aire}}-\text{peso}_{\text{agua}}$$
$$\frac{\rho_{\text{agua}}}{\rho_{\text{cuerpo}}}=\frac{\text{peso}_{\text{aire}}-\text{peso}_{\text{agua}}}{\text{peso}_{\text{aire}}}$$
