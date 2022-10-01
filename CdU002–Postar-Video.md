### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://image.ibb.co/gocnfU/Captura02.png)<br>
**Nome**: Postar Video<br>
**Resumo**: Esse caso de uso permite que o usuário poste um vídeo 
**Tipo**: Concreto.  
**Atores**:  
 - *Primário*: Usuário 
 - *Secundário*: Administrador 

## Fluxo Principal de Eventos:
P1. O ator entra no site e faz o login.<br> 
P2. O sistema verifica se o login é valido.[(RNG002)](./regras_mensagens)(E1)<br>
P3. O ator entra na aba postar midia.<br> 
P4. O sistema apresenta a tela para postar midias.[(CdU004)](./CdU004–Postar-Midia)<br>
P5. O ator escolhe a opção postar vídeo.(A1)<br>
P6. O sistema pede para que o usuário coloque o arquivo de vídeo.<br>
P8. O ator insere um arquivo de vídeo.(A2)<br>
P9. O sistema verifica se o arquivo é valido.[(RNG003)](./regras_mensagens)(E2)<br>
P10. O sistema retorna uma mensagem.[(MSG01)](./regras_mensagens)<br>
P11. O caso de uso se encerra.<br>

## Fluxos Alternativos:  
### A1. Cancelar Postagem
A1.1 A qualquer momento entre P5 e P8 o usuário pode cancelar a postagem de vídeo.<br>
A1.2 O sistema solicita confirmação do cancelamento.[(MSG02)](./regras_mensagens)<br> 
A1.3 O usuário confirma.<br>
A1.4 O caso de uso encerra.<br>  

### A2. Dar Descrição Ao Video
A2.1 No P8 o usuário pode adicionar uma descrição ao video.<br>
A2.2 O sistema verifica se a descrição é valida.<br> 
A2.3 O sistema retorna o ator para P2.<br>


## Fluxos de Exceção:  

<a name="e1"/>

### E1. Usuário inexistente. <br>  
E1.1. Caso o login não exista em P2.<br>
E1.2. O sistema o retorna para a tela de login.<br> 

### E2. Publicação Impropria.<br>   
E2.1. Em P9 o sistema identifica que o aquivo é impropria.  
E2.2. O sistema bani o usuário.<br>
E2.3 O caso de uso se encerra. <br> 