# **FacDrive**
![Logo](https://github.com/GabrielOgliari/AbexII/assets/135643864/b66faa8b-edb7-416b-95b6-453cde357867)

#  Projeto realizado por:
Gabriel Ogliari Roncato,

Vitor Franz Dalberto, 

Rafael Kramer da Silva, 

Rafael Rodegheri Colaço, 

Alexandre Langa.

# Introdução
O deslocamento diário entre casa e universidade é um desafio enfrentado por muitos estudantes. Para simplificar e tornar essa jornada mais econômica, está em desenvolvimento o `FacDrive`. O objetivo deste projeto é conectar estudantes que possuem veículo com aqueles que não têm, facilitando o trajeto de ambos. A ideia central não é gerar lucro para os motoristas, mas permitir que compartilhem os custos operacionais do veículo, proporcionando, ao mesmo tempo, uma alternativa de transporte mais acessível para outros estudantes.

O `FacDrive` é uma iniciativa que visa tornar o transporte mais acessível e econômico para estudantes. A plataforma conecta motoristas e passageiros que compartilham o mesmo trajeto, permitindo que os custos operacionais do veículo sejam divididos entre eles. Dessa forma, os motoristas podem economizar dinheiro em combustível e manutenção do veículo, enquanto os passageiros podem economizar em transporte público ou táxi.

Embora a ideia de compartilhar caronas não seja nova, o `FacDrive` tem como objetivo tornar esse processo mais fácil e seguro para os estudantes. A plataforma permite que os usuários se conectem com outros estudantes da mesma universidade ou faculdade, garantindo que eles tenham algo em comum desde o início. Além disso, a plataforma oferece recursos de segurança, como verificação de credenciais dos motoristas e avaliações dos usuários.

O `FacDrive` é uma iniciativa promissora que pode ajudar a tornar o transporte mais acessível e econômico para estudantes. Se você é um estudante que enfrenta desafios diários de transporte, vale a pena conferir essa plataforma.

## Plataforma de desenvolvimento
O projeto FacDrive irá necessitar dos seguintes requisitos para seu ambiente de desenvolvimento.

**Hardware:** Computador equipado com um sistema operacional com interface gráfica(Windows, MacOS, Ubuntu) com 16 a 64 gigas de memória ram, um processador com GHz superior a 2.4GHz. 

**Typescript**
> IDE: Visual Studio Code. Frameworks: React Native,  ambos para desenvolvimento web. Gerenciador de pacotes: Yarn. Banco de Dados: Postgresql versão < 14.

**Node.JS**
> IDE: Visual Studio Code. Frameworks: Express.js. Gerenciador de pacotes: Yarn. Banco de dados: Postgresql versão < 14. 

## Plataforma de operação
A plataforma de operação é o ambiente no qual o sistema ou aplicativo será executado. O sistema de gerenciamento de sorteios se beneficiará das seguintes características:

> Hardware: Processador Snapdragon 439 ou superior, 2 GB de RAM ou superior. Sistema operacional: Android, IOS. Navegador Web: Google Chrome, Safari.

## Definições e siglas
**Estudante-Passageiro:** O Estudante-Passageiro é uma pessoa que irá ser o passageiro do Estudante-Motorista.

**Estudante-Motorista:** O Estudante-Motorista é a pessoa que oferecerá uma carona para o Estudante-Passageiro.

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



## Diagramas de casos de uso 

### **1. Oferecer carona (Para a Universidade)**

**Ator Principal:** Estudante-Motorista

**Pré-condições:** Estar cadastrado e logado no sistema.

_**Fluxo Principal:**_

* O Estudante-Motorista seleciona a opção para oferecer carona.
Ele insere as informações sobre sua rota, incluindo ponto de partida, destino (universidade) e horário de saída.
O sistema calcula e exibe a tarifa sugerida, baseada no custo do combustível e desgaste do veículo, assegurando uma divisão justa dos custos.
O Estudante-Motorista confirma os detalhes e disponibiliza a carona no sistema.
Pós-condições: A carona está disponível para ser reservada por Estudantes-Caronistas.

### **2. Buscar Carona:**

**Ator Principal:** Estudante-Caronista

**Pré-condições:** Estar cadastrado e logado no sistema.

_**Fluxo Principal:**_

* O Estudante-Caronista seleciona a opção para buscar carona.
Ele insere as informações sobre seu destino e horário preferido.
O sistema lista as caronas disponíveis que atendem às suas preferências.
O Estudante-Caronista escolhe uma carona e solicita a reserva.
O sistema notifica o Estudante-Motorista sobre a solicitação de reserva.
Pós-condições: O Estudante-Motorista é notificado e aguarda para responder à solicitação.


### **3. Aceitar/Recusar Solicitação de Carona:**

**Ator Principal:** Estudante-Motorista

**Pré-condições:** Ter recebido uma solicitação de carona.

_**Fluxo Principal:**_

* O Estudante-Motorista analisa a solicitação recebida.
Ele decide aceitar ou recusar a solicitação.
Se aceitar, a tarifa é processada, e os detalhes são confirmados para ambos os usuários.
O sistema notifica o Estudante-Caronista sobre a decisão.
Pós-condições: Se aceito, a carona é marcada. Se recusado, o Estudante-Caronista é notificado para que possa buscar outras opções.

### **Considerações Adicionais:**

**Motorista Principal e Motoristas de Reserva:**
*  O sistema permite a designação de um ou mais Estudantes-Motoristas como "Motoristas Principais", que são a primeira opção para caronas regulares e programadas.
Motoristas de reserva podem ser designados para casos de imprevistos ou indisponibilidade dos Motoristas Principais.

**Segurança durante a Carona:**
* Implementação de um botão de pânico no aplicativo que pode ser acionado em caso de emergência.
Sistema de verificação em duas etapas antes de iniciar a viagem, garantindo que o motorista e o passageiro confirmem um ao outro.
Opção de compartilhar a rota em tempo real com contatos de confiança.

**Processamento de Pagamentos:**
* A tarifa será automaticamente descontada do cartão de crédito associado à conta do Estudante-Caronista.
O sistema processará o pagamento e transferirá a parte devida ao Estudante-Motorista, garantindo transparência e segurança na transação.

**Integração com Mapas e Navegação:**
* Integração com serviços de mapas consolidados e confiáveis para fornecer instruções precisas e atualizações de tráfego em tempo real.
Opções de navegação otimizadas para a rota mais eficiente, levando em consideração as condições do tráfego.

**Avaliação e Feedback:**
* Sistema de avaliação mútua pós-viagem, onde tanto o Estudante-Motorista quanto o Estudante-Caronista podem avaliar um ao outro.
Feedbacks e avaliações são monitorados para assegurar um ambiente seguro e respeitoso.

## Fluxos dos casos de uso 

### Caso de Uso 1: Oferecer Carona (Para a Universidade)

Ator Principal: Estudante-Motorista

Fluxo de Eventos:

**Pré-condições**

* Estar cadastrado e logado no sistema

**Fluxo Principal:**

* Estudante-Motorista seleciona "Oferecer Carona".
* Insere informações da rota: ponto de partida, destino (universidade) e horário de saída.
* O sistema calcula e exibe a tarifa sugerida.
* Confirma os detalhes e disponibiliza a carona no sistema.

**Pós-condições:**

* Carona disponível para reserva por Estudantes-Caronistas.

### Caso de Uso 2: Buscar Carona

Ator Principal: Estudante-Caronista

Fluxo de Eventos:

**Pré-condições:**

* Estar cadastrado e logado no sistema.

**Fluxo Principal:**

* Estudante-Caronista seleciona "Buscar Carona".
* Insere informações do destino e horário preferido.
* Sistema lista caronas disponíveis.
* Escolhe uma carona e solicita a reserva.

**Pós-condições:**

* Estudante-Motorista é notificado sobre a solicitação.

### Caso de Uso 3: Aceitar/Recusar Solicitação de Carona

Ator Principal: Estudante-Motorista

Fluxo de Eventos:

**Pré-condições:**

* Ter recebido uma solicitação de carona.

**Fluxo Principal:**

* Estudante-Motorista analisa a solicitação.
* Decide aceitar ou recusar.
* Se aceitar, tarifa é processada e detalhes são confirmados para ambos os usuários.

**Pós-condições:**

* Se aceito, a carona é marcada. Se recusado, Estudante-Caronista é notificado.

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

Diagrama de caso de uso
![CASO DE USO APP (2)](https://github.com/GabrielOgliari/AbexII/assets/135766335/acdb7ba1-b770-4168-834b-784a4ca1aa45)

Modelo Conceitual
![WhatsApp Image 2023-11-23 at 19 11 12](https://github.com/GabrielOgliari/AbexII/assets/125907742/9b329d20-ddde-4c84-bc4d-f8b699528b68)

Mockups

https://www.figma.com/file/3SKgzht9TJzti9qCaqSyuy/Untitled?type=design&node-id=0-1&mode=design


# Referências 
IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications. 

IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes  — Requirements engineering. 

