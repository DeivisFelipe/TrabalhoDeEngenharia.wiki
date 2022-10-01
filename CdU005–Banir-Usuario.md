### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://image.ibb.co/bAwQjp/Captura04.png)<br>
**Nome**: Banir Usuario<br>
**Resumo**: Esse caso de uso bani um usuário caso o administrador veja algo improprio
**Tipo**: Concreto.  
**Atores**:  
 - *Primário*: Administrador 
 - *Secundário*: Não possui

## Fluxo Principal de Eventos:
P1. O administrador é notificado que há conteúdo improprio por um usuário[(RNG006)](./regras_mensagens)<br> 
P2. O administrador verifica o conteudo(A1)<br>
P3. O administrador bane o usuário <br> 
P4. O sistema apresenta um mensagem [(MSG05)](./regras_mensagens)<br>
P5. O sistema manda um email para o usuário banido<br>
P6. O caso de uso se encerra<br>


## Fluxos Alternativos:  
### A1. Administrador não bane o usuário
A1.1 Em P2 o administrador verifica que o conteúdo não é improprio .<br>
A1.2 O caso de uso encerra.<br> 


## Fluxos de Exceção:  

Não tem fluxo de exceção 