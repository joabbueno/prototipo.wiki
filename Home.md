Introdução
**O que?**
Projeto de aplicativo para dispositivos móveis que irá efetuar comunicação com os equipamentos através de comunicação Wifi representando o processo de tratamento de água industrial.
Para quem?/Para quê? 
Grupo de pessoas que buscam conhecimento sobre a funcionalidade de um setor de tratamento de água utilizando-se de equipamentos controlados por uma planta de automação;
Grupo de pessoas que buscam conhecimento visando a criação de projetos de automação para serem aplicados em um setor de tratamento de água industrial ou outros diversos setores.
Como? 
O sistema irá suportar dispositivos móveis que operem com Wifi e Android versão igual ou superior a 4.3;
Os equipamentos serão controlados via placa de programação ESP8266 modelo 12-3 NodeMcu;
O aplicativo irá controlar e supervisionar o protótipo de automação industrial quanto ao tratamento de águas, abrangendo todo a representação deste processo, desde simples comandos manuais (ou não) até consulta e recebimento de dados.







Documentação de Requisitos
Requisito 1: Visualização de nível de água do tanque de captação de água
O projeto deverá conter um tanque de água com 2 (dois) sensores de nível, onde 1 (um) irá representar 90% do nível do tanque e o outro 20%.
Requisito 2: Motor com controlador de velocidade
O projeto deverá conter um motor com controle de velocidade, o mesmo estará disposto no decantador do projeto, onde todas serão controladas automaticamente de acordo com o processo de decantação ou controladas manualmente.
Requisito 3: Motobomba de água
O projeto deverá conter uma motobomba para bombeamento de água do tanque 2 (tanque de captação de água) para o decantador, onde todas serão controladas automaticamente de acordo com o processo de decantação ou controladas manualmente.
Requisito 4: Válvulas solenoides
O projeto deverá conter 3 (três) válvulas solenóides, onde estarão dispostas sequencialmente na saída do primeiro tanque (tanque de água suja), na saída de descarte do decantador e saída do tanque 3 (tanque de água limpa), onde todas serão controladas automaticamente de acordo com o processo de decantação ou controladas manualmente.   
Requisito 5: Controles do projeto (sistema)
O projeto será controlado via microcontrolador (ESP8266 12E), onde o mesmo será controlado via internet utilizando-se de um aplicativo Android.



Documento de Funcionalidade
 
O sistema Android juntamente com o Arduino incluso busca realizar o controle dos componentes do sistema de decantação de água, onde o mesmo representa um setor industrial de tratamento de água que possui automação em seu sistema. Busca-se com esse protótipo demonstrar aos interessados pela área a funcionalidade do controle através de placas programáveis, como também servir como base de estudo para implantação futura nas instalações industriais supracitada.
 

Figura 1 - Projeto de automação
 
	A funcionalidade do projeto constitui da seguinte maneira: o protótipo apresenta diversos equipamentos eletrônicos (Figura 1) com possibilidade de controle, onde estará disposto para controle de uma placa programável (ESP8266 12-E), o controle dos equipamentos poderá ser realizado manualmente ou automaticamente com base em variáveis de processo de decantação, onde irá realizar a abertura de válvulas solenóides, ligação de motores elétricos com uma bomba de água, motor elétrico com controle de velocidade e coleta de dados de um sensor de nível de um tanque. Toda funcionalidade tende a realizar o controle de maneira que se eliminem desperdícios de água no processo e realizar com eficiência o processo de decantação.
	O controle aplicado além de evitar desperdícios de produtos químicos diminuindo o custo da realização do processo, aumenta também sua eficiência quanto a decantação da água, possibilitando uma qualidade melhor de água para os mais diversos processos industriais. O projeto tem como objetivo também ajudar no meio-ambiente, uma vez que não se devolve a água utilizada ao rio, utilizando-se da água em um circuito fechado, utilizando-se de uma menor quantidade de água.
 
