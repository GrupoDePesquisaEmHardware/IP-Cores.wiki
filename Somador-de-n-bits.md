**Autor(es): Laíssa Maria Almeida Gabínio e Otávio Augusto Cunha Barbosa**

**Orientador(es): Samaherni Morais Dias**

# INTRODUÇÃO

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Os computadores representam os dados binários em padrões de potências de base 2, por exemplo os padrões de 4 bits e de 8 bits,  definidos pelas normas do padrão IEEE-754. A operação de soma realizada com dimensões maiores do que 1 bit é feita com um aglomerado de componentes Full Adder (somador completo), como o representado na figura 1. Além disso, para compor esse conjunto são utilizados registradores a fim de controlar e salvar o carregamento dos bits nas entradas do circuito.
</p>

<div>
  <p align="center"> <b>Figura 1</b> - Modelo de somador de n bits com registradores </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218846456-4950bdfc-2543-4703-aef1-9e7f04cdf5f4.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Os somadores apresentados neste projeto possuem uma dimensão 2<sup>n</sup>, sendo n o valor referente a ordem do somador. Essa dimensão regula a quantidade de somadores completos e registradores necessários para compor o circuito completo. Dessa forma, como representado na figura 1, as portas do circuito são as entradas A<sub>0</sub> até A<sub>n</sub>, B<sub>0</sub> até B<sub>n</sub>, clk (<i>clock</i>) e o C<sub>in</sub> (<i>carry-in</i>), e as saídas S<sub>0</sub> até S<sub>n</sub> e o C<sub>out</sub> (<i>carry-out</i>).
</p>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O presente projeto visa a construção de um padrão de desenvolvimento para somadores de 2n dimensões. Esse padrão é constituído pelo somador completo, responsável pela soma dos bits, e pelos registradores, capazes de manter o nível lógico das entradas (A e B) constantes até o próximo pulso de clock. Logo, torna-se possível controlar o processo da soma através dos pulsos fornecidos na entrada clk.
<p/>

# METODOLOGIA

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Os somadores de n <i>bits</i> foram desenvolvidos utilizando componentes em VHDL para os circuitos do somador completo e do <i>flip-flop</i> D. Os componentes utilizados, nos circuitos, foram desenvolvidos em outros projetos do grupo e estão sendo reutilizados para este trabalho. Sendo assim, o desenvolvimento dos somadores é baseado no padrão de ligação entre os componentes para que os dados sejam transmitidos corretamente.
</p>

<p align="justify"> 	
&nbsp;&nbsp;&nbsp;&nbsp; Os circuitos construídos foram para os somadores de 2, 4, 8, 16, 32 e 64 <i>bits</i>. Para construir cada tipo de somador, de maneira eficiente, foi desenvolvido um somador de menor ordem, o qual é utilizado para construir o de maior ordem. Sendo assim, por exemplo, para a construção do somador de 4 <i>bits</i>, foi construído o somador de 2 <i>bits</i> para ser utilizado como componente no de ordem 4.
</p>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Os testes dos circuitos foram feitos com o uso da ferramenta <i>Simulation Waveform Editor</i>, disponível dentro do <i>software</i> Quartus II na sua versão 13.0. Essa ferramenta foi escolhida para substituir o uso de uma FPGA (<i>Field-Programmable Gate Array</i>) devido ao árduo processo de ter de declarar para cada tipo de somador a quantidade necessária de entradas na placa. Dessa forma, com o simulador foi possível fornecer eventos que pretendem ser testados e obter a resposta em formas de ondas de sinais, como representado na figura 2.
</p>

<div>
  <p align="center"> <b>Figura 2</b> -  Janela da ferramenta <i>Simulation Waveform Editor
</i></p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218848794-af713a01-c44a-437b-9337-70cedb39f603.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

