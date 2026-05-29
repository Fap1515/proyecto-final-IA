# Repositorio de Código: Detección Automática de Signos de Tuberculosis Pulmonar mediante Rayos X con YOLO
Por: Felipe Arcila y Steven Oviedo
## Descripción del Proyecto
Este repositorio contiene el código y los recursos necesarios para la ejecución de un modelo predictivo basado en la arquitectura YOLO. El sistema está diseñado para la localización automatizada de signos radiológicos asociados a la tuberculosis pulmonar en radiografías de tórax, funcionando como una herramienta de apoyo para el diagnóstico clínico.
## Bases de Datos Utilizadas y Referencias
El desarrollo de la arquitectura neuronal dependió de dos conjuntos de datos radiológicos para las diferentes fases de entrenamiento:
- ChestXray8: Se empleó un subconjunto preanotado para la detección de ocho patologías torácicas generales. Este conjunto de datos masivo facilitó la fase de preentrenamiento, permitiendo a la red neuronal desarrollar una comprensión anatómica robusta y priorizar la sensibilidad en la detección de lesiones tempranas.
- VinBigData Chest X Ray Abnormalities Detection (VinDr): Constituye el conjunto de datos principal para la sintonización fina del modelo. Se tomaron solo seis categorías morfológicas amplias compatibles con los signos de tuberculosis (Consolidación, Infiltración, Opacidad Pulmonar, Nódulo/Masa, Efusión Pleural y Otras Lesiones). Las imágenes se procesaron utilizando ecualización adaptativa de histogramas (CLAHE) para maximizar el contraste radiológico local sin amplificar el ruido de fondo.
### Referencias usadas para la implementación:
- VinBigData Chest X Ray Abnormalities Detection. Kaggle Competitions, 2020.
- Wang, X., et al. ChestXray8: Hospital Scale Chest X Ray Database and Benchmarks on Weakly Supervised Classification and Localization of Common Thorax Diseases. CVPR, 2017.
- raddar, Popular X ray image normalization techniques. Kaggle Notebooks, 2021. Análisis de preprocesamiento para el desafío VinBigData Chest X ray Abnormalities Detection.
## Librerías necesarias
- Ultralytics
- Ensemble Boxes
- OpenCV
- PyTorch
- Pandas
- NumPy
## Instrucciones de Ejecución
### Ejecución de Inferencia (Predicción)
El proceso de inferencia puede realizarse mediante el notebook alojado en Kaggle o en un entorno de cómputo local. El notebook se encuentra disponible en: https://www.kaggle.com/code/felipear/proyecto-ia-ejecuci-n

• Ejecución directa en Kaggle: Puede acceder al notebook en la plataforma. Para analizar una radiografía, debe cargar el archivo de imagen de interés en el entorno del notebook (directorio de entrada o de trabajo) y actualizar la variable ubicacion_imagen con la ruta correspondiente al archivo cargado. Asegúrese de que la variable de ruta para los pesos apunte a la ubicación correcta del archivo tuberculosis_best.pt.

• Ejecución local: Descargue los pesos definitivos desde el repositorio oficial: https://www.kaggle.com/datasets/felipear/tuberculosis-best-pt. Posteriormente, en el archivo proyecto-ia-ejecuci-n.ipynb, actualice la variable de ruta apuntando al archivo de pesos local y a la ruta de la imagen que desea escanear. Finalmente, ejecute el bloque de código de inferencia.

### Entrenamiento y Reentrenamiento
El archivo proyecto-ia-entrenamiento.ipynb no debe ser ejecutado bajo condiciones normales de uso, ya que el modelo se encuentra entrenado. Su ejecución debe reservarse exclusivamente para casos donde se requiera un reentrenamiento.

• Entrenamiento en Kaggle: Se recomienda acceder a través del enlace https://www.kaggle.com/code/felipear/proyecto-ia-entrenamiento. Al abrirlo desde la plataforma, los conjuntos de datos (inputs) se cargarán automáticamente. Basta con ajustar los parámetros hiperbólicos o añadir nuevas configuraciones de entrenamiento según se desee.

• Entrenamiento Local: Si decide ejecutar este entorno en un servidor local, es imperativo descargar previamente todos los datasets presentes en el input de Kaggle. Posteriormente, deberá actualizar manualmente todas las rutas de los archivos dentro del código para que coincidan con la ubicación en su máquina local.
## Declaración de Uso de Inteligencia Artificial (AI Usage Statement)
Durante el desarrollo del presente proyecto, se utilizaron modelos de lenguaje de inteligencia artificial como herramientas de asistencia técnica.

• Herramientas de IA utilizadas: Gemini.
• Propósito de uso: Asistencia analítica, resolución de problemas de programación y optimización de flujos de trabajo computacionales.
• Secciones del proyecto respaldadas: Las herramientas apoyaron la depuración del entorno de ejecución virtual, la estructuración de algoritmos de preprocesamiento, la formulación de comandos de consola y la redacción de documentación técnica.

Se asume la total responsabilidad sobre el código, los parámetros de entrenamiento y los resultados reportados. Todo el trabajo y la lógica matemática subyacente han sido comprendidos a cabalidad, validados empíricamente y pueden ser explicados sin dependencia de las herramientas
