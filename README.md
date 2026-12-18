# bd-tratamento-continuo
# Sistema de Banco de Dados para Acompanhamento de Tratamentos Contínuos

Projeto desenvolvido para a disciplina de **Banco de Dados** da **Universidade Federal do Cariri (UFCA)** (Centro de Ciência e Tecnologia – Campus Juazeiro do Norte), ministrada pelo Prof. Dr. Rafael Will M. de Araujo.

## Integrantes
* Anelysa Almeida de Lima
* Eduardo Balbino de Araújo Ramos
* Emanuel Mendes de Sousa Silva
* José Daniel de Oliveira Patrício
* Ricardo César da Silva Araújo

----------

## Sobre o Projeto
Pacientes com condições crônicas (como hipertensão e diabetes) dependem de uma rotina constante de medicamentos, exames periódicos e consultas de retorno. Na prática, o esquecimento ou a falta de acompanhamento adequado acaba comprometendo o tratamento e gerando novos atendimentos evitáveis na rede pública.

A partir da questão de pesquisa *"Como um sistema poderia auxiliar pacientes e profissionais de saúde no acompanhamento de tratamentos contínuos?"*, modelamos um banco de dados relacional dividido em dois fluxos principais que se complementam:

* **Visão do Paciente e do Cuidador:** organizar o que precisa ser feito no dia a dia (horários de medicação, exames pendentes, consultas marcadas) e registrar o cumprimento de cada etapa.
* **Visão da Equipe de Saúde:** estruturar o plano terapêutico, acompanhar a adesão real do paciente ao longo do tempo, controlar a validade de receitas contínuas e sinalizar casos com risco de abandono.

---

## Estrutura da Modelagem
O projeto, atendendo às especificações dadas pelo professor da disciplina, cobre desde o levantamento de requisitos até o esquema lógico normalizado na **3ª Forma Normal (3FN)**, contemplando:
* Entidades principais do domínio clínico e administrativo (pacientes, cuidadores, profissionais, unidades de saúde, doenças, medicamentos e exames);
* Relacionamentos `N:M` (vínculo entre paciente e cuidador e a entidade associativa de diagnóstico);
* Entidade fraca para o histórico individual de doses (`registro_medicação`) e arco exclusivo (`{XOR}`) para o disparo de notificações;
* Justificativa formal de Dependências Funcionais (DFs) e passagem pelas formas normais (`1FN`, `2FN` e `3FN`).

---

## Documentação e Modelos Interativos
Os diagramas foram desenvolvidos na plataforma brModelo Web e podem ser visualizados acessando diretamente os links abaixo, juntamente com a documentação completa do projeto:

* [Modelo Conceitual — Diagrama Entidade-Relacionamento (brModelo Web)](https://app.brmodeloweb.com/publicview/6b1edf4d5c411294d3efdb9b)
* [Modelo Lógico — Esquema Relacional Normalizado (brModelo Web)](https://app.brmodeloweb.com/publicview/6b1f13c5e2f7deca32720b36)
* [Documentação completa da modelagem (Relatório do projeto)](https://www.overleaf.com/project/6ad249493d7610b1cdc2b81a/share#0e7f90ea8ce67b876ecb09a9dba120a31d7b5c136cf0bc9f)
