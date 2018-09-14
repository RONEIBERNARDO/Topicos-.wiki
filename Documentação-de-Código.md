## Introdução

 O código será executado através do Arduino IDE e adicionado no ESP8266, no código estará descrito as informações do MQTT, URL do servidor MQTT, porta do servidor, usuario, senha,

## O código do projeto terá as principais Funções 
### Biblioteca
```c
#include <FS.h>
#include <ESP8266wifi.h>
#include <DNSServer.h>
#include <ESP8266webServer.h>
#include <wifiManager.h>
#include <ArduinoJson.h>
#include <PubsubClient.h>
#include <EEPROM.h>
```

### Valores padrao
```c
#define servidor_mqtt         " " //URL do servidor MQTT
#define servidor_mqtt_porta   " " //porta do servidor
#define servidor_mqtt_usuario " " //usuario
#define servidor_mqtt_senha   " " //senha
#define mqtt_topico_aub       " " // topico para subscrever o comando a ser dado no pino declarado  
```

## Links
* [Documento de requisito](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-requisito)
* [Documento de funcionalidades](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-funcionalidades)
* [Documento de Arquitetura](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-Arquitetura)
* [Documentação de hardware](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documenta%C3%A7%C3%A3o-de-hardware)
* [Documentação de Código](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documenta%C3%A7%C3%A3o-de-C%C3%B3digo)