Funcionalidade 1 - Requisito 1: Visualização de nível de água do tanque de captação de água
 
Sendo Um usuário logado no sistema
Posso visualizar o nível que o tanque está (20%-90%)
Para que possa realizar um controle automático ou manual com maior eficiência
 
Cenário 1 - Visualização do nível com sucesso
 
Dado que o sistema capta o sinal transmitido do sensor de nível
E o estado do equipamento consta entre os nível de 20% ou 90%
Quando meu processo estiver em operação
Então o sistema irá transmitir toda alteração referente ao nível do tanque
E seu usuário poderá decidir deixar o sistema em modo automático ou caso necessário uma intervenção passar para o modo manual
E assim controlar os demais equipamentos
Cenário 3 - Falha na comunicação com o sensor de nível
Dado que o equipamento está desconectado do sistema ou planta do projeto
Quando o sistema solicita qualquer forma de atuação do sensor de nível
Então o sistema transmite o comando para o equipamento
E mostra mensagem de time out porque o equipamento não respondeu
OU imediatamente mostra erro porque não encontrou o equipamento na rede.
 
Funcionalidade 1 - Requisito 2: Motor com controlador de velocidade
 
Sendo Um usuário logado no sistema
Posso ligar e desligar e controlar a velocidade de um motor 
Para atuar e consultar dados do motor

Cenário 1 - Atuação do motor com sucesso (ligar)
 
Dado que  o motor está desligado
E  apresenta estado desligado no sistema
Quando atuo ligando o motor
Então o sistema transmite o comando para o motor
E o motor liga ao receber o comando
E atualiza o estado do motor no painel de controle
Cenário 2 - Controle do motor com sucesso (controlar velocidade)
 
Dado que  o motor está liga
E  apresenta estado ligado no sistema
Quando atuo alocando uma velocidade desejada para rotação do motor
Então o sistema transmite o comando para o motor
E o motor roda o seu eixo na rotação alocada ao receber o comando
E atualiza o estado de rotação do motor no painel de controle
Cenário 3 - Falha na atuação do motor (troca de estado inválida)
 
Dado que o motor está ligado
E o estado do motor consta como desligado no sistema
Quando atuo ligando o motor
E o equipamento não muda de estado
E transmite um erro informando que não pode atuar pois o motor já está ligado
E o sistema atualiza o estado do equipamento.
Cenário 4 - Falha na comunicação
Dado que o motor está desconectado do sistema ou planta do projeto
Quando o sistema solicita qualquer forma de atuação do motor
Então o sistema transmite o comando para o motor
E mostra mensagem de time out porque o motor não respondeu ao comando
OU imediatamente mostra erro porque não encontrou o equipamento na rede.
Funcionalidade 1 - Requisito 3: Motobomba de água
 
Sendo Um usuário logado no sistema
Posso ligar e desligar e controlar a velocidade de uma motobomba
Para atuar e consultar dados da motobomba

Cenário 1 - Atuação do motor com sucesso (ligar)
 
Dado que  a motobomba está desligado
E  apresenta estado desligado no sistema
Quando atuo ligando a motobomba
Então o sistema transmite o comando para a motobomba
E o motor liga ao receber o comando
E atualiza o estado da motobomba no painel de controle
Cenário 2 - Falha na atuação da motobomba (troca de estado inválida)
 
Dado que a motobomba está ligado
E o estado da motobomba consta como desligado no sistema
Quando atuo ligando a motobomba
E a motobomba não muda de estado
E transmite um erro informando que não pode atuar pois a motobomba já está ligado
E o sistema atualiza o estado da motobomba.
Cenário 3 - Falha na comunicação
Dado que a motobomba está desconectado do sistema ou planta do projeto
Quando o sistema solicita qualquer forma de atuação da motobomba
Então o sistema transmite o comando para a motobomba
E mostra mensagem de time out porque a motobomba não respondeu ao comando
OU imediatamente mostra erro porque não encontrou o equipamento na rede.
Funcionalidade 1 - Requisito 4: Válvulas solenóides
 
