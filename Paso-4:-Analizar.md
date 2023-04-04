En esta sección se comparten los resultados en tablas y gráficos resultantes del paso 3 (revisar) para realizar un análisis detallado del caso:

Queremos saber más información sobre las variables (columnas) y observaciones (filas) que contiene nuestra base de datos, así como su tipo de dato, su tamaño y la información que contienen; por lo tanto aplicamos un str con el siguiente comando:

str(Quejas)

Y nos muestra el siguiente resultado: Nos indica que nuestra base de datos tiene 81,883 observaciones y 24 variables, gracias al str() podemos conocer el tipo de datos con los que trabajaremos.

![](https://drive.google.com/file/d/1rk_C7T_6gXsmrOREnLg5mI00ThdOsJP1/view?usp=share_link)

Para abordar el problema asignado, deseamos identificar las categorías del tipo de reclamación, y lo más sencillo es verlo en un gráfico de pastel. Por lo tanto, ocupamos las siguiente línea de código en R para ello:

ggplot(Quejas, aes(x = "", fill = TIPO_RECLAMACION)) +
  geom_bar(width = 1, stat = "count") +
  coord_polar(theta = "y") +
  theme_void() +
  labs(title = "Distribución de las quejas por motivo")


Este código utiliza la librería ggplot2 para crear el gráfico de pastel. La función geom_bar() traza un gráfico de barras con una barra por cada categoría de motivo de reclamación. La opción coord_polar(theta = "y") convierte el gráfico de barras en un gráfico de pastel. La función theme_void() elimina el fondo y los ejes del gráfico. La función labs() establece el título del gráfico.

![](https://drive.google.com/file/d/19fRg7GgA9omuMpNno5c9MAs5cyroXPsT/view?usp=share_link)

A continuación se muestran las 10 empresas con más quejas en el modo de compra por internet con sus respectivos tipos de quejas:

https://docs.google.com/document/d/1somA5B87AI0Qo1dgwAzkXT3b9EgGJKAV5VTGAsaZy5c/edit?usp=share_link

El documento anterior nos lleva al siguiente paso.