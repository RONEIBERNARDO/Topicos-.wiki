#  Introdução
##  O quê?
Visando uma maior confortidade para as pessoas que pretende controlar uma lampada sem sair do lugar, este projeto visa construir um aplicativo para que do seu dispositivo móvel liga ou desliga determinado aparelho, a lampada estará ligada a um relé e este por sua vez estará ligada a um esp8266, o esp8266 integrado na lampada ira receber e executar os comandos que vier da nuvem, do outro lado tem um smartphone que fara um publish ira envia comandos para a nuvem e com isto poderá comandar a lampada, e também vai fazer um subscribe para saber o status da lampada se ela esta acesa ou apagada no momento de enviar o comando 

### Para quem?/Para quê?
O projeto visa atender a todas as pessoas com acesso a um smartphone que procuram acender ou apagar uma lampada sem sair da sua cama 

###  Como?
Com o Android versão 4.4 e superiores. O envio dos arquivos para a nuvem será feita através de integração com um Broker MQTT. Para a comunicação com a lampada será utilizada a placa ESP2866-01, conectada diretamente à um réle e o rele a lampada.


## Links
* [Documento de requisito](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-requisito)
* [Documento de funcionalidades](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-funcionalidades)
* [Documento de Arquitetura](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documento-de-Arquitetura)
* [Documentação de hardware](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documenta%C3%A7%C3%A3o-de-hardware)
* [Documentação de Código](https://github.com/RONEIBERNARDO/Topicos-/wiki/Documenta%C3%A7%C3%A3o-de-C%C3%B3digo)