# DESENVOLVIMENTO

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; A construção dos somadores deve seguir a ordem que começa em 2 <i>bits</i> e, no presente projeto, termina em 64 <i>bits</i>. Esse padrão ocorre devido a necessidade de sempre construir o componente do somador anterior para facilitar a construção do próximo. Caso contrário a cada circuito seria necessário criar 2<sup>n</sup>x2 <i>flip-flops</i> e 2<sup>n</sup> somadores completos. Sendo assim, a dependência entre a ordem menor e a maior remove a necessidade de definir um mesmo componente repetidas vezes.
</p>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Nos casos a seguir, as entradas (A e B) e a saída (S) correspondentes aos <i>bits</i> dos números serão consideradas como um <i>array</i> de dimensão igual ao da ordem do somador (2<sup>n</sup>). Consequentemente, ao passo que a dimensão aumenta, o tamanho do <i>array</i> também aumenta. Logo, para simplificar a representação desses elementos foram utilizados as consoantes A, B e S.
</p>

## Somador de 2 bits

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O somador de 2 <i>bits</i> possui como entradas A, B, C<sub>IN</sub> e clk e as saídas S e C<sub>OUT</sub>. Para este caso, serão declarados 4 <i>flip-flops</i> e 2 somadores completos, que servem para controlar a entrada dos <i>bits</i> nas portas A e B e são responsáveis por realizar a soma do <i>Least Significant Bit</i> (LSB) até o <i>Most Significant Bit</i> (MSB), respectivamente. Dessa forma, o circuito a ser construído está representado na figura 3.

<div>
  <p align="center"> <b>Figura 3</b> - Circuito somador de 2 <i>bits</i>
 </p>
  <p align="center">
    <img width="500" height="400" src="https://user-images.githubusercontent.com/35488608/218850540-7b574ecd-57b6-43d5-913e-8b11199653ee.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>


<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Na figura 3, é possível analisar ainda alguns pontos característicos desse agrupamento de componentes. Os <i>flip-flops</i> possuem o mesmo sinal de <i>clock</i>, pois quando houver uma mudança de estado em clk todos os valores para a soma serão carregados ao mesmo tempo. Para que seja obtido o resultado correto da soma, é preciso passar o <i>carry</i> do primeiro somador para o segundo. Assim, cada elemento FA fornecerá um <i>bit</i> do resultado e o último deles emitirá o C<sub>OUT</sub> do circuito geral.
</p>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Na descrição em VHDL, é preciso construir os blocos de entidade, conhecido como <b><i>entity</i></b>, e arquitetura, conhecido como <b><i>architecture</i></b>, para representar o circuito. No bloco <i>entity</i>, incluímos a descrição do bloco do circuito (TOCCI <i>et al</i>., 2011), que conta com o detalhamento das entradas, saídas e seus respectivos tipos lógicos.
</p>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Neste projeto, a entidade foi nomeada de “somador_2_bits”, possuindo no seu interior as entradas (A_s2b, B_s2b, Cin_s2b e clk) e as saídas (S_s2b e Cout_s2b) do tipo <b>std_logic</b> e <b>std_logic_vector</b>. O std_logic é utilizado para receber binários, operações, variáveis, entre outros. O std_logic_vector possibilita o uso de um vetor com elementos do mesmo tipo do std_logic (TOCCI <i>et al</i>., 2011). Dessa forma, com a entidade definida, representada na figura 4, pode-se construir a arquitetura que engloba a lógica por trás do circuito.
</p>

<div>
  <p align="center"> <b>Figura 4</b> - Bloco <i>entity</i> do somador de 2 <i>bits</>
 </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218852685-24a96882-92b9-4e2a-a241-5abe9fd741cf.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; No bloco de arquitetura, são incluídas as operações de tudo que representa a lógica do circuito (TOCCI <i>et al</i>., 2011). Para o projeto, architecture foi nomeado de “soma” e contém as declarações de sinais e componentes (“flip_flop_D” e “somador_completo”). Dessa forma, serão declarados sinais, para armazenar as saídas dos registradores e o <i>carry</i> do somador, e as portas dos componentes utilizados, como mostrado na figura 5.
</p>

<div>
  <p align="center"> <b>Figura 5</b> - Primeira parte do bloco <i>architecture</i> do somador de 2 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218853623-799a2997-b6d3-471f-81a8-2d4be3fa7b22.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Após as configurações iniciais do bloco de arquitetura, serão feitos os <i><b>Port Maps</i></b> dos componentes. Esse passo consiste em relacionar as portas do circuito, que está sendo construído, com as portas dos componentes utilizados no seu desenvolvimento. Além disso, dentro desse procedimento é utilizado o comando  <b><i>OPEN</i></b>, para indicar que determinada porta não será utilizada, e os sinais, a fim de passar informações de um componente para o outro, de acordo com a figura 6.
