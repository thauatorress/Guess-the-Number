#### `UNIVERSIDADE FEDERAL DO CARIRI - UFCA` 
#### `CENTRO DE CIÊNCIAS E TECNOLOGIA`
#### `BACHARELADO EM CIÊNCIA DA COMPUTAÇÃO`

#### `DISCENTE: Thauã Torres Saraiva`

#### `GUESS THE NUMBER: Desenvolvimento de um jogo de adivinhação baseado em lógica digital e circuitos combinacionais na plataforma Logisim.`

#### `Trabalho apresentado à Universidade Federal do Cariri - UFCA, como requisito avaliativo para a formação da nota da disciplina de Circuitos Digitais.`
#### `Professor(a): Dr. Ramon Santos Nepomuceno.`

#### `JUAZEIRO DO NORTE - CE - 2026.`

##### 1.0 INTRODUÇÃO
  O projeto “Guess The Number” tem como objetivo o desenvolvimento de um jogo interativo que possibilita ao jogador desafiar suas habilidades de adivinhação por meio de um sistema de circuitos digitais capaz de receber, processar, comparar e retornar informações ao usuário. O projeto foi desenvolvido integralmente na plataforma Logisim, uma ferramenta educacional destinada à simulação e análise de circuitos digitais.
  
  A realização deste trabalho contribui para a compreensão dos conceitos fundamentais da lógica digital e do funcionamento dos circuitos digitais, tecnologias que constituem a base da  eletrônica moderna. Esses circuitos estão presentes em uma ampla variedade de dispositivos e aplicações tecnológicas, desempenhando papel essencial no desenvolvimento da computação, das telecomunicações, da automação e de diversas outras áreas. Dessa forma, o aprimoramento dos conhecimentos relacionados à lógica digital torna-se fundamental para a formação técnica e para o avanço tecnológico da sociedade.

##### 2.0 DESENVOLVIMENTO
  Para o pleno funcionamento do projeto, foram desenvolvidos circuitos responsáveis pelas diferentes etapas do sistema, abrangendo desde a entrada e o processamento de dados até a sua saída. Além disso, visando facilitar a interação do usuário, o sistema foi projetado para permitir sua utilização pelo público em geral, sem a necessidade de conhecimentos técnicos prévios. 

##### 2.1 ESPECIFICAÇÕES DO SISTEMA
  Para a entrada de dados, o jogo dispõe de quatro bits de entrada que permitem ao jogador informar seu palpite, podendo assumir valores de 0 a 15. Os dados inseridos pelo usuário na forma binária são decodificados pelo circuito denominado "Decoder", responsável por converter o valor binário para sua representação decimal, exibida por meio de dois displays de sete segmentos.
  
  Para a geração do número aleatório a ser descoberto pelo jogador, foi implementado um botão responsável por reiniciar o valor gerado a cada nova partida. Além disso, foi adicionada uma entrada de confirmação do palpite, que deve ser acionada pelo usuário após definir o valor de sua suposição.

  Com o objetivo de permitir ao usuário compreender a proximidade entre seu palpite e o número desconhecido, foi desenvolvido o circuito denominado "Cores", composto por dois LEDs RGB que variam entre tonalidades de azul e vermelho. A intensidade da cor azul indica a proximidade do palpite em relação ao número desconhecido, enquanto a intensidade da cor vermelha representa o grau de divergência. Ademais, foi instalado um LED verde responsável por sinalizar quando o palpite corresponde corretamente ao número gerado.

##### 2.2 CIRCUITOS

###### 2.2.1 Decodificador (Decoder)
  O “Decoder” é o circuito responsável por converter o número binário informado pelo usuário em sua representação gráfica decimal, por meio de portas lógicas que processam o sinal para exibição em dois displays de sete segmentos. Esse circuito possibilita a utilização do sistema pelo público em geral, eliminando a necessidade de conhecimentos prévios sobre numeração binária.
  
  Nesse contexto, o palpite é fornecido pelo usuário por meio de um "Slider", dispositivo de entrada que permite selecionar valores de zero a quinze conforme uma alavanca é deslocada da esquerda para a direita.

###### 2.2.2 Diferença
  O circuito “Diferença” possui duas entradas de quatro bits e é responsável por realizar a subtração entre os valores recebidos. Vale ressaltar que a operação é executada sem considerar o sinal do resultado, sendo levada em conta apenas a magnitude da diferença entre os valores. Para isso, são utilizados multiplexadores que identificam qual dos valores, o número gerado aleatoriamente ou o número informado pelo usuário, é o maior. Com base nessa comparação, os multiplexadores definem automaticamente qual valor será utilizado como minuendo e qual será utilizado como subtraendo na operação de subtração. 

###### 2.2.3 Comparador
  O circuito “Comparador” recebe dois valores de entrada, sendo um informado pelo usuário e outro gerado aleatoriamente. Por meio de portas lógicas, o circuito estabelece relações de igualdade e magnitude entre esses valores. O sinal resultante é responsável por acionar o LED verde quando os dois números são idênticos. Além disso, esse sinal também é utilizado pelos multiplexadores para determinar qual valor será empregado como minuendo e qual será empregado como subtraendo na operação de subtração. 

##### 3.0 CONCLUSÃO
  Como forma de registro e organização do projeto, todos os arquivos referentes aos estudos, análises e etapas de desenvolvimento foram devidamente armazenados e organizados em suas respectivas pastas, correspondentes a cada circuito implementado. Além disso, a realização deste trabalho contribuiu significativamente para o aprimoramento dos conhecimentos e das habilidades do discente relacionados ao desenvolvimento, à implementação e ao funcionamento de circuitos digitais, consolidando os conceitos estudados ao longo da disciplina e proporcionando experiência prática na aplicação da lógica digital.

##### 4.0 REFERÊNCIAS

1 SOUZA, Pedro. `[CIRCUITOS DIGITAIS] Aula 15 - Utilização do Logisim.` Youtube, 2020. Disponível em: https://www.youtube.com/watch?v=32ritDV6XxU&list=PLXyWBo_coJnMYO9Na3t-oYsc2X4kPJBWf&index=15. Acesso em: 30 maio 2026.

2 JUNIOR, Nivaldo. `Circuitos Somadores: Meio Somador e Somador Completo.` Youtube, 2017. Disponível em: https://www.youtube.com/watch?v=YYuTJexKqCw. Acesso em: 13 jun. 2026

3 JUNIOR, Nivaldo. `Circuitos Subtratores: Meio Subtrator e Subtrator Completo.` Youtube, 2017. Disponível em: https://www.youtube.com/watch?v=cG7wemiantQ. Acesso em: 15 jun. 2026.

4 SOUZA, Pedro. `[CIRCUITOS DIGITAIS] Aula 43 - Multiplexadores.` Youtube, 2020. Disponível em: https://www.youtube.com/watch?v=e70pe-Cdtfc&list=PLXyWBo_coJnMYO9Na3t-oYsc2X4kPJBWf&index=45. Acesso em: 15 jun. 2026.

5 SOUZA, Pedro. `[CIRCUITOS DIGITAIS] Aula 33 - Comparadores de Magnitude.` Youtbe, 2020. Disponível em: https://www.youtube.com/watch?v=tVgocuuisjA. Acesso em: 15 jun. 2026.

6 DOMINGOS, Adriano. `Como e porque estudar eletrônica?.` Embarcados, 2015. Disponível em: https://embarcados.com.br/como-e-por-que-estudar-eletronica/. Acesso em: 25 jun. 2026.
