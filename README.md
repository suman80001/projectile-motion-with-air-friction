# projectile-motion-with-air-friction

import numpy as np
import scipy as sp
from scipy.integrate import solve_ivp
from scipy.optimize import minimize
import matplotlib.pyplot as plt

# define the function f
def dSdt(t,S,B):
    x,vx,y,vy = S
    return [vx,
    -B*np.sqrt(vx**2+vy**2)*vx,
    vy,
    -1-B*np.sqrt(vx**2+vy**2)*vy]

# define friction B , initial velocity V and a few angles t1,t2,t3

B = 1
V = 1
t1 = 40*np.pi / 180
t2 = 45*np.pi / 180
t3 = 50*np.pi / 180

# solve the ODE

sol1 = solve_ivp(dSdt, [0,2], [y0== 0,V*np.cos(t1), 0, V*np.sin(t1)], t_eval=np.linspace(0,2,1000), args = (B,))
sol2 = solve_ivp(dSdt, [0,2], [y0== 0,V*np.cos(t2), 0, V*np.sin(t2)], t_eval=np.linspace(0,2,1000), args = (B,))
sol3 = solve_ivp(dSdt, [0,2], [y0== 0,V*np.cos(t3), 0, V*np.sin(t3)], t_eval=np.linspace(0,2,1000), args = (B,))

plt.plot(sol1.y[0],sol1.y[2], label = r'$\theta_0=40^{\circ}$')
plt.plot(sol2.y[0],sol2.y[2], label = r'$\theta_0=45^{\circ}$')
plt.plot(sol3.y[0],sol3.y[2], label = r'$\theta_0=50^{\circ}$')
plt.ylim(bottom=0)
plt.legend()
plt.xlabel('$x/g$' , fontsize = 20)
plt.ylabel('$y/g$' , fontsize = 20)
plt.show()