Sendo Um usuário logado no sistema
Posso abrir e fechar uma válvula solenóide 
Para atuar no processo de decantação de água

Cenário 1 - Atuação de abertura da válvula com sucesso
 
Dado que  a válvula se encontra fechada 
E  apresenta estado de fechada no sistema
Quando atuo abrindo a válvula
Então o sistema transmite o comando para a válvula
E a válvula abre ao receber o comando
E atualiza o estado da válvula no painel de controle
Cenário 2 - Atuação de fechamento da válvula com sucesso
 
Dado que  a válvula se encontra aberta
E  apresenta estado de aberta no sistema
Quando atuo fechando a válvula
Então o sistema transmite o comando para a válvula
E a válvula fecha ao receber o comando
E atualiza o estado da válvula no painel de controle
Cenário 3 - Falha na atuação da válvula solenóide (troca de estado inválida)
 
Dado que a válvula se encontra aberta
E apresenta estado de fechada no sistema
Quando atuo abrindo a válvula
E a válvula não muda de estado
E transmite um erro informando que não pode atuar pois a válvula já está ligado
E o sistema atualiza o estado da válvula.
Cenário 4 - Falha na comunicação
Dado que a válvula está desconectado do sistema ou planta do projeto
Quando o sistema solicita qualquer forma de atuação da válvula
Então o sistema transmite o comando para a válvula
E mostra mensagem de time out porque a válvula não respondeu ao comando
OU imediatamente mostra erro porque não encontrou o equipamento na rede.
Funcionalidade 1 - Requisito 5: Controle do projeto (sistema)
 
Sendo Um usuário logado no sistema
Posso deixar o comando de todos equipamentos em manual ou automático
Para realizar controle do processo de decantação de água
 
Cenário 1- Falha na comunicação
Dado que o sistema não consegue atuar sobre os equipamentos, ou não está disponível
Quando o usuário solicitar quaisquer comandos dentro do mesmo
Então o sistema transmite o comando para os equipamentos
E mostra mensagem de erro porque não encontrou a rede de atuação
E solicita o reiniciamento do sistema.
 
Documento de Código
Um algoritmo, ou simplesmente programa, é uma forma de dizer para um computador o que ele deve fazer, de uma forma que nós humanos conseguimos entender facilmente. Os algoritmos normalmente são escritos em linguagens de programação de alto nível. Isso se aplica a praticamente qualquer computador, inclusive o Arduino, onde um algoritmo também é conhecido como sketch. Para simplificar, a partir de agora nós vamos nos referir aos algoritmos, programas ou sketches simplesmente como "programas".
 
Para documentação de código Android, será utilizado o Javadoc que já é integrado ao Android Studio.
O modelo de documentação seguirá as seguintes regras:
A Activity deverá conter um cabeçalho, com comentários javadoc (/** */), informando o/os autor/autores  e uma descrição da tela, os frameworks ou bibliotecas utilizadas e os links de modelos como mostramos no exemplo abaixo;
/**
* @author
* Esta activity exibe uma lista de dispositivos conectados
* utiliza ReciclerView e Cardview
* @see RecyclerView
* @link https://developer.android.com/guide/topics/ui/layout/recyclerview
*/
Os métodos utilizados deverão seguir comentários javadoc informando uma descrição, todos os parâmetros e retornos explicados.
Para documentação de código do Arduino, será utilizado da seguinte maneira:

No início da programação de cada comando, deverá contem um comentário com o autor, descrição do comando e links que utilizou (caso tenha). Exemplo:

//Author: Joab Bueno
///Comando que seta o IP no ESP
///Link: https://www.youtube.com/watch?v=t103WbEr2Kc
IPAddress ip(192, 168, 0, 100);
Documento de Hardware

