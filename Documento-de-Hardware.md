[Home](https://github.com/joabbueno/prototipo/wiki)

**Documento de Hardware**

**Levantamento dos itens**

# **Hardwares:**<br></br>
## **ESP8266 12E**<br></br>
**Especificações:**<br></br>
ESP8266 ESP-12F (datasheet)<br></br>
Wireless padrão 802.11 b/g/n<br></br>
Antena embutida<br></br>
Conector micro-usb<br></br>
Modos de operação: STA/AP/STA+AP<br></br>
Suporta 5 conexões TCP/IP<br></br>
Portas GPIO: 11<br></br>
GPIO com funções de PWM, I2C, SPI, etc<br></br>
Tensão de operação: 4,5 ~ 9V<br></br>
Taxa de transferência: 110-460800bps<br></br>
Suporta Upgrade remoto de firmware<br></br>
Conversor analógico digital (ADC)<br></br>
Distância entre pinos: 2,54mm<br></br>
Dimensões: 49 x 25,5 x 7 mm<br></br>
**Documentação:**<br></br>
https://www.kloppenborg.net/images/blog/esp8266/esp8266-esp12e-specs.pdf<br></br>
**Motivo de uso:**<br></br>
O ESP8266 12 E contém em sua estrutura tecnologia Wireless permitindo controlar os mais diversos equipamentos alocados a estrutura do projeto via internet, para o projeto será utilizado um sistema programa na linguagem Android, onde irá enviar os comandos via internet para o microcontrolador.<br></br>

## **Módulo de relés de 4 canais**<br></br>
**Especificações:**<br></br>
Modelo: SRD-05VDC-SL-C (Datasheet)<br></br>
Tensão de operação: 5VDC<br></br>
Permite controlar cargas de 220V AC<br></br>
Corrente típica de operação: 15 até 20mA<br></br>
LED indicador de status<br></br>
Pinagem: Normal Aberto, Normal Fechado e Comum<br></br>
Tensão de saída: (30 VDC a 10A) ou (250VAC a 10A)<br></br>
Furos de 3mm para fixação nas extremidades da placa<br></br>
Tempo de resposta: 5 até 10ms<br></br>
Ativo baixo (Aciona com GND)<br></br>
Dimensões: 8 x 6 x 2cm<br></br>
Peso: 100g<br></br>
**Documentação:**<br></br>
http://datasheetcafe.databank.netdna-cdn.com/wp-content/uploads/2015/10/SRD-05VDC-SL-C-Datasheet.pdf<br></br>
**Motivo de uso:**<br></br>
Utilização do módulo com relé para que possa ser realizado os controles corretos e eficientes nos equipamentos da planta.<br></br>

## **Módulo relé 1 canal**<br></br> 
**Especificações:**<br></br>
Tensão de operação: 5V DC (VCC e GND)<br></br>
Tensão de sinal: TTL - 5V DC (IN)<br></br>
Corrente típica de operação: 15 até 20mA<br></br>
O relé possui contato NA e NF<br></br>
Capacidade do relé: 30 V DC e 10A ou 250V AC e 10A<br></br>
Tempo de resposta: 5 até 10ms<br></br>
Indicador LED de funcionamento<br></br>
Dimensões: 43mm (L) x 17mm (C) x 19mm (H)<br></br>
**Motivo de uso: **<br></br>
Utilização do módulo com relé para que possa ser realizado os controles corretos e eficientes nos equipamentos da planta.<br></br>

## **Válvulas Automáticas (3)**<br></br>
**Especificações:**<br></br>
Tipo: NF (Normalmente Fechada)<br></br>
Diâmetro de entrada e saída: 1/2"<br></br>
Vida útil: 50.000 operações<br></br>
Tipo de terminal de alimentação: Faston 6,3mm x 0,8mm<br></br>
Tensão da bobina: 110VAC ou 220VAC (faça a opção na hora da compra)<br></br>
Corrente: 74mA @ 110VAC / 42mA @ 220VAC<br></br>
Volts: 110VAC<br></br>
**Materiais:**<br></br>
Corpo: termoplástico<br></br>
Filtro: aço inox<br></br>
Partes metálicas: aço zincado<br></br>
Membrana: borracha (padrão)<br></br>
Terminais: latão<br></br>
**Pressão de operação:**<br></br>
De 0,2 à 8 kgf/cm2, onde:<br></br>
À 0,2kgf/cm2, vazão mínima= 7 l/min;<br></br>
À 8 kgf/cm2; vazão máxima= 40 l/min;<br></br>
Temperatura Máxima do Líquido: 60ºC<br></br>
Rigidez dielétrica: 1.500Vca – 1 min<br></br>
Saída de Água (conexão para mangueira): Disposição geométrica em relação à entrada: 180°<br></br>
Número de entradas/saídas: 1 entrada / 1 saída<br></br>
Operação direta<br></br>
Tempo máximo de acionamento: 5 h<br></br>
**Motivo de uso: **<br></br>
Capacidade de realizar o fechamento de uma linha de água e consequentemente sua aberta, sendo essencial para o projeto.<br></br>
## **Sensores de nível (2)**<br></br>
**Especificações:**<br></br>
Tensão de chaveamento (máx.): 100V DC; <br></br>
Corrente de chaveamento (máx.): 0,5A; <br></br>
Tensão do contato aberto (máx.) : 220V DC;<br></br>
Resistência Contato (máx.): 100M Ohms; <br></br>
Temperatura de operação: -10 ~ +85°C;<br></br>
Extensão do fio: 35cm;<br></br>
Diâmetro: 17mm;<br></br>
Diâmetro na rosca: 11,3mm;<br></br>
Comprimento total: 82mm;<br></br>
Peso com embalagem: 18g<br></br>
**Motivo de uso:**<br></br>
Capacidade de transmitir o nível em que se encontra o tanque de captação de água, para que possa assim alocar a quantidade de água para precisão de pressão de água na bomba e alocação de água nos tanques seguintes.<br></br>
## **Motor de passo**<br></br>
**Especificações:**<br></br>
Modelo: 28BYJ-48 <br></br>
Driver: ULN2003 <br></br>
Tensão: 5VDC<br></br>
Número de fase: 4<br></br>
Número de vias: 5<br></br>
Caixa de Redução: 1/64<br></br>
Diâmetro do eixo: 5mm<br></br>
Ângulo do Passo: 5,625°/64 ~ 0,088°<br></br>
Frequência: 100Hz<br></br>
Resistência DC: 50O ± 7%(25¿)<br></br>
Torque: 34,3 mN.m<br></br>
Peso: 40g<br></br>
**Documentação: **<br></br>
http://robocraft.ru/files/datasheet/28BYJ-48.pdf<br></br>
**Motivo de uso:**
Precisão do controle de RPM do motor, sendo necessário dentro do decantador, onde não pode-se ter alta rotação devido as fuligens.<br></br>
## **Motor 5v de impressora HP (2)**<br></br>
**Especificações:**<br></br>
(sem especificações)<br></br>
**Motivo de uso:**<br></br>
Necessidade de alta rotação no tanque de água suja (tanque 01) para que possa realizar o agrupamento da fuligem com a água, ocorrendo assim a não decantação da água no primeiro tanque.<br></br>
## **Motobomba** <br></br>
**Especificações**<br></br>
(sem especificações)<br></br>
**Motivo de uso:**<br></br>
Necessidade de locomoção da água de um ponto baixo para um ponto alto, sem possibilidade da locomoção via gravidade.<br></br>

