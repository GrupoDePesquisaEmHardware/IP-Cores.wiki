# Equipe
Autor(es): Laíssa Maria Almeida Gabínio e Otávio Augusto Cunha Barbosa

Orientadores(es): Samaherni Morais Dias 
# INTRODUÇÃO

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O display de 7 segmentos é constituído por 8 LEDs, dispostos como na figura 1, para representação de números e do ponto decimal, que podem ser controlados individualmente. Os segmentos que representam o corpo dos números são identificados pelas letras de a até g e o segmento referente ao ponto é identificado como dp. Além disso, a disposição e a identificação dos pinos são padronizadas viabilizando o uso de displays de fabricantes diferentes com a mesma lógica de controle (PUHLMANN <i>et al</i>., 2015). 
</p>

<div>
  <p align="center"> Figura 1 - Esquemático do display </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/194723738-ea3e8423-abbc-4fdb-bd5a-0a91c1e17fe7.png">
  </p>
  <p align="center"> <b>Fonte:</b> PUHLMANN (2015). </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O display é comumente utilizado para representar os números de 0 a 9 e as letras A, b, C, d, E, F, de acordo com a figura 2. Essa representação é feita por meio de um circuito digital, ou lógica de programação, que habilite e desabilite a passagem de corrente por cada LED específico. Por último, é importante ficar atento à corrente consumida no display com o uso adequado de uma fonte de alimentação e resistores para proteção de cada LED.
</p>

<div>
  <p align="center"> Figura 2 - Padrão de caracteres exibidos no display </p>
  <p align="center">
    <img width="600" height="300" src="https://user-images.githubusercontent.com/35488608/194723838-5ede2d08-5ce9-4ac6-87db-b2e1bb7f0cd4.jpg">
  </p>
  <p align="center"> <b>Fonte:</b> BABOS, Flávio. 6 Out. 2022. Disponível em: https://www.usinainfo.com.br/blog/display-7-segmentos-arduino-tutorial-para-projetos/ </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; No quesito de alimentação do display, existem dois padrões de conexão conhecidos como cátodo comum e ânodo comum (PUHLMANN <i>et al.</i>, 2015). Para o padrão cátodo comum, os polos negativos de todos os LEDs são conectados em conjunto e fechando o circuito de cada pino com o polo positivo. Enquanto que, no padrão ânodo comum, os polos positivos são ligados em conjunto e o circuito de cada pino é fechado com o polo negativo.
</p>

# METODOLOGIA

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O controle do display foi desenvolvido por meio de um circuito lógico com portas AND, OR e NOT. Esse circuito foi resultado de 3 etapas de estudos, que consistem na construção da tabela-verdade, simplificação pelo método do mapa de Karnaugh e teste do circuito final.	A implementação em hardware foi feita com o uso de uma placa de desenvolvimento Altera DE2, exemplificada na figura 3. 
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A placa é feita a partir de uma FPGA (Field-Programmable Gate Array) Cyclone II composta de vários periféricos, como o display de 7 segmentos,  e pode utilizar VHDL como linguagem de descrição de hardware. Assim, para implementação do circuito, foram utilizadas portas lógicas e componentes eletrônicos já disponíveis na placa de desenvolvimento.
</p>

<div>
  <p align="center"> Figura 3 - Kit de desenvolvimento DE2 </p>
  <p align="center">
    <img width="400" height="300" src="https://user-images.githubusercontent.com/35488608/194723912-7d3c344c-1eff-471a-b549-4c77d713b325.png">
  </p>
  <p align="center"> <b>Fonte:</b> Moore, Simon. 6 Out. 2022. Disponível em: https://www.cl.cam.ac.uk/teaching/0910/ECAD+Arch/DE2.html  </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; No projeto, foi utilizado um dos displays de 7 segmentos e 4 interruptores deslizantes, também chamados de <b><i>switch buttons</i></b>. Os interruptores foram configurados para, ao ajustados, exibirem no display os caracteres pré-definidos.
</p>

# DESENVOLVIMENTO

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A construção do projeto segue uma sequência de passos para o melhor desenvolvimento. O primeiro passo é nomear cada um dos segmentos, como representados na figura 4, para facilitar a construção da tabela-verdade, além de identificar quais LEDs estão ligados, ou desligados, para cada caractere a ser exibido.
</p>

