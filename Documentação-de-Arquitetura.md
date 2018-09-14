[Home](https://github.com/joabbueno/prototipo/wiki)

# **Documento de Arquitetura**


***
O projeto de automação aplicado controla toda a estrutura do setor representado, onde se realiza o tratamento de água que apresenta fuligens, onde os mesmos tende ser eliminados para enviar água limpa para os processos industriais.<br></br>

![](https://uploaddeimagens.com.br/images/001/613/651/full/o.png?1536965078)

O projeto inicia-se com a premissa do controle de nível do Tanque de Água de coleta (Tanque 02), onde há dois (2) controles de nível, onde um está alocado em 20% do nível do tanque e o outro em 90% do nível do tanque, quando o tanque estiver com o nível abaixo de 30% o sistema irá acionar a válvula de saída do tanque de água suja (Tanque 01), onde a ação de fechamento da válvula será acionada no momento que o tanque 02 apresenta 90% de nível de água.<br></br>
Logo após a água captada será transferida para o decantador através de uma motobomba, onde dentro do decantador será realizado o processo químico de decantação da água. O Decantador apresenta em sua estrutura um motor que contém controle de velocidade, onde o mesmo tende por finalidade rodar um eixo com uma pá no final, onde a mesma tem a funcionalidade de não deixar que a sujeira acumule no fundo do tanque, pois é por lá que é realizado o descarte da fuligem presente na água, através de uma válvula solenóide que será acionada com um determinado tempo (tempo relacionado à decantação da fuligem da água).<br></br>
Quando a água estiver limpa, a mesma tende a subir pelo decantador e cair em uma canaleta coletora, onde a mesma envia toda a água limpa para o Tanque 03 (tanque de água limpa). O Tanque 03 apresenta em seu fundo uma válvula solenóide que tem por funcionalidade descartar fuligens caso haja, onde a mesma será acionada de acordo com o tempo de decantação da fuligem no tanque. O tanque também apresenta uma canaleta coletora de água, onde mesma coleta a água limpa e retorna para o tanque 01, porém a finalidade dessa canaleta coletora é de enviar a água limpa para os mais diversos processos industriais, dentro de uma planta industrial real.<br></br>