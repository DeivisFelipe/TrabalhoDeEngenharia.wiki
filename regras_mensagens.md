# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

### RNG001  
Se o comentário for ofensivo, então o comentário deve ser apagado.  
### RNG002  
Se o usuário não possuir conta, então o usuário é levado para o E2.
### RNG003  
Se o arquivo não for valido ele executa o E2.
### RNG004 
Se o arquivo não for valido ele executa o E1.
### RNG005
Se o conteúdo não for ofensivo, então o sistema passa para a próxima etapa 
### RNG006
Qualquer tipo de conteúdo obsceno ou improprio devera banir o usuário
.

***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
"vídeo postado com sucesso" 
### MSG002:  
"voce realmente deseja cancelar postagem?"
### MSG003:  
"Comentário postado com sucesso"
### MSG004:  
"Comentário excluido com sucesso"
### MSG005:  
"Usuário Banido com sucesso"
### MSG006:  
"mídia postada com sucesso"
### MSG007:
"o conteúdo não existe"
### MSG008:
"o comentário inapropriado"