Levantamento dos itens
Hardware: 
ESP8266 12E
Especificações:
ESP8266 ESP-12F (datasheet)
Wireless padrão 802.11 b/g/n
Antena embutida
Conector micro-usb
Modos de operação: STA/AP/STA+AP
Suporta 5 conexões TCP/IP
Portas GPIO: 11
GPIO com funções de PWM, I2C, SPI, etc
Tensão de operação: 4,5 ~ 9V
Taxa de transferência: 110-460800bps
Suporta Upgrade remoto de firmware
Conversor analógico digital (ADC)
Distância entre pinos: 2,54mm
Dimensões: 49 x 25,5 x 7 mm
Documentação:
https://www.kloppenborg.net/images/blog/esp8266/esp8266-esp12e-specs.pdf
Motivo de uso:
O ESP8266 12 E contém em sua estrutura tecnologia Wireless permitindo controlar os mais diversos equipamentos alocados a estrutura do projeto via internet, para o projeto será utilizado um sistema programa na linguagem Android, onde irá enviar os comandos via internet para o microcontrolador.
Módulo de relés de 4 canais
Especificações:
Modelo: SRD-05VDC-SL-C (Datasheet)
Tensão de operação: 5VDC
Permite controlar cargas de 220V AC
Corrente típica de operação: 15~20mA
LED indicador de status
Pinagem: Normal Aberto, Normal Fechado e Comum
Tensão de saída: (30 VDC a 10A) ou (250VAC a 10A)
Furos de 3mm para fixação nas extremidades da placa
Tempo de resposta: 5~10ms
Ativo baixo (Aciona com GND)
Dimensões: 8 x 6 x 2cm
Peso: 100g
Documentação:
http://datasheetcafe.databank.netdna-cdn.com/wp-content/uploads/2015/10/SRD-05VDC-SL-C-Datasheet.pdf
Motivo de uso:
Utilização do módulo com relé para que possa ser realizado os controles corretos e eficientes nos equipamentos da planta.
Módulo relé 1 canal
Especificações:
Tensão de operação: 5V DC (VCC e GND)
Tensão de sinal: TTL - 5V DC (IN)
Corrente típica de operação: 15~20mA
O relé possui contato NA e NF
Capacidade do relé: 30 V DC e 10A ou 250V AC e 10A
Tempo de resposta: 5~10ms
Indicador LED de funcionamento
Dimensões: 43mm (L) x 17mm (C) x 19mm (H)
Motivo de uso: 
Utilização do módulo com relé para que possa ser realizado os controles corretos e eficientes nos equipamentos da planta.
Válvulas Automáticas (3)
Especificações:
Tipo: NF (Normalmente Fechada)
Diâmetro de entrada e saída: 1/2"
Vida útil: 50.000 operações
Tipo de terminal de alimentação: Faston 6,3mm x 0,8mm
Tensão da bobina: 110VAC ou 220VAC (faça a opção na hora da compra)
Corrente: 74mA @ 110VAC / 42mA @ 220VAC
Volts: 110VAC
Materiais:
Corpo: termoplástico
Filtro: aço inox
Partes metálicas: aço zincado
Membrana: borracha (padrão)
Terminais: latão
Pressão de operação:
De 0,2 à 8 kgf/cm2, onde:
À 0,2kgf/cm2, vazão mínima= 7 l/min;
À 8 kgf/cm2; vazão máxima= 40 l/min;
Temperatura Máxima do Líquido: 60ºC
Rigidez dielétrica: 1.500Vca – 1 min
Saída de Água (conexão para mangueira): Disposição geométrica em relação à entrada: 180°
Número de entradas/saídas: 1 entrada / 1 saída
Operação direta
Tempo máximo de acionamento: 5 h
Motivo de uso: 
Capacidade de realizar o fechamento de uma linha de água e consequentemente sua aberta, sendo essencial para o projeto.
Sensores de nível (2)
Especificações:
Tensão de chaveamento (máx.): 100V DC; 
Corrente de chaveamento (máx.): 0,5A; 
Tensão do contato aberto (máx.) : 220V DC;
Resistência Contato (máx.): 100M Ohms; 
Temperatura de operação: -10 ~ +85°C;
Extensão do fio: 35cm;
Diâmetro: 17mm;
Diâmetro na rosca: 11,3mm;
Comprimento total: 82mm;
Peso com embalagem: 18g
Motivo de uso:
Capacidade de transmitir o nível em que se encontra o tanque de captação de água, para que possa assim alocar a quantidade de água para precisão de pressão de água na bomba e alocação de água nos tanques seguintes..
Motor de passo
Especificações:
Modelo: 28BYJ-48 
Driver: ULN2003 
Tensão: 5VDC
Número de fase: 4
Número de vias: 5
Caixa de Redução: 1/64
Diâmetro do eixo: 5mm
 ngulo do Passo: 5,625°/64 ~ 0,088°
