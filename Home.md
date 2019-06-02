# IoT-GMCL
Generic Module Configuration Language is an standardized language to configure transformation modules in IoT transformation processes

## What is GMCL

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

## Intoducción
GMCL o Generci Module Configuracion Language es un lenguaje de parametrización pensado para configurar los diferentes pasos de las transformaciones a aplicar durante un proceso de transformación de un dato (valor raw o no), permitiendo realizar conversiones estandarizadas hasta obtener el resultado en el formato deseado.

Ejemplos de estas transformaciones son: escalado, cambio de unidades, renombrado del dispositivo, renombrado de la señal, eliminación de señales,...

Este lenguaje de decodificación se define bon una lista de elementos, cada uno de estos elementos contiene dos camos_
 - Device: Elemento o dispositivo sobre el que habrá que aplicar las reglas definidas en dicho elemento.
 - QIDfunction: Función de concatenación para obtener el nombre cualificado del dispositivo.
 - QNfunction: Función de concatenación para obtener el nombre cualificado de las señales.
 - do: Lista de transformaciones. 
       Cada una de estas transformaciones a su vez se compone de:
     - HWID: Lista de IDs a los que aplciar las relgas descritas en este elemento
     - Reglas: Un conjunto de reglas según el proceso a que aplicar a la inromación

## Versioning

We use [SemVer](http://semver.org/) for versioning. 

## Authors

* **Iván Perea Fuentes** - *Initial work* - [IvanOfThings](https://github.com/IvanOfThings)


## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details