</p>

<div>
  <p align="center"> <b>Figura 6</b> - Segunda parte do bloco <i>architecture</i> do somador de 2 <i>bits</i> </p>
  <p align="center">
    <img width="600" height="300" src="https://user-images.githubusercontent.com/35488608/218854009-89536219-57e3-4e4e-8aea-4ac77a4b4aa1.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

## Somador de 4 <i>bits</i>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O somador de 4 <i>bits</i> consiste em juntar 2 componentes do somador de 2 <i>bits</i>. Esse modelo possui as mesmas entradas, saídas e a lógica de funcionamento. A diferença aqui consiste nas dimensões das portas A, B e S. Assim, o circuito pode ser representado como na figura 7.
</p>

<div>
  <p align="center"> <b>Figura 7</b> - Circuito somador de 4 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218854823-7d187f98-6bd7-4d66-9d6c-48bb53a63b10.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Na descrição em VHDL, segue-se os mesmos passos do somador anterior. A entidade foi nomeada de “somador_4_bits”, possuindo no seu interior as entradas (A_s4b, B_s4b, Cin_s4b e clk) e as saídas (S_s4b e Cout_s4b) do tipo std_logic e std_logic_vector, como representado na figura 8.
</p>

<div>
  <p align="center"> <b>Figura 8</b> - Bloco <i>entity</i> do somador de 4 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218855140-2810ccec-94a9-47ca-b250-ba376301c8ab.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Na figura 9, pode-se perceber que o bloco de arquitetura do projeto foi nomeado de “soma” e contém as declarações do sinal Z e do componente “somador_2_bits”. 
</p>

<div>
  <p align="center"> <b>Figura 9</b> - Primeira parte do bloco <i>architecture</i> do somador de 4 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218855860-ce23e723-f8a7-4e3d-844d-11aa90682190.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Dentro da arquitetura, os componentes serão responsáveis pela soma de 2 em 2 <i>bits</i> e o sinal que vai passar o <i>carry</i> do primeiro para o segundo componente, como mostrado na figura 10.
</p>

<div>
  <p align="center"> <b>Figura 10</b> - Segunda parte do bloco <i>architecture</i> do somador de 4 <i>bits</i> </p>
  <p align="center">
    <img width="600" height="200" src="https://user-images.githubusercontent.com/35488608/218856606-b1846f43-67c1-4577-be22-bf3b1c953527.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

## Somador de 8 <i>bits</i>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; No somador de 8 <i>bits</i>, os passos anteriores continuam a ser refeitos neste circuito. A diferença se mantém na dimensão das portas nomeadas por A, B e S. Assim, o circuito para esse somador está presente na figura 11.
</p>

<div>
  <p align="center"> <b>Figura 11</b> - Circuito do somador de 8 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218857276-77c10207-1655-4529-917a-79ba80982ba2.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; No VHDL, a entidade foi nomeada de “somador_8_bits”. Ela contém as entradas (A_s8b, B_s8b, Cin_s8b e clk) e as saídas (S_s8b e Cout_s8b) do tipo std_logic e std_logic_vector, como representado na figura 12.
</p>

<div>
  <p align="center"> <b>Figura 12</b> - Bloco <i>entity</i> do somador de 8 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218857875-6237638d-ee7e-4f95-81a8-618de5332110.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O bloco de arquitetura foi nomeado de “soma” e nele foram declarados o componente “somador_4_bits” e o sinal Z, como mostrado na figura 13.
</p>

<div>
  <p align="center"> <b>Figura 13</b> - Primeira parte do bloco <i>architecture</i> do somador de 8 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218858590-65b465b6-03ff-442e-9d13-e271d1bb3a6d.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O circuito é composto por dois componentes que realizam a soma de 4 <i>bits</i> cada. Além disso, o sinal Z é responsável por passar o <i>carry</i> do primeiro para o segundo somador, como representado na figura 14.
</p>