<div>
  <p align="center"> Figura 4 - Nomeação das saídas para cada segmento </p>
  <p align="center">
    <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/194724003-f3d86e36-8c1e-4587-87a4-5a57e1f52989.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O segundo passo consiste em construir a tabela-verdade com os valores das entradas e saídas, de acordo com a tabela 1. As entradas serão A, B, C e D que corresponderão a uma contagem de 0 a 15 em binário, utilizando a ideia de um decodificador binário para decimal, onde cada valor da contagem será equivalente ao caractere exibido. As saídas serão L1, L2, L3, L4, L5, L6 e L7 que vão alternar entre 1 e 0, sendo 1 para ligar e 0 para desligar. 
</p>

<div>
  <p align="center"> Tabela 1 - Linha da tabela-verdade para o número 1 </p>
  <table align="center">
    <tr> 
      <th> A </th>
      <th> B </th>
      <th> C </th>
      <th> D </th>
      <th> L1 </th>
      <th> L2 </th>
      <th> L3 </th>
      <th> L4 </th>
      <th> L5 </th>
      <th> L6 </th>
      <th> L7 </th>
      <th> Caractere </th>
    </tr>
    <tr>
      <td> 0 </td>
      <td> 0 </td>
      <td> 0 </td>
      <td> 0 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 1 </td>
      <td> 0 </td>
    </tr>
  </table>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O terceiro passo consiste em realizar as simplificações dos circuitos lógicos pelo método do mapa de Karnaugh. Para cada saída foi feito um mapa com todos os valores contidos em cada uma delas. Já para a  construção do circuito do primeiro segmento (L1) foram utilizadas as colunas A, B, C, D e o L1. Dessa forma, no final, construiu-se o mapa e o circuito, presentes na figura 5, para cada segmento. 
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Nos circuitos, foram utilizadas a representação na modalidade de soma de produtos. Essa modalidade consiste em representar várias operações AND das entradas interligadas por uma operação OR ao final. 	
</p>

<div>
  <p align="center"> Figura 5 - Mapa de Karnaugh e circuito lógico de saída </p>
  <p align="center">
    <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/194724603-27fd50b4-6bd2-4284-a363-232ea406b5c0.jpg">
    <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/194724623-0fda2e4c-7625-4ba1-a8f1-3a2dc5181c26.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A simplificação, por meio do mapa de Karnaugh, pode resultar em um circuito com o menor número de portas possíveis. Essa simplificação foi realizada para cada uma das saídas, gerando 7 equações booleanas. Por fim, foram obtidas as seguintes equações:
</p>

1. L1 = BC'D + B'D' + A'C + AB' + AC' 
2. L2 = A'C'D' + A'CD + ACD' + A'B' + B'C' 
3. L3 =  ACD' + B'C' + A'D + A'B 
4. L4 = A'BC'D + A'B'D' + A'B'D' + A'CD' + AC'D' + ACD 
5. L5 = B'D' + CD' + AC + AB 
6. L6 = C'D' + BC' + BD' + A 
7. L7 = AC'+ A'B'C + CD' + BC' 

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O último passo consiste na descrição em VHDL, feita e testada para cada saída, para evitar possíveis erros. Além disso, a descrição desenvolvida utilizou um padrão de nomeação e organização de autoria do grupo.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Na descrição, é preciso construir os blocos de entidade, conhecido como <b><i>entity</i></b>, e arquitetura, conhecido como <b><i>architecture</i></b>, para representar o circuito. No bloco <b><i>entity</i></b>, incluímos a descrição do bloco do circuito (TOCCI <i>et al.</i>, 2011), que conta com o detalhamento das entradas, saídas e seus respectivos tipos lógicos.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; No projeto, a entidade foi nomeada de “display_7segmentos”, possuindo no seu interior as entradas (A_di7s, B_di7s, C_di7s e D_di7s) e saídas (L1, L2, L3, L4, L5, L6 e L7) do tipo <b><i>std_logic</i></b>. O <b><i>std_logic</i></b> é utilizado para receber binários, operações, variáveis, entre outros (TOCCI <i>et al</i>., 2011). Dessa forma, com a entidade definida, representada abaixo, pode-se construir a arquitetura que engloba a lógica por trás do circuito.
</p>

