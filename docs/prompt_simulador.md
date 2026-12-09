# Prompt para generar el simulador SimReacció

Este es el prompt completo con el que se ha generado el simulador de referencia (`SimReacció Reacciones químicas · Física y Química 4.º de ESO.html`). Lo redactó el docente siguiendo la especificación del Anexo XIV del TFM; el contenido científico es del docente y la herramienta de IA solo generó el código.

---

Actúa como desarrollador web especializado en recursos educativos de química para secundaria. Crea una página web educativa llamada **SimReacció** sobre las reacciones químicas para alumnado de 4.º de ESO (15-16 años) de Cataluña.

## 1. Público y objetivo
- Destinatarios: alumnado de 4.º de ESO de Física y Química.
- Objetivo: que el alumnado comprenda que en una reacción química los átomos se reorganizan, que la masa se conserva y que la velocidad de reacción depende de la temperatura y de la energía de activación (teoría de colisiones). También debe practicar el ajuste de ecuaciones y los cálculos con cantidad de materia.

## 2. Reacciones (ya ajustadas y verificadas por el docente; no las modifiques)
1. Formación de agua: 2 H2 + O2 → 2 H2O
2. Combustión del metano: CH4 + 2 O2 → CO2 + 2 H2O
3. Síntesis del amoníaco: N2 + 3 H2 → 2 NH3
4. Neutralización: HCl + NaOH → NaCl + H2O
5. Oxidación del hierro: 4 Fe + 3 O2 → 2 Fe2O3
6. Bicarbonato y vinagre: NaHCO3 + CH3COOH → CH3COONa + H2O + CO2

## 3. Qué debe mostrar el simulador (pestaña «Simulador»)
- Una caja (canvas) con moléculas en movimiento. Cada molécula se dibuja como un conjunto de círculos, uno por átomo, con los colores CPK: H blanco, C gris oscuro, N azul, O rojo, Na violeta, Cl verde y Fe marrón anaranjado. El número de átomos de cada elemento dibujados en cada molécula debe coincidir exactamente con su fórmula.
- La ecuación ajustada de la reacción elegida, con los coeficientes resaltados y los subíndices bien escritos.
- Una tabla con el recuento de átomos de cada elemento: en reactivos, en productos y total. El total no debe cambiar nunca.
- Una tabla con la masa de reactivos, la masa de productos y la masa total, en unidades de masa atómica (u). La masa total no debe cambiar nunca.
- Contadores de choques, de choques eficaces y del tiempo simulado.
- Un gráfico del número de moléculas de cada especie en función del tiempo.
- Un perfil de energía (reacción exotérmica) en el que la altura de la barrera de activación cambia con el nivel de energía de activación elegido.

## 4. Qué puede modificar el usuario
- La reacción, en un desplegable.
- El número inicial de moléculas de cada reactivo (de 0 a 30), con un deslizador.
- La temperatura (de 200 a 600 K). Al cambiarla, las velocidades se reescalan con la raíz cuadrada de T.
- La energía de activación en tres niveles: baja, media y alta.
- Botones de iniciar o pausar y de reiniciar.

## 5. Modelo físico y cálculos
- Las velocidades iniciales siguen una distribución normal en cada componente, con desviación proporcional a √(T/300).
- Los choques entre moléculas son elásticos (de igual masa) y los choques con las paredes rebotan.
- Un choque entre dos moléculas de reactivos diferentes es eficaz solo si el cuadrado de su velocidad relativa supera un umbral que depende de la energía de activación. En ese caso, se retiran los reactivos en las proporciones de la ecuación (las dos moléculas que chocan y, si hacen falta más, las más cercanas) y en ese punto aparecen los productos correspondientes. Si no hay suficientes reactivos, el choque es elástico.
- Los parámetros deben hacer que, con los valores por defecto, la reacción avance de forma visible en unos 10-20 segundos, que al aumentar la temperatura sea claramente más rápida y que al aumentar la energía de activación sea más lenta.
- Masas atómicas: H = 1; C = 12; N = 14; O = 16; Na = 23; Mg = 24,3; Al = 27; Cl = 35,5; Ca = 40; Fe = 55,8; Zn = 65,4.
- Incluye un analizador de fórmulas (con paréntesis) para calcular masas molares y contar átomos, y una comprobación al cargar la página que verifique que cada reacción está ajustada y que la geometría de cada molécula coincide con su fórmula.

## 6. Ejercicios, juego y cuestionario
- Pestaña «Ajusta»: 12 ecuaciones sin ajustar en tres niveles (básico, medio y reto). El usuario escribe los coeficientes y una tabla muestra en tiempo real los átomos de cada elemento a cada lado, marcando en rojo los que no coinciden. Botones de comprobar, siguiente y pista. Si la ecuación está ajustada pero los coeficientes se pueden simplificar, se indica.
  - Básico: H2 + O2 → H2O; N2 + H2 → NH3; Mg + O2 → MgO; H2 + Cl2 → HCl.
  - Medio: CH4 + O2 → CO2 + H2O; Na + H2O → NaOH + H2; Al + O2 → Al2O3; Zn + HCl → ZnCl2 + H2.
  - Reto: C3H8 + O2 → CO2 + H2O; Fe2O3 + CO → Fe + CO2; C2H6 + O2 → CO2 + H2O; Al + HCl → AlCl3 + H2.
