
### Transformaciones

#### RemoveSignal

```
    "RemoveSignal": [
	"signal1",
	"signal2",
	"signal3"
			...
    ]
```

#### RenameSignal

```
	"RenameSignal": [
	    {
		"signalName": "batteryVoltage",
		"orgSignalName": "DLHS01.V_TBAT"
	    },
	    {
		"signalName": "pressure",
		"orgSignalName": "PRDH01.V_PRES"
	    }
	]
```
		
#### ScaleSignal

```
	"ScaleSignal": [
	    {
		"signal": "batteryVoltage",
		"EUMax": 1000,
		"EUMin": 0,
		"RAWMax": 1000,
		"RAWMin": 0,
		"toScale": true
	    },
	    {
		"signal": "pressure",
		"EUMax": 1000,
		"EUMin": 0,
		"RAWMax": 1000,
		"RAWMin": 0,
		"toScale": true
	    }
	]
```

#### DevicePrefix
El Device Prefix nos permite obtener el Nombre por el que la organización conoce la información del disopsitivo al que nos vamos a referir, y para ello se define una función que a partir del tipo de dispositivo y su HWID podemos obtener un identificador únic que podremos transformar en el nombre organizacional.

Como regla importante a tener en cuenta, podría haber diferentes dispositivos recopilando información pero que la organización entiende como el mísmo, por lo que podría darse el caso de que se requiera un subfjio que los diferencie.

La función de relación para obtener el identificador único se define como: Identificador único = f(<Device>,<HWID1>),
	si f(x,y)= concatena(x,".",y) tendríamos por ejemplo que para los valores device: "devT1" y HWID: "12345":
	   f("dev1", "12345") => "dev1.12345"
	
```
		"DevicePrefix": [
			{
				"qualifiedName": "<Device>.<HWID1>",
				"orgName": "<OrganizationalName01>"
			},
			{
				"qualifiedName": "<Device>.<HWID2>",
				"orgName": "<OrganizationalName02>"
			}
		]
```
La aplicación de este prefijo convertiría por ejemplo la información procedente de un dispositivo de tipo devT1 en el que nuestra organización entiende, como por ejemplo que la infromación viene del taller:

```
		"DevicePrefix": [
			{
				"qualifiedName": "devT1.12345",
				"orgName": "taller"
			}
		]
```

A partir de aquí cualquier señal que proviniese de este dispositivo se etiquetaría con un tag que comenzaría con la cadena "taller".

#### RenameSignal
El Device Prefix nos permite obtener el Nombre por el que la organización conoce la información del disopsitivo al que nos vamos a referir, y para ello se define una función que a partir del tipo de dispositivo y su HWID podemos obtener un identificador únic que podremos transformar en el nombre organizacional.
```
	"RenameSignal": [
		{
			"signalName": "batteryVoltage",
			"orgSignalName": "BAT"
		},
		{
			"signalName": "pressure",
			"orgSignalName": "PRES"
		}
		...
	]
```