``` VHDL
ENTITY display_7segmentos IS
PORT( 
      A_di7s, B_di7s, C_di7s, D_di7s: IN std_logic;
      L1, L2, L3, L4, L5, L6, L7: OUT std_logic
    );
END display_7segmentos;
```

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; No bloco de arquitetura, são incluídas as operações de tudo que representa a lógica do circuito (TOCCI <i>et al</i>., 2011). Para o projeto, architecture foi nomeado de “logic” e contém as declarações de sinais que recebem os resultados das operações AND, OR e NOT. Dessa forma, cada sinal recebe o nome que começa com ‘P’, referente a porta, seguido de ‘_’ com o tipo da operação e uma numeração de posição baseada no circuito final, como mostrado a seguir.
</p>

``` VHDL
ARCHITECTURE logic OF display_7segmentos IS 
SIGNAL P_AND1, P_AND2, P_AND3, P_AND4, P_AND5, P_AND6, P_AND7, P_AND8,
       P_AND9, P_AND10, P_AND11, P_AND12, P_AND13, P_AND14, P_AND15, P_AND16,
       P_AND17, P_AND18, P_AND19, P_AND20, P_AND21, P_AND22, P_AND23, P_AND24,
       P_OR1, P_OR2, P_OR3, P_OR4, P_OR5, P_OR6, P_OR7: std_logic;
BEGIN
```
<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Ainda dentro do bloco de arquitetura, será relacionado cada sinal a sua respectiva operação com as portas de entradas e, em seguida, as saídas recebem o sinal que armazena a operação OR.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Porém, os displays da placa acendem no valor lógico 0 (ALTERA CORPORATION, 2006) e a tabela-verdade foi construída para identificar o estado ligado no valor 1. Para se adequar a especificação, cada saída recebe a negação do resultado dos sinais OR, mostrado na lógica combinacional descrita a seguir.
</p>

```VHDL
P_AND1 <= B_di7s and (not C_di7s) and D_di7s;
P_AND2 <= (not B_di7s) and (not D_di7s);
P_AND3 <= (not A_di7s) and C_di7s;
P_AND4 <= A_di7s and (not B_di7s);
P_AND5 <= A_di7s and (not C_di7s);
P_AND6 <= (not A_di7s) and (not C_di7s) and (D_di7s);
P_AND7 <= (not A_di7s) and C_di7s and D_di7s;
P_AND8 <= A_di7s and C_di7s and (not D_di7s);
P_AND9 <= (not A_di7s) and (not B_di7se);
P_AND10 <= (not B_di7s) and (not C_di7s);
P_AND11 <= (not A_di7s) and D_di7s;
P_AND12 <= (not A_di7s) and B_di7s;
P_AND13 <= (not A_di7s) and B_di7s and (not C_di7s) and D_di7s;
P_AND14 <= (not A_di7s) and (not B_di7s) and (not D_di7s);
P_AND15 <= (not A_di7s) and (not B_di7s) and C_di7s;
P_AND16 <= (not A_di7s) and C_di7s and (not D_di7s);
P_AND17 <= A_di7s and (not C_di7s) and (not D_di7s);
P_AND18 <= A_di7s and C_di7s and D_di7s;
P_AND19 <= C_di7s and (not D_di7s);
P_AND20 <= A_di7s and C_di7s;
P_AND21 <= A_di7s and B_di7s;
P_AND22 <= (not C_di7s) and (not D_di7s);
P_AND23 <= B_di7s and (not C_di7s);
P_AND24 <= B_di7s and (not D_di7s);

P_OR1 <= P_AND1 or P_AND2 or P_AND3 or P_AND4 or P_AND5;
P_OR2 <= P_AND6 or P_AND7 or P_AND8 or P_AND9 or P_AND10;
P_OR3 <= P_AND8 or P_AND10 or P_AND11 or P_AND12;
P_OR4 <= P_AND13 or P_AND14 or P_AND15 or P_AND16 or P_AND17 or P_AND18;
P_OR5 <= P_AND2 or P_AND19 OR P_AND20 or P_AND21;
P_OR6 <= P_AND22 or P_AND23 or P_AND24 or A_di7s;
P_OR7 <= P_AND5 or P_AND15 or P_AND19 or P_AND23;

L1 <= not P_OR1;
L2 <= not P_OR2;
L3 <= not P_OR3;
L4 <= not P_OR4;
L5 <= not P_OR5;
L6 <= not P_OR6;
L7 <= not P_OR7;
```

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; Por último, é preciso definir quais os pinos da FPGA correspondem às entradas e saídas nomeadas na descrição. Para as entradas foram escolhidos os primeiros quatro <b><i>switch buttons</i></b>, em ordem do menor para o maior bit significativo, enquanto as saídas foram escolhidas para serem os pinos dos segmentos do primeiro display disponível na placa, como destacados na figura 9. 
</p>

