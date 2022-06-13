
***
### Aylton Bernardino de Almeida Junior
abajunior@sga.pucminas.br

# Documento de Visão para o Sistema de Gerência de Entregas por Oferta
**13 de agosto de 2021**

_Proposta do aluno Aylton Bernardino de Almeida Junior ao curso de Engenharia de Software como projeto de Trabalho de Conclusão de Curso (TCC) sob orientação de conteúdo do professor José Laerte Pires Xavier Junior e orientação acadêmica do professor Lesandro Ponciano dos Santos._

### OBJETIVOS
O objetivo deste projeto é desenvolver uma aplicação que funcionará paralelamente aos demais sistemas da empresa Trela. Os principais objetivos para sua implementação são:
* Oferecer a Trela informações precisas sobre suas entregas, podendo saber o que foi entregue e em que momento exato isso ocorreu;
* Auxiliar os fornecedores a atribuir entregadores às entregas que devem ser realizadas;
* Encontrar e informar aos entregadores a melhor rota, otimizando assim seu tempo de trabalho;
* Por fim, garantir aos clientes uma entrega dentro de uma janela de tempo programada;

### ESCOPO
A Trela é uma plataforma de vendas coletivas, também chamadas de ofertas, em condomínios localizados na região de Belo Horizonte e São Paulo. A ideia da venda coletiva é que diversas pessoas fazem a compra de um conjunto pré-definido de produtos, sendo que devido à proximidade das entregas e da quantidade de produtos vendidos, é possível fazer a venda por um preço mais baixo. Tendo isto em vista, a empresa enfrenta um problema relacionado a entrega de diversos produtos dentro de uma janela de tempo especificada aos clientes. Essa janela de tempo é um período de algumas horas, informado ao cliente no ato da compra, em que o pedido poderá ser entregue, como por exemplo: Dia 11 de setembro das 10 às 12 horas.

Atualmente os fornecedores são responsáveis por fazer as entregas, o que pode causar alguns problemas como:
1. Falta de padronização para a entrega das vendas feitas pela aplicação;
2. Dificuldade de adequar as entregas dentro da janela de tempo prevista; 
 
Dessa forma, a Trela deseja desenvolver uma plataforma de gerência de entregas própria, que terá como principais usuários os fornecedores e entregadores, a fim de padronizar a maneira como as entregas são realizadas.  

Atualmente, o roteamento das entregas é feito manualmente pelo próprio entregador, sendo que ao finalizar a entrega, ele notifica a área de operações da empresa, que registra os pedidos como entregues no sistema para que o pagamento possa ser feito ao fornecedor posteriormente. Esse processo pode levar a diversos problemas, como atrasos, erros no registro de entregas, dados inconsistentes entre o que foi dito pelo fornecedor e o que está presente no sistema e dados pouco precisos relacionados às entregas feitas. Dessa forma, a Trela deseja padronizar a entrega de pedidos a fim de manter um padrão de funcionamento e de qualidade para elas. 

O sistema a ser desenvolvido terá como principal usuário o fornecedor de produtos, servindo de central de monitoramento das compras em grupo pelas quais ele está responsável. O sistema deverá dispor para o fornecedor quais pedidos devem ser entregues agrupados por suas respectivas ofertas. Também faz parte deste sistema permitir ao fornecedor alocar entregadores à cada oferta. Dessa forma, o entregador deverá ser capaz de visualizar rotas otimizadas para que as compras sejam entregues aos clientes no tempo previsto. O sistema também deverá permitir ao entregador assinalar pedidos como entregues, ou possíveis problemas que impediram dada entrega. Por fim, se faz necessário que um relatório seja enviado ao time de operações da Trela, a fim de mostrar o progresso das entregas no dia.

### FORA DO ESCOPO
Dentro do contexto deste projeto, espera-se que o sistema seja capaz de definir rotas dado um conjunto de pedidos em um mesmo condomínio, porém não fazem parte do escopo os seguintes tópicos:
* A gerência das rotas entre os diversos condomínios existentes;
* O planejamento de diversas entregas ao longo do dia;
* A visualização em tempo real das entregas sendo realizadas;
* A gerência* de fornecedores da plataforma;
* A gerência de entregadores da plataforma;
* A gerência de ofertas da plataforma;
* A gerência de produtos da plataforma;
* A gerência de compras na plataforma;
* A gerência de usuários na plataforma;

\* Por gerência entendem-se os processos básicos relacionados ao objeto tratado, como criação, edição, remoção e visualização. 

### GESTORES, USUÁRIOS E OUTROS INTERESSADOS
|  |  |
| ------------------- | ------------------- |
| **Nome** | Guilherme Alvarenga |
|  **Qualificação** |  CTO |
|  **Responsabilidade** |  Fornecerá requisitos necessários para o desenvolvimento do projeto da perspectiva técnica. |