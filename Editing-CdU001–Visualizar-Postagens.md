# CdU001 - Visualizar Postagens


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://image.ibb.co/cnHsEp/Captura03.png)<br>
**Nome**: Visualizar Postagens.<br>
**Resumo**: Esse caso de uso permite que o ator visualize e comente uma postagem, apos visualizar ou comentar uma notificação por e-mail sera mandado ao dono da postagem.  
**Tipo**: Concreto.  
**Atores**:  
 - *Primário*: Visitante.  
 - *Secundário*: Usuario,Administrador.

## Fluxo Principal de Eventos:
P1. O ator entra no site e pesquisa um conteúdo.<br> 
P2. O sistema verifica se a publicação é existente e mostra uma tela com a publicação e os comentários.(E1)<br>
P3. O ator pode fazer comentarios.(A1)(A2)(E2)<br>
P4. O caso de uso se encerra.<br>


## Fluxos Alternativos:  

A1. Comentar Postagem<br>
A1.1 O ator comenta a postagem.<br>
A1.2 O sistema verifica se o comentário é valido.[(RNG001)](./regras_mensagens)(E2)<br>
A1.3 O sistema retorna uma mensagem.[(MSG03)](./regras_mensagens)<br>
A1.4 O sistema envia um email para o dono da postagem.<br>
A1.5 O ator volta para P3.<br>

A2. Excluir Comentario<br>
A2.1 O ator exclui o comentário feito.<br>
A2.2 O sistema solicita confirmação da excluxão.<br>
A2.3 O ator confirma.<br>
A2.4 O sistema apaga o comentário e um mensagem é retornada.[(MSG04)](./regras_mensagens)<br>
A2.5 O ator volta para P3.<br>

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Conteúdo inexistente.   
E1.1. Caso o Conteúdo não exista.   
E1.2. O sistema o retorna uma mensagem.[(MSG07)](./regras_mensagens)<br>
E1.3. O sistema o retorna para P1.  

### E2. Comentário Inapropriado.   
E2.1. Caso o comentário seja inapropriado.   
E2.2. O sistema cancela o comentario.  
E2.3. O sistema o retorna uma mensagem.[(MSG08)](./regras_mensagens)<br>
E2.4. O ator volta para P3. 

