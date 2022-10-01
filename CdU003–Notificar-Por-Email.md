# CdU001 - Visualizar Postagens


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://image.ibb.co/cnHsEp/Captura03.png)<br>
**Nome**: Notificar por email<br>
**Resumo**: 
**Tipo**: Abstrato.  
**Atores**:  
 - *Primário*:Sistema
 - *Secundário*: Não possui ator secundário.

## Fluxo Principal de Eventos:
P1. O sistema recebe uma notificação.<br> 
P2. O sistema verifica o usuário que deve notificar.(E1)<br>
P3. O sistema envia um email para o usuário. <br> 
P4. O caso de uso encerra.<br>

## Fluxos Alternativos:  

 Não possui fluxo alternativo.

## Fluxos de Exceção:  

### E1. Usuário inexistente.   
E1.1. Caso o usuário não exista.  
E1.2. O caso de uso encerra.<br> 

