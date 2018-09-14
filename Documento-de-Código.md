[Home](https://github.com/joabbueno/prototipo/wiki)

**Documento de Código**

Um algoritmo, ou simplesmente programa, é uma forma de dizer para um computador o que ele deve fazer, de uma forma que nós humanos conseguimos entender facilmente. Os algoritmos normalmente são escritos em linguagens de programação de alto nível. Isso se aplica a praticamente qualquer computador, inclusive o Arduino, onde um algoritmo também é conhecido como sketch. Para simplificar, a partir de agora nós vamos nos referir aos algoritmos, programas ou sketches simplesmente como "programas".<br></br>
Para documentação de código Android, será utilizado o Javadoc que já é integrado ao Android Studio.

O modelo de documentação seguirá as seguintes regras:<br></br>
* A Activity deverá conter um cabeçalho, com comentários javadoc (/** */), informando o/os autor/autores  e uma descrição da tela, os frameworks ou bibliotecas utilizadas e os links de modelos como mostramos no exemplo abaixo;

@author<br></br>
Esta activity exibe uma lista de dispositivos conectados<br></br>
utiliza ReciclerView e Cardview<br></br>
@see RecyclerView<br></br>
@link https://developer.android.com/guide/topics/ui/layout/recyclerview<br></br>

* Os métodos utilizados deverão seguir comentários javadoc informando uma descrição, todos os parâmetros e retornos explicados.

Para documentação de código do Arduino, será utilizado da seguinte maneira:

* No início da programação de cada comando, deverá contem um comentário com o autor, descrição do comando e links que utilizou (caso tenha). Exemplo:

//Author: Joab Bueno<br></br>
///Comando que seta o IP no ESP<br></br>
///Link: https://www.youtube.com/watch?v=t103WbEr2Kc<br></br>
IPAddress ip(192, 168, 0, 100);<br></br>