<div>
  <p align="center"> Figura 9 - Destaque dos componentes utilizados no kit </p>
  <p align="center">
    <img width="400" height="300" src="https://user-images.githubusercontent.com/35488608/194725526-99a24a12-d188-482e-8ee5-37f52b403ff2.png">
  </p>
  <p align="center"> <b>Fonte:</b> Adaptado de MOORE (2009) </p>
</div>

# RESULTADOS

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O presente projeto visa a construção de um circuito lógico para o controle de um display de 7 segmentos. Esse controle é feito por meio de 4 botões que representam bits de entradas para uma contagem em números binários equivalente aos número de 0 a 15 em decimal. Sendo aplicado o circuito resultante em uma kit de desenvolvimento DE2, baseada na FPGA Cyclone II, para implementação da solução.
</p>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; O resultado final dos procedimentos realizados anteriormente podem ser analisados na figura 10, correspondente ao circuito final. A utilização dessa lógica é feita alternando os estados lógicos de cada botão corresponde a um bit de entrada. Logo, para exibir o número 1 na tela do display é preciso posicionar os botões para ficarem equivalentes a 0001 e assim sucessivamente até o número 9, para em seguida representar as letras A, C, E, F, H, L nessa ordem.
</p>

<div>
  <p align="center"> Figura 10 - Circuito final </p>
  <p align="center">
    <img width="350" height="500" src="https://user-images.githubusercontent.com/35488608/194725571-1f2bb0af-f871-4104-a9eb-e9a9883e25f1.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

<p align="justify">
&nbsp;&nbsp;&nbsp;&nbsp; A FPGA utilizada possui todos os componentes necessários já disponibilizados na placa. Após fazer o <b><i>Pin Planner</i></b> e a descrição em VHDL, é preciso conectar a FPGA ao computador e realizar a compilação do arquivo por meio do software Quartus II, na sua versão 13.0. Sendo assim, a imagem a seguir é um exemplo de como ficou a interação do usuário com o resultado final do circuito desenvolvido.
</p>

<div>
  <p align="center"> Figura 11 - Registro do projeto em funcionamento </p>
  <p align="center">
    <img width="300" height="300" src="https://user-images.githubusercontent.com/35488608/194725648-dcdf5ee9-f677-427a-9e2a-a39a8f33dde3.jpg">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria do grupo. </p>
</div>

# REFERÊNCIAS

<p align="justify">
PUHLMANN, Henrique Frank W. <i>et al</i>. <b>Displays de LED de 7 segmentos</b>. 2015. Disponível em: https://www.researchgate.net/profile/Henrique-Puhlmann/publication/277954032_Displays_de_LED_de_7_segmentos/links/55770d7d08ae753637538a60/Displays-de-LED-de-7-segmentos.pdf. Acesso em: 23 set. 2022. 
</p>

<p align="justify">
TOCCI, Ronald J. <i>et al</i>. <b>Sistemas Digitais: princípios e aplicações</b>. 11. ed. [S.I]: Pearson Education do Brasil, 2011. 842 p. 
</p>

<p align="justify">
ALTERA CORPORATION (org.). <b>Development and Education Board: user manual</b>. [S.I]: Altera Corporation, 2006. 72 p.
</p>

<p align="justify">
PLUS OPTO (org.). <b>LED Display Numeric 7-segments</b>. [S.I]: Plus Opto, [20--]. 7 p. Disponível em: https://pdf1.alldatasheet.com/datasheet-pdf/view/115506/ETC1/LSD3211.html. Acesso em: 7 out. 2022.
</p>