Frequência: 100Hz
Resistência DC: 50O ± 7%(25¿)
Torque: 34,3 mN.m
Peso: 40g
Documentação: 
http://robocraft.ru/files/datasheet/28BYJ-48.pdf
Motivo de uso:
Precisão do controle de RPM do motor, sendo necessário dentro do decantador, onde não pode-se ter alta rotação devido as fuligens.
Motor 5v de impressora HP (2)
Especificações:
(sem especificações)
Motivo de uso:
Necessidade de alta rotação no tanque de água suja (tanque 01) para que possa realizar o agrupamento da fuligem com a água, ocorrendo assim a não decantação da água no primeiro tanque.
Motobomba
Especificações
(sem especificações)
Motivo de uso:
Necessidade de locomoção da água de um ponto baixo para um ponto alto, sem possibilidade da locomoção via gravidade.












Documento de Arquitetura
O projeto de automação aplicado, controla toda a estrutura do setor representado, onde se realiza o tratamento de água que apresenta fuligens, onde os mesmos tende ser eliminados para enviar água limpa para os processos industriais.
Figura 1 - Representação do setor de tratamento de água com seus equipamentos
O projeto inicia-se com a premissa do controle de nível do Tanque de Água de coleta (Tanque 02), onde há dois (2) controles de nível, onde um está alocado em 20% do nível do tanque e o outro em 90% do nível do tanque, quando o tanque estiver com o nível abaixo de 30% o sistema irá acionar a válvula de saída do tanque de água suja (Tanque 01), onde a ação de fechamento da válvula será acionado no momento que o tanque 02 apresenta 90% de nível de água.
Logo após a água captada será transferida para o decantador através de uma motobomba, onde dentro do decantador será realizado o processo químico de decantação da água. O Decantador apresenta em sua estrutura um motor que contém controle de velocidade, onde o mesmo tende por finalidade rodar um eixo com uma pá no final, onde a mesma tem a funcionalidade de não deixar que a sujeira acumule no fundo do tanque, pois é por lá que é realizado o descarte da fuligem presente na água, através de uma válvula solenóide que será acionada com um determinado tempo (tempo relacionado à decantação da fuligem da água).
Quando a água estiver limpa, a mesma tende a subir pelo decantador e cair em uma canaleta coletora, onde a mesma envia toda a água limpa para o Tanque 03 (tanque de água limpa). O Tanque 03 apresenta em seu fundo uma válvula solenóide que tem por funcionalidade descartar fuligens caso haja, onde a mesma será acionada de acordo com o tempo de decantação da fuligem no tanque. O tanque também apresenta uma canaleta coletora de água, onde mesma coleta a água limpa e retorna para o tanque 01, porém a finalidade dessa canaleta coletora é de enviar a água limpa para os mais diversos processos industriais, dentro de uma planta industrial real.