<div>
  <p align="center"> <b>Figura 14</b> -  Segunda parte do bloco <i>architecture</i> do somador de 8 <i>bits</i> </p>
  <p align="center">
    <img width="600" height="200" src="https://user-images.githubusercontent.com/35488608/218858990-f5c271dc-d6f9-40a5-b298-86067e7bfa2b.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

## Somador de 16 <i>bits</i>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; No somador de 16 <i>bits</i>, tem-se as portas nomeadas com A, B e S de dimensões atualizadas para a ordem atual do circuito. Dessa forma, o circuito para esse somador está presente na figura 15.
</p>

<div>
  <p align="center"> <b>Figura 15</b> - Circuito do somador de 16 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218859363-0d38542e-db42-443b-99f8-a8db869972e7.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; No VHDL, a entidade foi nomeada de “somador_16_bits”. Ela contém as entradas (A_s16b, B_s16b, Cin_s16b e clk) e as saídas (S_s16b e Cout_s16b) do tipo std_logic e std_logic_vector, como representado na figura 16.
</p>

<div>
  <p align="center"> <b>Figura 16</b> - Bloco <i>entity</i> do somador de 16 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218859776-f74089bc-8214-432f-95d8-62bc38c075cf.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O bloco de arquitetura foi nomeado de “soma” e nele foram declarados o componente “somador_8_bits” e o sinal Z, como mostrado na figura 17.
</p>
 
<div>
  <p align="center"> <b>Figura 1</b> - Primeira parte do bloco <i>architecture</i> do somador de 16 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218860395-4eee7752-1f07-4a0a-aeb6-3cb88963989a.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O circuito é composto por dois componentes que realizam a soma de 8 <i>bits</i> cada. Além disso, o sinal Z é responsável por passar o <i>carry</i> do primeiro para o segundo somador, como representado na figura 18.
</p>

<div>
  <p align="center"> <b>Figura 18</b> - Segunda parte do bloco <i>architecture</i> do somador de 16 <i>bits</i> </p>
  <p align="center">
    <img width="600" height="200" src="https://user-images.githubusercontent.com/35488608/218860850-31be05cd-fb4b-49f6-86a4-31a4ad2aecb2.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

## Somador de 32 <i>bits</i>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O somador de 32 <i>bits</i> é composto por componentes que representam o circuito anterior e possui a quantidade de portas marcadas com A, B e S dimensionadas para a ordem do somador atual. Dessa forma, o circuito para esse somador está presente na figura 19.
</p>

<div>
  <p align="center"> <b>Figura 19</b> - Circuito do somador de 32 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218861458-12d6e8b6-662a-4330-bb71-a6cbcb158ac7.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; No VHDL, a entidade foi nomeada de “somador_32_bits”. Ela contém as entradas (A_s32b, B_s32b, Cin_s32b e clk) e as saídas (S_s32b e Cout_s32b) do tipo std_logic e std_logic_vector, como representado na figura 20.
</p>

<div>
  <p align="center"> <b>Figura 20</b> - Bloco <i>entity</i> do somador de 32 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218861770-9e5c5215-1aec-4a97-9147-e90427baba31.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O bloco de arquitetura foi nomeado de “soma” e nele foram declarados o componente “somador_32_bits” e o sinal Z, como mostrado na figura 21.
</p>

<div>
  <p align="center"> <b>Figura 21</b> - Primeira parte do bloco <i>architecture</i> do somador de 32 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218862114-51cb6f32-56ea-4c05-a6b9-e600200dc47c.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O circuito é composto por dois componentes que realizam a soma de 16 <i>bits</i> cada. Além disso, o sinal Z é responsável por passar o <i>carry</i> do primeiro para o segundo somador, como representado na figura 22.
</p>

<div>
  <p align="center"> <b>Figura 22</b> - Segunda parte do bloco <i>architecture</i> do somador de 32 <i>bits</i> </p>
  <p align="center">
    <img width="600" height="200" src="https://user-images.githubusercontent.com/35488608/218862715-25cb88bc-d2b3-4391-a1d0-4d6782bbeb02.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

## Somador de 64 <i>bits</i>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O somador de 64 <i>bits</i> segue o padrão de construção que está sendo utilizado. Isso requer atualizar a quantidade de portas nomeadas por A, B e S para a ordem do somador. Dessa forma, o circuito para esse somador está presente na figura 23.
</p>

