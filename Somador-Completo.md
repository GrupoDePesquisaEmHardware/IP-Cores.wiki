**Autor(es): Laíssa Maria Almeida Gabínio e Otávio Augusto Cunha Barbosa**

**Orientador(es): Samaherni Morais Dias**

# INTRODUÇÃO

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; A maioria dos computadores e calculadoras realizam operações aritméticas com auxílio de portas lógicas e flip-flops, que quando combinadas realizam a soma, subtração, multiplicação e divisão de números binários (TOCCI <i>et al</i>., 2011). Este projeto visa a construção de um circuito que possa realizar o processo da soma de dois bits. Sendo assim, será desenvolvido um circuito lógico combinacional de um somador completo, como o representado na figura 1, também conhecido como Full Adder, que realiza a soma dos números binários por pares de bits em ordem do menos ao mais significativo. 
</p>

<div>
  <p align="center"> Figura 1 - Circuito do somador completo </p>
  <p align="center">
    <img width="300" height="350" src="https://user-images.githubusercontent.com/35488608/201718749-ced76bcb-3c46-4c43-a976-a17787cd5fd4.png">
  </p>
  <p align="center"> <b>Fonte:</b> TOCCI (2011, p. 271)
 </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O circuito somador possui como entradas A, B e C<sub>IN</sub> (<i>carry-in</i>) e saídas S e C<sub>OUT</sub> (<i>carry-out</in>). As entradas A e B correspondem ao bit de cada parcela envolvida na soma, obedecendo a ordem do bit <i>Least Significant Bit</i> (LSB) até o <i>Most Significant Bit</i> (MSB). O C<sub>IN</sub> é equivalente ao valor de transporte da soma anterior. Enquanto, que a saída S é o resultado da soma e o C<sub>OUT</sub> o transporte para a adição na próxima coluna, como exemplificado na figura 2.
</p>

<div>
  <p align="center"> Figura 2 - Circuito de aglomerados de FA’s </p>
  <p align="center">
    <img width="600" height="300" src="https://user-images.githubusercontent.com/35488608/201720115-bf9cf218-8c0e-4d3b-9290-559f90ec5978.png">
  </p>
  <p align="center"> <b>Fonte:</b> TOCCI (2011, p. 270) </p>
</div>

# METODOLOGIA

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O somador completo foi desenvolvido utilizando as portas XOR (<i>exclusive or</i>), AND e OR. Esse circuito é uma solução em hardware para representar a soma manual de números binários utilizando portas lógicas, tendo como vantagem o tempo de execução na ordem de nanossegundos. Dessa forma, a construção do circuito digital foi baseado no processo de adição como representado na figura 3. 
</p>

<div>
  <p align="center"> Figura 3 - Processo manual de adição de bits </p>
  <p align="center">
    <img width="500" height="250" src="https://user-images.githubusercontent.com/35488608/201721646-feb1ac61-c1b3-4430-bc7d-e4ba6c65dd82.png">
  </p>
  <p align="center"> <b>Fonte:</b> TOCCI (2011, p. 253)
) </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O circuito final seguiu uma análise dos valores para as entradas por meio da tabela-verdade. Essa visualização possibilita relacionar os conjuntos dos valores das entradas com os valores das saídas. Assim, o S e o C<sub>OUT</sub> são expressões booleanas extraídas da tabela-verdade, sendo possível simplificá-las pelo método do Mapa de Karnaugh e pela simplificação algébrica.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A implementação em hardware, com intuito de testagem, foi feita com o uso de uma placa de desenvolvimento Altera DE2, apresentada na figura 4.
</p>

