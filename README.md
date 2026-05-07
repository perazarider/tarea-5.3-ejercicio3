# tarea-5.3-ejercicio3

import numpy as np
import matplotlib.pyplot as plt
from scipy.interpolate import interp1d

# Datos experimentales (Velocidad vs Consumo)
x_points = np.array([40, 60, 80, 100, 120, 140])   # Velocidad (km/h)
y_points = np.array([6.5, 5.8, 5.5, 5.7, 6.2, 7.0])  # Consumo (L/100 km)

# Interpolaciones segmentadas
linear_interp = interp1d(x_points, y_points, kind='linear')
quadratic_interp = interp1d(x_points, y_points, kind='quadratic')
cubic_interp = interp1d(x_points, y_points, kind='cubic')

# Puntos para graficar
x_vals = np.linspace(40, 140, 200)
y_linear = linear_interp(x_vals)
y_quadratic = quadratic_interp(x_vals)
y_cubic = cubic_interp(x_vals)

# Gráfica
plt.figure(figsize=(8,5))
plt.plot(x_vals, y_linear, label="Lineal", color="blue")
plt.plot(x_vals, y_quadratic, label="Cuadrática", color="green")
plt.plot(x_vals, y_cubic, label="Cúbica", color="purple")
plt.scatter(x_points, y_points, color="red", label="Datos originales")
plt.xlabel("Velocidad (km/h)")
plt.ylabel("Consumo (L/100 km)")
plt.title("Interpolación segmentada - Consumo de combustible")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("consumo_combustible_segmentada.png")
plt.show()
