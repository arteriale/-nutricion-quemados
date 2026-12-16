# Nutrición enteral en quemados pediátricos

Aplicación web estática y PWA opcional. No requiere cuenta, servidor de cálculo ni instalación para abrir el enlace. Todos los cálculos se ejecutan en el navegador.

## Publicar gratis con GitHub Pages
1. Crea un repositorio público en GitHub, por ejemplo `nutricion-quemados`.
2. Sube **todos** los archivos de esta carpeta a la raíz del repositorio.
3. En **Settings → Pages → Build and deployment**, selecciona `Deploy from a branch`, rama `main`, carpeta `/ (root)` y guarda.
4. GitHub generará una URL `https://TU-USUARIO.github.io/nutricion-quemados/` para compartir.
5. Abre la URL en cada dispositivo. En móviles se puede añadir a pantalla de inicio. Después de la primera carga, la PWA puede funcionar sin conexión.

## Qué incluye
- Ecuación energética de Galveston del archivo original, con SCT/SCTQ.
- Metas de macros: HC 60%, proteína 25%, lípidos 15%. Semáforo de distribución: HC 60–70%, proteína 20–25%, lípidos 15–25%.
- Meta proteica en g/kg/día, con alerta si la meta o el aporte superan 4 g/kg/día.
- Mezcla de múltiples fórmulas y captura de volumen en mL/día o mL/h.
- Alitraq, Alfaré, NAN 1 al 13%, PreNAN líquido, PreNAN polvo, Fresubin Fibra y fórmulas personalizadas.
- Tabla de micronutrientes para quemados pediátricos, aporte conocido por fórmula, captura de suplemento y comparación con el objetivo disponible.
- Nota clínica copiable y diseño adaptable a móvil/escritorio.

## Procedencia de datos y límites
- Alitraq: ficha técnica de Abbott, composición aproximada por 100 mL.
- Alfaré: etiqueta Nestlé 2022, columna por 100 kcal convertida a 100 mL (100 kcal = 148.7 mL). Cromo y molibdeno ND.
- NAN 1 Optipro al 13%: etiqueta por 100 g de polvo (519 kcal, P 9.6 g, L 27.7 g; HC 57.8 g de NAN Prebio) × 0.13. Electrolitos y micronutrientes ND.
- Vitamina D: 400–800 UI/día, de la hoja de cálculo de la unidad.
- PreNAN líquido: PLM, composición por 100 mL.
- PreNAN polvo: ficha de Nestlé México, columna por 100 kcal convertida a 100 mL usando 81 kcal/100 mL de dilución estándar.
- Fresubin Fibra: macros, fibra y electrolitos se cargan con los valores comunicados para la lata de 236 mL. Se desconocen las cantidades cuantitativas de vitaminas y oligoelementos en la ficha pública consultada, por lo que quedan como ND. La presencia del nutriente en la lista de ingredientes no permite inferir su cantidad.
- Los objetivos de micronutrientes quemados proceden de la tabla de Clark et al. reproducida en el consenso internacional de micronutrientes pediátricos. Solo se comparan nutrientes con objetivo explícito. Folato: 1,000 µg tres veces por semana. Los valores ND no se interpretan como cero.
- Los campos de composición por fórmula son editables para incorporar fichas técnicas locales o actualizadas.

## Referencias principales
- Pediatric burn nutrition consensus: https://aspenjournals.onlinelibrary.wiley.com/doi/10.1002/jpen.1990
- Nutrition in Pediatric Burns (2024): https://pmc.ncbi.nlm.nih.gov/articles/PMC11090660/
- Abbott Alitraq: https://dam.abbott.com/es-es/nutrition/e/Nutricion%20%28adulta%20e%20infantil%29%20-%20Dietas%20estandar%20por%20patologia%20-%20Funcion%20gastrointestinal%20alterada%20-%20ALITRAQ.pdf
- PLM PreNAN líquido: https://www.medicamentosplm.com/Home/productos/prenan.liquido/120/101/53952/106
- Nestlé PreNAN polvo: https://www.nestlefamilynes.com.mx/sites/default/files/2021-08/nan_especialidades_pre_nan.pdf
- Fresenius Kabi México Fresubin Fibra: https://www.fresenius-kabi.com/mx/products/fresubin-fibra

## Seguridad
- No hay base de datos ni transmisión de datos del paciente.
- No se genera una prescripción automática de suplementos. La tabla es una comparación de aporte conocido con referencias publicadas, no una orden médica.
- Validar indicación, composición por presentación, dilución, tolerancia, límites máximos tolerables, laboratorios y duración con el equipo tratante antes de uso asistencial.