<div>
  <p align="center"> Figura 4 - Kit de desenvolvimento DE2 </p>
  <p align="center">
    <img width="400" height="300" src="https://user-images.githubusercontent.com/35488608/194723912-7d3c344c-1eff-471a-b549-4c77d713b325.png">
  </p>
  <p align="center"> <b>Fonte:</b> Moore, Simon. 6 Out. 2022. Disponível em: https://www.cl.cam.ac.uk/teaching/0910/ECAD+Arch/DE2.html  </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A placa é feita a partir de uma FPGA (<i>Field-Programmable Gate Array</i>) Cyclone II, composta de vários periféricos, e possibilita o uso de VHDL como linguagem de descrição de hardware.</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Neste caso, foram utilizados 3 interruptores deslizantes, também chamados de <i>switch buttons</i>. Os interruptores foram configurados para, ao ajustados com os valores que desejamos (0 ou 1), informar as entradas para a soma entre os bits e, no display de 7 segmentos, mostrar o resultado da operação. De forma análoga foi configurado outro display para fornecer a informação do <i>carry</i> resultante.
</p>

# DESENVOLVIMENTO

## Tabela-verdade
<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O circuito somador completo começa pela construção da tabela-verdade com os casos da soma de binários representados na figura 3. Essa tabela possui 3 colunas para as entradas A, B e C<sub>IN</sub> e 2 colunas de saídas S e C<sub>OUT</sub>. Dessa forma, cada linha, como mostrada na tabela 1, representa uma possibilidade de bits para a soma, o resultado da operação e o valor a ser considerado na próxima operação.
</p>

<div>
  <p align="center"> Tabela 1 - Linha da tabela-verdade para o somador completo </p>
  <table align="center">
    <tr> 
      <th> A </th>
      <th> B </th>
      <th> C<sub>IN</sub> </th>
      <th> S </th>
      <th> C<sub>OUT</sub> </th>
    </tr>
    <tr>
      <td> 0 </td>
      <td> 0 </td>
      <td> 0 </td>
      <td> 0 </td>
      <td> 0 </td>
    </tr>
    <tr>
      <td> 0 </td>
      <td> 0 </td>
      <td> 1 </td>
      <td> 0 </td>
      <td> 1 </td>
    </tr>
    <tr>
      <td> 0 </td>
      <td> 1 </td>
      <td> 0 </td>
      <td> 0 </td>
      <td> 1 </td>
    </tr>
    <tr>
      <td> 0 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 0 </td>
    </tr>
    <tr>
      <td> 1 </td>
      <td> 0 </td>
      <td> 0 </td>
      <td> 0 </td>
      <td> 1 </td>
    </tr>
    <tr>
      <td> 1 </td>
      <td> 0 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 0 </td>
    </tr>
    <tr>
      <td> 1 </td>
      <td> 1 </td>
      <td> 0 </td>
      <td> 1 </td>
      <td> 0 </td>
    </tr>
    <tr>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
    </tr>
  </table>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

## Simplificação dos circuitos

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O passo seguinte consiste em simplificar os circuitos para as saídas S e C<sub>OUT</sub> extraídas da tabela-verdade. Esses circuitos serão representados na forma da soma de produtos. Sendo assim, podemos obter uma expressão não simplificada para cada saída, como representado na figura 5.
</p>

<div>
  <p align="center"> Figura 5 - Expressões algébricas para as saídas do circuito </p>
  <p align="center">
    <img width="500" height="50" src="https://user-images.githubusercontent.com/35488608/201724162-848898b4-caff-4d9c-b520-a71b1afbff59.gif">
  </p>
  <p align="center">
    <img width="500" height="50" src="https://user-images.githubusercontent.com/35488608/201724153-d8955bab-16bb-4602-93e2-2b1498e6fdfd.gif">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Primeiramente, analisando o mapa K da saída S, na figura 6, é notório que não existem números 1 adjacentes, impossibilitando o uso desse método. Essa situação inviabiliza o agrupamento de quadrados vizinhos com o valor 1, definido dentro do processo de simplificação pelo método do Mapa de Karnaugh. Entretanto, pode-se utilizar dos teoremas da álgebra booleana para reduzir o números de portas lógicas necessárias. 
</p>

