# SIR-infectious-disease-model

import numpy as np
import matplotlib.pyplot as plt


N = 1000        
I0 = 1          
R0 = 0          
S0 = N - I0 - R0 

beta = 0.3      
gamma = 0.1     

days = 160      
dt = 0.1        
steps = int(days / dt)


t = np.linspace(0, days, steps)
S = np.zeros(steps)
I = np.zeros(steps)
R = np.zeros(steps)

S[0], I[0], R[0] = S0, I0, R0


for k in range(steps - 1):
    dS = -beta * S[k] * I[k] / N
    dI = (beta * S[k] * I[k] / N) - gamma * I[k]
    dR = gamma * I[k]
    
    S[k + 1] = S[k] + dS * dt
    I[k + 1] = I[k] + dI * dt
    R[k + 1] = R[k] + dR * dt


plt.figure(figsize=(10, 6))
plt.plot(t, S, label="Susceptible (S)", color="blue")
plt.plot(t, I, label="Infected (I)", color="red")
plt.plot(t, R, label="Recovered (R)", color="green")

plt.title("SIR Epidemic Model Simulation")
plt.xlabel("Time (days)")
plt.ylabel("Number of People")
plt.legend()
plt.grid(True)
plt.show()