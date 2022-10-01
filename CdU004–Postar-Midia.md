### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://image.ibb.co/gocnfU/Captura02.png)<br>
**Nome**: Postar Midia<br>
**Resumo**: esse caso de uso permite que o usuário poste algum tipo de mídia, seja ela vídeo texto ou áudio <br>
**Tipo**: Abstrato.  
**Atores**:  
 - *Primário*: Usuário 
 - *Secundário*: Administrador 

## Fluxo Principal de Eventos:
P1. O ator entra no site e faz o login.<br> 
P2. O sistema verifica se o login é valido.(E1)[(RNG004)](./regras_mensagens)<br>
P3. O ator entra na aba postar midia<br> 
P4. O sistema apresenta a tela para postar midias<br>
P5. O ator escolhe a mídia desejada(A1)<br>
P6. O sistema pede para que o usuário coloque o conteudo<br>
P8. O ator insere um conteúdo(A2)<br>
P9. O sistema verifica se o conteúdo é valido.(E2)[(RNG005)](./regras_mensagens)<br>
P10. O sistema retorna uma mensagem[(MSG006)](./regras_mensagens)<br>
P11. O caso de uso se encerra.<br>

## Fluxos Alternativos:  
### A1. Cancelar Postagem
A1.1 A qualquer momento entre P5 e P8 o usuário pode cancelar a postagem de mídia.<br>
A1.2 O sistema solicita confirmação do cancelamento.[(MSG002)](./regras_mensagens)<br> 
A1.3 O usuário confirma.<br>
A1.4 O caso de uso encerra.<br>  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Usuário inexistente. <br>  
E1.1. Caso o login não exista em P2.<br>
E1.2. O sistema o retorna para a tela de login.<br> 

### E2. Publicação Impropria.<br>   
E2.1. Em P9 o sistema identifica que a mídia é impropria.  
E2.2. O sistema bani o usuário.[(MSG005)](./regras_mensagens)<br>
E2.3 O caso de uso se encerra. <br> 