- Pestaña «Calcula»: seis problemas en tres niveles, con la respuesta numérica (se acepta coma decimal y una tolerancia del 1,5 %) y la solución paso a paso:
  1. Masa molar del H2O (18 g/mol).
  2. Moles en 36 g de agua (2 mol).
  3. Masa de agua a partir de 4 g de H2 según 2 H2 + O2 → 2 H2O (36 g).
  4. Masa de CO2 al quemar 8 g de metano (22 g).
  5. Masa de CO2 a partir de 1,00 g de NaHCO3 con exceso de vinagre (0,52 g).
  6. Reactivo limitante: 4 g de H2 y 16 g de O2, masa máxima de agua (18 g; el O2 es el limitante).
- Pestaña «Juego»: contrarreloj de 60 segundos para ajustar ecuaciones aleatorias de los niveles básico y medio, con un punto por ecuación correcta y el récord guardado en el navegador.
- Pestaña «Cuestionario»: ocho preguntas de opción múltiple, con corrección inmediata y puntuación final, sobre la reorganización de los átomos, la conservación de la masa, la temperatura y la velocidad, el ajuste de ecuaciones, la superficie de contacto, la masa molar del CO2, la neutralización y la pérdida de masa en un vaso abierto.
- Pestaña «Glosario»: tabla de términos en catalán y en castellano con su significado.

## 7. Textos en dos lenguas
- Todos los textos (títulos, botones, instrucciones, mensajes, ejercicios, preguntas y glosario) deben estar en catalán y en castellano.
- Un botón en la cabecera cambia de lengua al instante sin perder el estado. La lengua por defecto es el catalán, y la elección se recuerda en el navegador.

## 8. Requisitos técnicos y de accesibilidad
- Un único archivo HTML con el CSS y el JavaScript integrados, sin bibliotecas externas y que funcione sin conexión a internet.
- Sin datos personales ni registros de usuario. Si se usa localStorage, debe ir dentro de try/catch.
- Diseño adaptable a móvil (desde 375 px de ancho, sin desplazamiento horizontal) y modo oscuro automático.
- Buen contraste, letra de al menos 16 px, controles accesibles con el teclado, etiquetas aria y foco visible.
- Pie de página con la licencia (código MIT; contenidos CC BY-SA 4.0) y la advertencia de que la representación es simplificada y no está a escala.

## 9. Pruebas de aceptación
1. En las seis reacciones, el total de átomos de cada elemento y la masa total son iguales antes y después de reaccionar.
2. Al elegir la combustión del metano, el recuento inicial con 6 CH4 y 12 O2 indica 6 C, 24 H y 24 O.
3. Con la misma reacción y las mismas cantidades, a 600 K quedan menos reactivos al cabo de 10 s que a 200 K.
4. Con la energía de activación alta, la reacción es más lenta que con la baja.
5. Al cambiar de lengua, todos los textos visibles cambian.
6. En «Ajusta», 2 H2 + O2 → 2 H2O se da como correcto; 4 H2 + 2 O2 → 4 H2O, como ajustado pero simplificable; y un coeficiente 0, negativo o vacío, como incorrecto.
7. En «Calcula», escribir texto en lugar de un número muestra un aviso, sin error.
8. La consola del navegador no muestra errores.

Entrega solo el código completo del archivo `index.html`.

---

## Prompts de iteración

Después de cada versión, el docente probó la página con la lista de validación del simulador (Anexo VII del TFM) y, si encuentra un error, lo corrige con una petición concreta. Algunos ejemplos reales del desarrollo del simulador de referencia:

- «Con los valores por defecto, en 10 segundos casi no hay choques eficaces y la reacción apenas avanza. Aumenta la velocidad de las partículas y reduce el umbral de energía para que, a 300 K y con energía de activación media, la reacción avance de forma visible en unos 10-20 segundos, manteniendo el efecto de la temperatura y de la energía de activación.»
- «Al cambiar el tamaño de la ventana, todas las partículas se amontonan contra la pared izquierda. Al redimensionar, escala sus posiciones en proporción al nuevo tamaño de la caja.»
- «En la pestaña Ajusta, los subíndices aparecen separados de los símbolos (se ve "H 2" en lugar de H₂). Corrígelo sin cambiar el resto del diseño.»
- «En Calcula se acepta 17,6 como respuesta correcta para la masa molar del agua (18 g/mol). Reduce la tolerancia al 1,5 %.»
