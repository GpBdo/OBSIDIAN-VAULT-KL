# GAUSS'S LAW
## Integral form
The net electric flux through a closed surface of a enclosed source charge $q$ is: 
$$\bbox[10px, border: 1.5px solid currentColor]{\oint_S\vec E\cdot\mathrm d\vec A=\frac{{q}}{\epsilon_0}}$$
### Proof
- Let $S$ a closed surface enclosing the electrical charge $q$
- Let $\mathrm d\Phi$ the flux through the surface $\mathrm d\vec S$ located in $\vec r$ respect to the electric charge $q$:
$$\mathrm d\Phi=\vec E\cdot\mathrm d\vec S=\frac{1}{4\pi\epsilon_0}\frac{q}{r^2}\hat r\cdot\mathrm d\vec S$$
- Notice the solid angle in the expression:
$$\mathrm d\Omega=\frac{\hat r\cdot\mathrm d\vec S}{r^2}$$
- Replacing:
$$\mathrm d\Phi=\frac{q}{4\pi\epsilon_0}\,\mathrm d\Omega$$
$$\oint_S\mathrm d\Omega=4\pi$$
$$\Phi=\oint_S\vec E\cdot\mathrm d\vec S=\frac{q}{4\pi\epsilon_0}\oint_S\,\mathrm d\Omega=\frac{q}{\epsilon_0}$$
$$\blacksquare$$
## Differential form
The divergence of a electric field $\vec E$ in a point which volumetric electric charge density of that point is $\rho$ is:
$$\bbox[10px, border: 1.5px solid currentColor]{\nabla\cdot\vec E=\frac{\rho}{\epsilon}}$$
### Proof
- Using the divergence theorem to $\Phi$:
$$\Phi=\oint_S\vec E\cdot\mathrm d\vec S=\iiint_V\nabla\cdot\vec E\,\mathrm dV=\frac{q}{\epsilon_0}$$
- Of the definition of volumetric electric charge definition:
$$\mathrm dq=\rho\,\mathrm dV\implies q=\iiint_V\rho\,\mathrm dV$$
- Replacing:
$$\iiint_V\nabla\cdot\vec E\,\mathrm dV=\iiint_V\frac{\rho}{\epsilon_0}\,\mathrm dV$$
- Using the vanishing theorem:
$$\nabla\cdot\vec E=\frac{\rho}{\epsilon_0}$$
$$\blacksquare$$
---
# CURL IN ELECTRIC FIELDS
In electrostatics, the electric field of a source charge is conservative, then the curl at any point except the location of the source charge is 0: 
$$\nabla\times\vec E=0$$
### Proof
- Let $S\subset\mathbb R^3\setminus\lbrace\vec0\rbrace$ be an arbitrary smooth, oriented open surface whose boundary $\partial S$ is a piecewise-smooth closed curve parameterized by $\vec r(t)$ for $t\in[a,b]$, with $\vec r(a)=\vec r(b)$.
- In spherical coordinates centered at the source charge $q$, $\vec E(\vec r)=\dfrac{1}{4\pi\epsilon_0}\dfrac{q}{r^2}\hat r$ and $\mathrm d\vec l=\mathrm dr\,\hat r+r\,\mathrm d\theta\,\hat\theta+r\sin\theta\,\mathrm d\phi\,\hat\phi$. Thus:
$$\vec E\cdot\mathrm d\vec l=-\mathrm d\left(\frac{1}{4\pi\epsilon_0}\frac{q}{r}\right)$$
- Integrating along $\partial S$ and using $\vec r(a)=\vec r(b)\implies r(a)=r(b)$:
$$\oint_{\partial S}\vec E\cdot\mathrm d\vec l=\int^b_a-\frac{\mathrm d}{\mathrm dt}\left(\frac{1}{4\pi\epsilon_0}\frac{q}{r(t)}\right)\mathrm dt=0$$
- By the Kelvin-Stokes theorem, since $S$ is an arbitrary oriented open surface:
$$\iint_S(\nabla\times\vec E)\cdot\mathrm d\vec S=\oint_{\partial S}\vec E\cdot\mathrm d\vec l=0$$
- Since $\nabla\times\vec E$ is continuous on $\mathbb R^3\setminus\lbrace\vec0\rbrace$ and its flux vanishes across every open surface $S$ in that domain, it follows that:
$$\nabla\times\vec E=0$$
$$\blacksquare$$