<div>
  <p align="center"> <b>Figura 23</b> -  </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218863180-ff3b5513-8201-4793-ba22-7cc79963dea7.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; No VHDL, a entidade foi nomeada de "somador 64_bits". Ela contém as entradas (A_s64b, B_s64b, Cin_s64b e clk) e as saídas (S_s64b e Cout_s64b) do tipo std_logic e std_logic_vector, como representado na figura 24.
</p>

<div>
  <p align="center"> <b>Figura 24</b> - Bloco <i>entity</i> do somador de 64 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218863553-baf7309b-bbf1-4e0c-8eaf-8e525ac24afa.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O bloco de arquitetura foi nomeado de “soma” e nele foram declarados o componente “somador_32_bits” e o sinal Z, como mostrado na figura 25.
</p>

<div>
  <p align="center"> <b>Figura 25</b> -  </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218864504-f5906d53-116f-4923-a521-f8ec76fc0b9c.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O circuito é composto por dois componentes que realizam a soma de 32 <i>bits</i> cada. Além disso, o sinal Z é responsável por passar o <i>carry</i> do primeiro para o segundo somador, como representado na figura 26.
</p>

<div>
  <p align="center"> <b>Figura 26</b> - Segunda parte do bloco architecture do somador de 64 bits </p>
  <p align="center">
    <img width="600" height="200" src="https://user-images.githubusercontent.com/35488608/218864800-59eac360-0a04-4136-a884-1e43337fd121.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

# RESULTADOS

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; O desenvolvimento de um padrão de construção para somadores de 2<sup>n<sup> <i>bits</i> visa facilitar o processo de implementação da lógica combinacional por trás de cada somador. Esse padrão é construído com base nos componentes somador completo e <i>Flip-Flop</i> D como estruturas primárias. Além disso, nesse padrão, é preciso sempre construir os componentes dos somadores anteriores para desenvolver os próximos.
</p>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; A utilização desses somadores pode ser feita fornecendo valores lógicos às portas específicas de uma FPGA para receber o resultado em outro conjunto de portas. Porém, testar os circuitos desenvolvidos neste trabalho fornecendo valores lógicos a um conjunto de portas seria um trabalho árduo, pois é necessário testar todos os somadores ao invés de um só. Dessa forma, utilizaremos o <i> Simulation Waveform Editor</i> para fornecer valores em forma de sinais digitais e testar os circuitos de maneira mais prática. 
</p>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Os circuitos são compostos de dois somadores de ordem menor e possuem um <i>carry</i> sendo transferido do primeiro para o segundo. Caso esse <i>carry</i> não seja transportado corretamente os valores da metade do número estarão errados. Logo, o primeiro teste é fornecer, aos dois números envolvidos, o <i>bit</i> 1 na posição anterior a metade de cada número, como representado na figura 27 o exemplo do teste com 4 <i>bits</i>. 
</p>

<div>
  <p align="center"> <b>Figura 27</b> - Exemplo do teste de <i>carry</i> para somador de 4 <i>bits</i> </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218865586-829274c7-ae46-43b7-bfbe-b9c9f41aeeb7.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Na figura anterior, é possível notar que o <i>carry</i> é transportado corretamente e agora é preciso testar o processo de soma. Esse teste consiste em fornecer valores aleatórios para as entradas, a fim de realizar a soma em diversas posições dos números. Sendo assim, podemos ver que na aba esquerda os elementos dos <i>arrays</i> A e B são preenchidos com os números de teste e o <i>array</i> S com o resultado da soma, representado na figura 28.
</p>

<div>
  <p align="center"> <b>Figura 28</b> - Exemplo do teste da operação de soma para 4 bits </p>
  <p align="center">
    <img width="500" height="300" src="https://user-images.githubusercontent.com/35488608/218865929-4abb7c32-239e-4ac6-becc-c7e909fad74c.png">
  </p>
  <p align="center"> <b>Fonte:</b> De autoria própria. </p>
</div>

<p align="justify"> 
&nbsp;&nbsp;&nbsp;&nbsp; Vale ressaltar que as demais imagens, referentes aos testes do carry e aos testes da soma, envolvendo os outros somadores, estão disponíveis nas pastas em anexo. 
</p>