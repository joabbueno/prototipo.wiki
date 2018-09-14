[Home](https://github.com/joabbueno/prototipo/wiki)

**Documento de Funcionalidade**
 
O sistema Android juntamente com o Arduino incluso busca realizar o controle dos componentes do sistema de decantação de água, onde o mesmo representa um setor industrial de tratamento de água que possui automação em seu sistema. Busca-se com esse protótipo demonstrar aos interessados pela área a funcionalidade do controle através de placas programáveis, como também servir como base de estudo para implantação futura nas instalações industriais supracitada.

![Figura 1 - Projeto](https://uploaddeimagens.com.br/images/001/613/651/full/o.png?1536965078)

A funcionalidade do projeto constitui da seguinte maneira: o protótipo apresenta diversos equipamentos eletrônicos (Figura 1) com possibilidade de controle, onde estará disposto para controle de uma placa programável (ESP8266 12-E), o controle dos equipamentos poderá ser realizado manualmente ou automaticamente com base em variáveis de processo de decantação, onde irá realizar a abertura de válvulas solenóides, ligação de motores elétricos com uma bomba de água, motor elétrico com controle de velocidade e coleta de dados de um sensor de nível de um tanque. Toda funcionalidade tende a realizar o controle de maneira que se eliminem desperdícios de água no processo e realizar com eficiência o processo de decantação.<br></br>
O controle aplicado além de evitar desperdícios de produtos químicos diminuindo o custo da realização do processo, aumenta também sua eficiência quanto a decantação da água, possibilitando uma qualidade melhor de água para os mais diversos processos industriais. O projeto tem como objetivo também ajudar no meio-ambiente, uma vez que não se devolve a água utilizada ao rio, utilizando-se da água em um circuito fechado, utilizando-se de uma menor quantidade de água.
 
**Funcionalidade 1 - Requisito 1: Visualização de nível de água do tanque de captação de água**
 
**Sendo** Um usuário logado no sistema<br></br>
**Posso** visualizar o nível que o tanque está (20%-90%)<br></br>
**Para** que possa realizar um controle automático ou manual com maior eficiência<br></br>
 
**Cenário 1 - Visualização do nível com sucesso**
 
**Dado que** o sistema capta o sinal transmitido do sensor de nível<br></br>
**E** o estado do equipamento consta entre os nível de 20% ou 90%<br></br>
**Quando** meu processo estiver em operação
**Então** o sistema irá transmitir toda alteração referente ao nível do tanque<br></br>
**E** seu usuário poderá decidir deixar o sistema em modo automático ou caso necessário uma intervenção passar para o modo manual<br></br>
**E** assim controlar os demais equipamentos<br></br>

**Cenário 3 - Falha na comunicação com o sensor de nível**

**Dado que** o equipamento está desconectado do sistema ou planta do projeto<br></br>
**Quando** o sistema solicita qualquer forma de atuação do sensor de nível<br></br>
**Então** o sistema transmite o comando para o equipamento<br></br>
**E** mostra mensagem de time out porque o equipamento não respondeu<br></br>
**OU** imediatamente mostra erro porque não encontrou o equipamento na rede.<br></br>
 
**Funcionalidade 1 - Requisito 2: Controle liga/desliga e RPM do motor de passo**
 
**Sendo** Um usuário logado no sistema<br></br>
**Posso** ligar e desligar e controlar a velocidade de um motor <br></br>
**Para** atuar e consultar dados do motor<br></br>

**Cenário 1 - Atuação do motor com sucesso (ligar)**
 
**Dado que** o motor está desligado<br></br>
**E**  apresenta estado desligado no sistema<br></br>
**Quando** atuo ligando o motor<br></br>
**Então** o sistema transmite o comando para o motor<br></br>
**E** o motor liga ao receber o comando<br></br>
**E** atualiza o estado do motor no painel de controle<br></br>

**Cenário 2 - Controle do motor com sucesso (controlar velocidade)**
 
**Dado que** o motor está ligado<br></br>
**E**  apresenta estado ligado no sistema<br></br>
**Quando** atuo alocando uma velocidade desejada para rotação do motor<br></br>
**Então** o sistema transmite o comando para o motor<br></br>
**E** o motor roda o seu eixo na rotação alocada ao receber o comando<br></br>
**E** atualiza o estado de rotação do motor no painel de controle<br></br>

**Cenário 3 - Falha na atuação do motor (troca de estado inválida)**
 
**Dado que** o motor está ligado<br></br>
**E** o estado do motor consta como desligado no sistema<br></br>
**Quando** atuo ligando o motor<br></br>
**E** o equipamento não muda de estado<br></br>
**E** transmite um erro informando que não pode atuar pois o motor já está ligado<br></br>
**E** o sistema atualiza o estado do equipamento.<br></br>

**Cenário 4 - Falha na comunicação**

**Dado que** o motor está desconectado do sistema ou planta do projeto<br></br>
**Quando** o sistema solicita qualquer forma de atuação do motor<br></br>
**Então** o sistema transmite o comando para o motor<br></br>
**E** mostra mensagem de time out porque o motor não respondeu ao comando
**OU** imediatamente mostra erro porque não encontrou o equipamento na rede.<br></br>

**Funcionalidade 1 - Requisito 3: Controle liga/desliga motobomba de água**
 
**Sendo** Um usuário logado no sistema<br></br>
**Posso** ligar e desligar e controlar a velocidade de uma motobomba<br></br>
**Para** atuar e consultar dados da motobomba<br></br>

**Cenário 1 - Atuação do motor com sucesso (ligar)**
 
**Dado que** a motobomba está desligado<br></br>
**E**  apresenta estado desligado no sistema<br></br>
**Quando** atuo ligando a motobomba<br></br>
**Então** o sistema transmite o comando para a motobomba<br></br>
**E** o motor liga ao receber o comando<br></br>
**E** atualiza o estado da motobomba no painel de controle<br></br>

**Cenário 2 - Falha na atuação da motobomba (troca de estado inválida)**
 
**Dado que** a motobomba está ligado<br></br>
**E** o estado da motobomba consta como desligado no sistema<br></br>
**Quando** atuo ligando a motobomba<br></br>
**E** a motobomba não muda de estado<br></br>
**E** transmite um erro informando que não pode atuar pois a motobomba já está ligado<br></br>
**E** o sistema atualiza o estado da motobomba.<br></br>

**Cenário 3 - Falha na comunicação**

**Dado que** a motobomba está desconectado do sistema ou planta do projeto<br></br>
**Quando** o sistema solicita qualquer forma de atuação da motobomba<br></br>
**Então** o sistema transmite o comando para a motobomba<br></br>
**E** mostra mensagem de time out porque a motobomba não respondeu ao comando<br></br>
**OU** imediatamente mostra erro porque não encontrou o equipamento na rede.<br></br>

**Funcionalidade 1 - Requisito 4: Controle abertura/fechamento de válvulas solenoides**
 
**Sendo** Um usuário logado no sistema<br></br>
**Posso** abrir e fechar uma válvula solenoide <br></br>
**Para** atuar no processo de decantação de água<br></br>

**Cenário 1 - Atuação de abertura da válvula com sucesso**
 
**Dado que**  a válvula se encontra fechada <br></br>
**E**  apresenta estado de fechada no sistema<br></br>
**Quando** atuo abrindo a válvula<br></br>
**Então** o sistema transmite o comando para a válvula<br></br>
**E** a válvula abre ao receber o comando<br></br>
**E** atualiza o estado da válvula no painel de controle<br></br>

**Cenário 2 - Atuação de fechamento da válvula com sucesso**
 
**Dado que** a válvula se encontra aberta<br></br>
**E**  apresenta estado de aberta no sistema<br></br>
**Quando** atuo fechando a válvula<br></br>
**Então** o sistema transmite o comando para a válvula<br></br>
**E** a válvula fecha ao receber o comando<br></br>
**E** atualiza o estado da válvula no painel de controle<br></br>

**Cenário 3 - Falha na atuação da válvula solenoide (troca de estado inválida)**
 
**Dado que** a válvula se encontra aberta<br></br>
**E** apresenta estado de fechada no sistema<br></br>
**Quando** atuo abrindo a válvula<br></br>
**E** a válvula não muda de estado<br></br>
**E** transmite um erro informando que não pode atuar pois a válvula já está ligado<br></br>
**E** o sistema atualiza o estado da válvula.<br></br>

**Cenário 4 - Falha na comunicação**

**Dado que** a válvula está desconectado do sistema ou planta do projeto<br></br>
**Quando** o sistema solicita qualquer forma de atuação da válvula<br></br>
**Então** o sistema transmite o comando para a válvula<br></br>
**E** mostra mensagem de time out porque a válvula não respondeu ao comando<br></br>
**OU** imediatamente mostra erro porque não encontrou o equipamento na rede.<br></br>

**Funcionalidade 1 - Requisito 5: Controle do projeto (sistema)**
 
**Sendo** Um usuário logado no sistema<br></br>
**Posso** deixar o comando de todos equipamentos em manual ou automático<br></br>
**Para** realizar controle do processo de decantação de água<br></br>
 
**Cenário 1- Falha na comunicação**

**Dado que** o sistema não consegue atuar sobre os equipamentos, ou não está disponível<br></br>
**Quando** o usuário solicitar quaisquer comandos dentro do mesmo<br></br>
**Então** o sistema transmite o comando para os equipamentos<br></br>
**E** mostra mensagem de erro porque não encontrou a rede de atuação<br></br>
**E** solicita o reiniciamento do sistema.<br></br>