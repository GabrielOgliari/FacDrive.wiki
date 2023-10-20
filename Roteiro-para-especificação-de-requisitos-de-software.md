# **FacDrive**
![_e6929ed7-bce0-4812-ad2b-243ccd14c28a (1)](https://github.com/GabrielOgliari/AbexII/assets/125907742/991b1d44-657c-43df-960a-8e7284435c2d)




#  Projeto realizado por:
Gabriel Ogliari Roncato,

Vitor Franz Dalberto, 

Rafael Kramer da Silva, 

Rafael Rodegheri Colaço, 

Alexandre Langa.

# Introdução
O desafio diário de deslocamento entre casa e universidade é uma realidade para muitos estudantes. Visando simplificar e tornar essa jornada mais econômica, está em desenvolvimento o FacDrive. Este projeto tem como propósito conectar estudantes que possuem veículo com aqueles que não têm, facilitando o trajeto de ambos. A ideia central não é gerar lucro para os motoristas, mas permitir que compartilhem os custos operacionais do veículo, proporcionando, ao mesmo tempo, uma alternativa de transporte mais acessível para outros estudantes.

## Plataforma de desenvolvimento
Será essencial alocar uma instância em uma plataforma de nuvem para atuar como servidor. Quanto ao aplicativo em si, ainda estamos avaliando qual linguagem e tecnologia seriam mais adequadas para o seu desenvolvimento.

## Plataforma de operação
O usuário precisará apenas de um smartphone com acesso à internet.

## Definições e siglas
Estudante-Caronista: Quem solicita a carona.
Estudante-Motorista: Quem oferece a carona.

## Perspectiva do produto 
O FacDrive é uma plataforma destinada à comunidade acadêmica, visando otimizar o deslocamento de estudantes e professores entre casa e universidade. Estudante-Motoristas oferecem caronas, enquanto Estudante-Caronistas as procuram. Com um foco na segurança e confiança, todos os usuários passam por uma verificação de afiliação com a instituição. Além de promover economia ao dividir custos, a plataforma incentiva uma mobilidade mais sustentável, reduzindo a quantidade de veículos em circulação. O objetivo é não apenas facilitar a locomoção, mas também estreitar relações dentro do ambiente acadêmico.

### Modos de operação
O FacDrive opera de forma intuitiva e simplificada. Na inicialização, o usuário escolhe seu perfil: Estudante-Motorista ou Estudante-Caronista. Estudante-Motoristas cadastram suas rotas habituais, enquanto Estudante-Caronistas inserem seus destinos típicos. Quando um Estudante-Caronista busca por uma carona, o sistema identifica e sugere os Estudante-Motoristas cujas rotas se alinham mais proximamente com o destino solicitado. Após a confirmação de ambas as partes, a carona é marcada, e o pagamento é processado digitalmente. Ao final de cada trajeto, há uma opção para avaliação mútua, fomentando um ambiente de confiabilidade e feedback contínuo na plataforma.


### Requisitos de adaptação ao ambiente 
**Interface do Usuário (UI)**
* A interface do usuário deve ser intuitiva e fácil de usar. Deve ser responsiva, o que significa que deve se adaptar automaticamente ao tamanho da tela do dispositivo do usuário, seja ele um desktop, tablet ou smartphone.

**Autenticação**
* O aplicativo deve ter um sistema de autenticação robusto. Os estudantes devem ser capazes de se registrar e fazer login usando suas credenciais universitárias.

**Pesquisa e Filtragem**
* Os estudantes devem ser capazes de pesquisar e filtrar caronas com base em vários critérios, como localização, horário, preferências de companhia de viagem, etc.

**Sistema de Avaliação**
* Um sistema de avaliação para motoristas e passageiros pode ajudar a construir uma comunidade segura e confiável.

**Notificações**
* Os usuários devem receber notificações em tempo real sobre atualizações de status da carona, como confirmações de reserva, chegada do motorista, etc.

**Suporte Multi-Idioma**
* Como as universidades costumam ter estudantes internacionais, o suporte para vários idiomas pode ser uma característica importante.

**Integração com Mapas**
* A integração com serviços de mapas pode ajudar os usuários a visualizar rotas, estimar tempos de viagem e acompanhar a localização em tempo real.

**Privacidade e Segurança**
* Os dados dos usuários devem ser protegidos com criptografia adequada. Além disso, os recursos de privacidade, como a capacidade de ocultar detalhes específicos do perfil, podem ser importantes para alguns usuários.


## Funções do produto 
**R.1 - Registro e Verificação**
* O indivíduo interessado procede ao download da aplicação e seleciona a categoria de registro desejada: seja como condutor ou passageiro. Este fornece informações pessoais, comprovação de vínculo com uma instituição de ensino superior e, no caso dos condutores, detalhes do veículo e habilitação para dirigir. Posteriormente, o sistema realiza a verificação dos documentos submetidos. Após a aprovação, o perfil do usuário é ativado.

**R.2 - Definição de Rota**
* Os indivíduos que oferecem carona estabelecem sua rota principal, que se estende desde a instituição de ensino até sua residência ou qualquer outro destino de frequência regular. Esta rota é inalterável e qualquer modificação na mesma só pode ser efetuada mediante aprovação prévia.

**R.3 - Busca e Matches**
* Os passageiros em potencial buscam por motoristas disponíveis. O algoritmo prioriza as combinações com base na proximidade da rota principal do motorista ao destino do passageiro. Uma lista de motoristas é apresentada ao passageiro, contendo detalhes como a tarifa, o tempo estimado de desvio e outras informações pertinentes. O passageiro tem a opção de enviar um pedido de carona a um motorista específico.

**R.4 - Confirmação e Pagamento**
* Os indivíduos que oferecem caronas, recebem solicitações de carona. Eles têm a prerrogativa de aceitar ou recusar essas solicitações. No caso de aceitação, um contrato digital é estabelecido, detalhando o destino acordado e a taxa correspondente.
O pagamento da taxa é realizado pelo indivíduo que recebe a carona, por meio do aplicativo. A taxa é então dividida, com uma porção destinada ao caronante e a outra à plataforma que facilita a transação.

**R.5 - Durante a Carona**
* Para fins de segurança, ambas as partes possuem a prerrogativa de acionar a funcionalidade de gravação de áudio. Ademais, um sistema de navegação sofisticado guia o motorista ao longo de sua rota, fornecendo indicações precisas para o desvio necessário ao destino do passageiro.

**R.6 - Conclusão da Carona e Feedback**
* Após o passageiro ser conduzido ao seu destino, é concedida a ambos os usuários a alternativa de avaliar reciprocamente. As avaliações e comentários contribuem para a construção de reputações dentro do aplicativo, orientando assim futuras correspondências.

**R.7 - Sistema de Recompensa**
* Os condutores acumulam pontos a cada viagem realizada. Estes pontos, posteriormente, podem ser trocados por uma variedade de benefícios, descontos ou até mesmo convertidos em dinheiro.

**R.8 - Suporte e Resolução de Conflitos**
* Um assistente virtual, fundamentado em Inteligência Artificial, encontra-se à disposição para responder a perguntas frequentes e fornecer suporte básico. Situações de maior complexidade são direcionadas para a assistência de um profissional humano.


## Características dos usuários 
Nosso objetivo é que qualquer pessoa possa usar o FacDrive sem nenhum problema. Uma função que estará presente no app, servirá como uma forma de unir as pessoas baseadas em gostos pessoais, preferências e estilos. O usuário irá adicionar suas características e gostos ao seu perfil, o app irá automaticamente fazer uma busca de outras pessoas que possuem preferências semelhantes, criando assim um ambiente mais amigável e unificado.


## Restrições 



## Hipóteses de trabalho 



# Requisitos específicos
## Interfaces externas 
### Visão geral 



### Diagramas de casos de uso 



### Fluxos dos casos de uso 



### Requisitos de desempenho 



### Requisitos de dados persistentes 



### Restrições ao desenho 


 
### Atributos de Qualidade 



## Objetos/Classes 


### Modelo Conceitual 


 
### DSS – Diagramas de Sequência do Sistema 



### Contratos (das Operações do DSS) 


### Classes de Implementação



# Análise de UCP 

### Anexos

![image](https://github.com/GabrielOgliari/AbexII/assets/135643864/3fd1d34b-2806-4334-b111-b545cdc363cc)

![image](https://github.com/GabrielOgliari/AbexII/assets/135643864/9ef61df4-c905-4de4-86fe-cf454fb6ffcf)

O documento anexado apresenta um diagrama BPMN. Apesar de não ser tradicionalmente parte da engenharia de requisitos, optamos por incluí-lo neste material devido ao seu desenvolvimento durante a aula de ABEX II desta disciplina.

![image](https://github.com/GabrielOgliari/AbexII/assets/135643864/64f761c7-2a51-48c8-9cbf-8debe9bf7886)

# Referências 
IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications. 

IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes  — Requirements engineering. 

