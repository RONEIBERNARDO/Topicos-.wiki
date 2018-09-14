MQTT (Message Queuing Telemetry Transport) é um protocolo para Internet das Coisas / Machine to Machine para transporte de mensagens seguindo o modelo pub/sub. Foi desenvolvido para ser utilizado em situações onde a conexão com a internet não é perfeita e requer-se um baixo consumo de dados.

O protocolo se destaca pelo seu pequeno tamanho, baixo consumo de energia, pacotes de dados minimizados e distribuição de informação eficiente para um ou mais recipientes. Exemplos de uso incluem a transmissão de dados de sensores através de um link de satélite, conexões discadas e cenários de automação residencial.

No modelo pub/sub existe um centralizador de mensagens chamado broker, que é encarregado de enviar todas as mensagens aos destinatários interessados. Ao publicar uma mensagem os clientes definem o tópico, e o broker encaminha a mensagem a todos os clientes inscritos naquele tópico.

No projeto o MQTT será utilizado tanto no aplicativo Android quanto no ESP8266 para enviar e receber dados. 

## Links
* [Documento de requisito](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-requisito)
* [Documento de funcionalidades](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-funcionalidades)
* [Documento de Arquitetura](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-Arquitetura)
* [Documentação de hardware](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documenta%C3%A7%C3%A3o-de-hardware)
* [Documentação de Código](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documenta%C3%A7%C3%A3o-de-C%C3%B3digo)