<div>
  <p align="center"> Figura 6 - Mapa de Karnaugh das saídas S e C<sub>OUT</sub> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/201724719-de213ee1-3634-41ef-af82-a85c4ccdef6e.png">
  </p>
  <p align="center"> <b>Fonte:</b> TOCCI (2011, p. 273). </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Dessa forma, a simplificação seguirá os passos baseados nos teoremas da álgebra booleana e nos conceitos das portas XOR e XNOR.	
</p>

<div>
  <p align="center"> Figura 7 - Processo de simplificação do circuito da saída S </p>
  <p align="center">
    <img width="500" height="50" src="https://user-images.githubusercontent.com/35488608/201725068-93b0f8e2-ffc9-4403-99d7-ea84b3173f14.gif">
  </p>
  <p align="center">
    <img width="500" height="50" src="https://user-images.githubusercontent.com/35488608/201725206-dd8053e0-3de2-476f-bdeb-bfcca512b67a.gif">
  </p>
  <p align="center">
    <img width="500" height="50" src="https://user-images.githubusercontent.com/35488608/201725328-f9340586-0adf-4851-985d-01dc637051fb.gif">
  </p>
  <p align="center">
    <img width="500" height="50" src="https://user-images.githubusercontent.com/35488608/201725473-aff104a4-d324-47d1-bbc3-08f68011ecfd.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Em seguida, para a simplificação da expressão da saída C<sub>OUT</sub> é suficiente apenas a utilização do Mapa de Karnaugh, como mostra a figura 7. Isso é possível pois existe a possibilidade de agrupar quadrados vizinhos com o valor 1.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Possuindo as expressões simplificadas, torna-se possível obter a lógica do circuito digital de um somador completo. Sendo assim, ao representar as expressões a partir de portas lógicas obtém-se o circuito desejado em representação gráfica, como visto na figura 8.
</p>

<div>
  <p align="center"> Figura 8 - Circuito por portas lógicas </p>
  <p align="center">
    <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/201725849-bbaa9142-1298-41e9-83db-4cc6691297de.png">
  </p>
  <p align="center"> <b>Fonte:</b> TOCCI (2011, p. 272). </p>
</div>

## Descrição em VHDL

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O último passo consiste na descrição em VHDL, feita e testada para cada saída, para evitar possíveis erros. Além disso, a descrição desenvolvida utilizou um padrão de nomeação e organização de autoria do grupo.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Na descrição, é preciso construir os blocos de entidade, conhecido como entity, e arquitetura, conhecido como architecture, para representar o circuito. No bloco <b><i>entity</i></b>, incluímos a descrição do bloco do circuito (TOCCI <i>et al</i>., 2011), que conta com o detalhamento das entradas, saídas e seus respectivos tipos lógicos.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; No projeto, a entidade foi nomeada “somador_completo”, possuindo no seu interior as entradas (A_sc, B_sc e Cin_sc) e as saídas (S e Cout) do tipo <b><i>std_logic</b></i>. O <i>std_logic</i> é utilizado para receber binários, operações, variáveis, entre outros (TOCCI <i>et al</i>., 2011). Dessa forma, com a entidade definida, representada na descrição a seguir, pode-se construir a arquitetura que engloba a lógica por trás do circuito.
</p>

``` VHDL
ENTITY somador_completo IS
PORT( 
      A_sc, B_sc, Cin_sc: IN std_logic;
      S, Cout: OUT std_logic
    );
END somador_completo;
```

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; No bloco de arquitetura, são incluídas as operações de tudo que representa a lógica do circuito (TOCCI <i>et al</i>., 2011). Para o projeto, architecture foi nomeado de “soma” e contém as declarações de sinais que recebem os resultados das operações XOR, AND e OR. Dessa forma, cada sinal recebe o nome que começa com ‘P’, referente a porta, seguido de ‘_’ com o tipo da operação e uma numeração de posição baseada no circuito final, como mostrado a seguir.
</p>

