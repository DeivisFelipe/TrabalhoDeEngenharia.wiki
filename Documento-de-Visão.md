# Documento de Visão  

## 1. Objetivo  
_Desenvolver um software desktop e mobile que auxilie enfermeiras e tecnicos durante todas as etapas do Processo de Enfermagem para hipertensão arterial, i.e. entrevista pessoal, avaliação clínica, cálculo de risco cardiovascular e diagnóstico de enfermagem. O software automatizará o preenchimento de campos que podem ser deduzidos a partir de outros e apresentará guias em momentos-chave, com o objetivo de ajudar enfermeiras menos experientes. Além disso, a aplicação será responsável pelo registro, em um banco de dados relacional, das informações coletadas, para posterior análise de dados._

## 2. Descrição do Problema  
O Processo de Enfermagem para hipertensão arterial requer um sistema em que se possa registrar as informações coletadas, acessá-las a qualquer momento e gerar o diagnóstico do paciente. Além de auxiliar as pessoas que estão iniciando nessa área, mostrando os procedimentos para lidar com os pacientes. Assim, é necessário que um software capaz de automatizar esses processos seja desenvolvido.

Embora haja softwares similares para o levantamento de informações sobre pacientes em geral, esses não se adéquam bem ao Processo de Enfermagem específico para indivíduos com hipertensão arterial, de forma que muitos procedimentos que poderiam ser automatizados, como o cálculo de risco cardiovascular, não o são. Isso desvia a atenção do usuário, cujo foco principal deve ser a condução da entrevista e avaliações clínicas do paciente.

Além disso, muitos desses softwares foram desenvolvidos unicamente para desktops, o que não condiz com as necessidades do Processo de Enfermagem, visto que, durante a avaliação clínica do paciente, o usuário terá de se movimentar várias vezes a fim de registrar as informações coletadas, o que é bastante inconveniente, dada a quantidade de procedimentos clínicos.

Portanto, há dois grandes problemas com os softwares atualmente disponíveis: primeiro, esses softwares não foram desenvolvidos especificamente para o Processo de Enfermagem de hipertensão arterial; segundo, as plataformas para as quais eles foram exclusivamente desenvolvidos geram inconveniências durante a avaliação clínica.

## 3. Descrição dos Envolvidos e Usuários
Enfermeira e Técnico:

* Segue os passo a passo de perguntas e exames
* Informa os objetivos da entrevista ao paciente.
* Coleta informações pessoais do paciente.
* Coleta informações clínicas do paciente.
* Faz o diagnóstico do paciente.

Paciente:

* Tem seus dados coletados, armazenados e processados.

Super-usuário:
* Cadastra usuários do sistema.

## 4.  Ambiente do usuário

Haverá dois sistemas distintos: um para o gerenciamento de usuários, utilizado pelos super-usuários, e outro para a realização do Procedimento de Enfermagem, utilizado por enfermeiras e técnicos.

1. Tela de autenticação: Permite que enfermeiras, técnicos e super-usuários acessem o aplicativo.
2. Tela de gerência de usuários: Tela única do super-usuário. Permite que o super-usuário cadastre usuários.
3. Guia para a entrevista: Contém informações relacionadas ao processo de entrevista, com o intuito de informar a enfermeira sobre como dar seguimento à entrevista.
4. Questionamentos importantes.

## 5.  Visão Geral do Produto

O produto é um software desktop e mobile que auxiliará na condução do Processo de Enfermagem para hipertensão arterial. A aplicação consiste em uma sequência de telas com campos de texto para o preenchimento de informações pessoais e clínicas, bem como menus dropdown. Além disso, em momentos-chave da entrevista, haverá telas-guia, com informações sobre como a etapa seguinte deve ser conduzida.

Com o intuito de facilitar a condução da entrevista e diminuir a poluição visual, a tela conterá apenas as informações necessárias para a realização da etapa do Processo de Enfermagem que está sendo executada no momento. Caso o usuário queira visualizar informações já registradas ou editá-las, haverá um ícone no canto superior esquerdo que, quando ativo, mostrará todas as etapas. Para acessar uma delas, basta clicar em seu nome. Quando uma etapa é concluída, as informações registradas nela ficam protegidas, de forma que para editá-las é necessário clicar no botão “Editar” no canto superior direito.

## 6.  Interligação com Outros Sistemas

O software necessitará de um banco de dados relacional para o armazenamento e processamento das informações adquiridas durante as entrevistas. Além disso, será necessária uma forma de armazenar os dados quando não houver Internet disponível, no caso de um dispositivo móvel em visitas domiciliares. (Especificar de que forma faremos isso.)

Utilizaremos o Sistema Gerenciador de Banco de Dados PostgreSQL para o armazenamento de dados e a ferramenta pgAdmin etc.


## 7. Restrições  

**Funcionais/Negócio** - O sistema não deve permitir a visualização dos dados cadastrais do cliente, caso a declaração esteja cancelada, ou o usuário não pertença à unidade de arquivamento dos fornecedores.
 
**Tecnológicas** - O aplicativo poderá ser executado nos navegadores Internet Explorer versão 4.0, Mozilla Firefox, rodar em desktop e em dispositivos móveis;
 
