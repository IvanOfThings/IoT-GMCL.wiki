### Concatenation Functions: Qualified ID y Qualified Name functions
Los valores de Qualified ID y Qualified Name se obtienen a través de una función que actua sobre los parametros y concatenandolos de una forma especifica con la información configurada en la función de transformación.
Las funciones de transformación de concatenación se comportan de la siguiente forma:
	<0><prefix><1><middle><2><postfix><3>   , donde las posiciones <0>, <1>, <2> y <3> son posiciones donde se pueden ubicar los parametros de entrada.
	
Para ello, la función de transformación consta de 7 parámetros, tres de ellos: prefix, middle y postfix son constantes cuya posición en la concatenación son fijos (admiten la cadena vacía como opción). Los últimos cuatro campos <field1>_order, <field1>_position, <field2>_order y <field2>_position indican; "position"  la posicion que ocupará el parametro dentro de los comentados anteriormente <0>, <1>, <2> o <3>, y "order" en caso de coincidir en la misma posición se combinarán según el valor del campo order, concatenando primero el elemento con orden menor de ambos. En caso de que ambos tengan el mismo orden se dará prioridad al valor del <field1> por delante del valor del <field1>.

#### QIDfunction
La función de concatenación para el ID cualificado consta de los campos:
	<field1>: deviceType
	<field2>: HWID

El ejemplo siguente muestra un ejemplo de configfuración de la función de concatenación para obtener el Qualified ID del dispositivo, si tenemos los valores <deviceType> = "devT1" y el <HWID> = "12345" 
```
    "QIDfunction": {
	"prefix": "pre_",
	"middle": ".mid.",
	"postfix": "_post",
	"deviceType_position": 1,
	"deviceType_order": 0,
	"HWID_position": 2,
	"HWID_order": 0
    }
```
Tendremos el siguiente valor de Qualified ID como valor resultante:
	"pre_devT1.mid.12345_post"
	
Ejemplo 2:
```
    "QIDSymbol": {
	"prefix": "pre_",
	"middle": "",
	"postfix": "_post",
	"deviceType_position": 1,
	"deviceType_order": 0,
	"HWID_position": 1,
	"HWID_order": 0
    }
```
Tendremos el siguiente valor de Qualified ID como valor resultante:	"pre_devT112345_post"

Ejemplo 3:
```
    "QIDSymbol": {
	"prefix": "pre_",
	"middle": "",
	"postfix": "_post",
	"deviceType_position": 1,
	"deviceType_order": 1,
	"HWID_position": 1,
	"HWID_order": 0
    }
```
Tendremos el siguiente valor de Qualified ID como valor resultante:	"pre_12345devT1_post"

#### QNfunction
La función de concatenación para el Nombre cualificado consta de los campos:
	<field1>: Nombre organizacional si existe o ID cualificado en caso contrario.
	<field2>: Nombre de la señal renombrado u original en caso de que no haya sido renombrado.

El ejemplo siguente muestra un ejemplo de configfuración de la función de concatenación para obtener el Qualified Name de la señal, si tenemos los valores <orgName> = "taller" y el <signal> = "temperatura" 
```
    "QIDfunction": {
	"prefix": "pre_",
	"middle": ".mid.",
	"postfix": "_post",
	"orgName_position": 1,
	"orgName_order": 0,
	"signal_position": 2,
	"signal_order": 0
    }
```
Tendremos el siguiente valor de Qualified ID como valor resultante:	"pre_taller.mid.temperatura_post"
	
Un ejemplo más habitual sería el siguiente:
```
    "QIDfunction": {
	"prefix": "",
	"middle": "_",
	"postfix": "",
	"orgName_position": 1,
	"orgName_order": 0,
	"signal_position": 2,
	"signal_order": 0
    }
```
Tendremos el siguiente valor de Qualified ID como valor resultante:	"taller_temperatura"
	
## Etiqueta "do":
En la etiqueta do tenemos las reglas a aplicar

### HWID: lista de IDs de dispositivos a los que aplicar las reglas
El HWID o Hardware ID, es el identificador que se utilizará en el mensaje para poder identificar a los dispositivos registradores que emiten la información. Estos HWIDs pueden corresponderse con información física del dispositvo como el número de serie, IMEI, MAC, como se muestra en los ejemplos.

Serial Numbers:
```
    "HWID": [
      "471C3505",
      "571C3506",
      "22342308",
      "21233434"
    ]
```
IMEIs:
```
    "HWID": [
      "451236200698231",
			...
    ]
```

MACs:
```
    "HWID": [
      "fe:e3:3f:d3:33:43:d0"
			...
    ]
```


