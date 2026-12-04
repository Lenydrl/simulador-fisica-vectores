# Simulador de Física y Vectores

Una herramienta para estudiantes de física: tiro parabólico animado, suma de vectores en 2D y conversor de unidades físicas. Todo en un solo archivo HTML, sin internet y sin instalar nada.

## Qué hace

**1. Tiro parabólico**
Escribe la velocidad inicial (v₀), el ángulo, la altura inicial (y₀) y elige la gravedad: Tierra (9.81 m/s²), Luna (1.62 m/s²), Marte (3.71 m/s²) o una personalizada. Pulsa **Lanzar** y mira la trayectoria animada en el lienzo. Calcula automáticamente:
- Alcance R, altura máxima H<sub>máx</sub> y tiempo de vuelo t, con sus fórmulas.
- Componentes de velocidad v<sub>x</sub> y v<sub>y</sub>.

**2. Suma de vectores en 2D**
Agrega vectores por magnitud y ángulo, se dibujan en el plano cartesiano y se calcula la resultante (magnitud y ángulo) con sus componentes x e y.

**3. Conversor de unidades físicas**
Longitud, masa, velocidad, fuerza, energía y presión. Por ejemplo: 100 km/h = 27.78 m/s, 1 atm = 101325 Pa.

## Casos que maneja bien

- Ángulo de 90°: el alcance es exactamente 0 m, sin residuos de punto flotante.
- Ángulos negativos o mayores de 360°: se normalizan.
- Gravedad 0: el proyectil va en línea recta y la animación se detiene al salir del lienzo, sin bucles infinitos.

## Cómo usarlo

Abre `index.html` en cualquier navegador. No necesita internet.

Uso libre.
