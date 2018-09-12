##  **Envio de arquivos para a nuvem**
* **SENDO** um usuário autenticado e com as permissões necessárias.
* **POSSO** enviar comandos para á nuvem.
* **PARA** Acender ou apagar uma lampada.

##  Cenário 1: atuar com sucesso (enviar)
* **DADO QUE** o smartphone está ligado
* **E** o usuário está na tela de visualização a uma imagem de uma lampada no app
* **E** seleciona a opção acender/apagar clicando na lampada na tela
* **ENTÃO** o aplicativo o encaminha para a nuvem os comando
## Cenário 1: atuar com sucesso (Acender)
* **DADO QUE** o smartphone está ligado
* **E** o usuário solicita o envio de um arquivo para a nuvem
* **E** ordena sua ligação
* **ENTÃO** A lampada e acesa
* **E** retorna uma mensagem de sucesso (acende uma lampada virtual no app)