``` VHDL
ARCHITECTURE soma OF somador_completo IS 
SIGNAL P_XOR1, P_XOR2,
       P_AND1, P_AND2, P_AND3,
       P_OR1,: std_logic;
BEGIN
```
<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Ainda dentro do bloco de arquitetura, será relacionado cada sinal a sua respectiva operação com as portas de entradas e, em seguida, as saídas receberam o sinal que armazena a sua operação equivalente.
</p>

```VHDL
BEGIN

P_XOR1 <= B_sc XOR Cin_sc;
P_XOR2 <= P_XOR1 XOR A_sc;

P_AND1 <= A_sc AND B_sc;
P_AND2 <= B_sc AND Cin_sc;
P_AND3 <= A_sc AND Cin_sc;

P_OR1 <= P_AND1 OR P_AND2 OR P_AND3;

S <= P_XOR2;
Cout <= O_OR1;

END soma;
```

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Por último, é preciso definir quais os pinos da FPGA correspondem às entradas e saídas nomeadas na descrição. Para as entradas foram escolhidos os primeiros três <i>switch buttons</i>, em ordem do menor para o maior bit significativo. Já, as saídas foram designadas para serem as entradas dos dois componentes que representam os displays de 7 segmentos utilizados para a representação dos valores, como representado na figura 9.
</p>

<div>
  <p align="center"> Figura 9 - Destaque dos componentes utilizados no kit </p>
  <p align="center">
    <img width="400" height="300" src="https://user-images.githubusercontent.com/35488608/201727950-729ffd80-899c-4735-8ecb-3e50dc7d816b.png">
  </p>
  <p align="center"> <b>Fonte:</b> Adaptado de MOORE (2009) </p>
</div>

# RESULTADOS

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A construção de um circuito somador completo possui como objetivo desenvolver a soma de números binários. Neste projeto, os elementos para soma são fornecidos por meio de <i>switch buttons</i> e tem seu resultado representado nos displays de 7 segmentos. Além disso, o circuito digital desenvolvido é aplicado em um kit de desenvolvimento DE2, com implementação em VHDL.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A utilização do circuito digital é feita alternando os estados lógicos de cada <i>switch button</i> correspondente a um bit de entrada. Em seguida, o circuito realiza a soma entre os bits fornecidos e retorna o resultado da soma em um dos displays de 7 segmentos, e o resultado do C<sub>OUT</sub>  no display ao lado do anterior. Sendo assim, são retornados os números 0 e 1.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A FPGA utilizada possui todos os componentes necessários já disponibilizados na placa. Após fazer o <b><i>Pin Planner</i></b> e a descrição em VHDL, é preciso conectar a FPGA ao computador e realizar a compilação do arquivo por meio do software Quartus II, na sua versão 13.0. Sendo assim, a imagem a seguir é um exemplo de como ficou a interação do usuário com o resultado final do circuito desenvolvido.
</p>

<div>
  <p align="center"> Figura 10 - Resultados mostrados nos displays </p>
  <div display=inline>
    <p align="center">
      <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/201728568-23434400-e6fb-4fd2-9359-840a1654fcdc.jpg">
      <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/201728623-e9821054-1c8c-4825-baf1-975748d83a11.jpg">
    </p>
  </div>
  <div>
    <p align="center">
      <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/201728694-b4f4d9eb-6978-498b-8a11-1c6fac502df6.jpg">
      <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/201728762-6f34ddbe-6f4f-4373-a481-b6e1b192fa2c.jpg">
    </p>
  </div>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

# REFERÊNCIAS

<p align="justify">
TOCCI, Ronald J. <i>et al</i>. <b>Sistemas Digitais: princípios e aplicações</b>. 11. ed. [S.I]: Pearson Education do Brasil, 2011. 842 p. 
</p>

<p align="justify">
ALTERA CORPORATION (org.). <b>Development and Education Board: user manual</b>. [S.I]: Altera Corporation, 2006. 72 p.
</p>

<p align="justify">
VAHID, Frank. <b>Sistemas Digitais<b>: projeto, otimização e hdls. Riverside: Bookman, 2008. 534 p. (VAHID, 2008)
</p>