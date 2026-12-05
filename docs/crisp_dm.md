# CRISP-DM — Radar Econômico Municipal

Versão final, consolidada ao término do Projeto de Bloco.

## Por que este documento existe

O repositório deste projeto está organizado pela estrutura do **TDSP**, que foi
o padrão pedido no enunciado: cada fase do trabalho tem a sua pasta
(`business_understanding`, `data_acquisition`, `modeling`, `deployment`) e cada
pasta tem o seu artefato.

O **CRISP-DM** não é uma estrutura de pastas, é um ciclo de trabalho com seis
fases. As seis foram cumpridas neste projeto, mas elas não aparecem com esse
nome em nenhum lugar, porque ficaram distribuídas entre o Project Charter, o
Data Summary Report e os dois documentos de modelagem.

Então este documento **não repete nada**. Ele é a leitura do projeto pelo
CRISP-DM: fase por fase, o que a fase pede, o que foi feito, e em qual arquivo e
em qual seção isso está escrito. Quem quiser conferir uma fase vai direto ao
ponto, sem precisar ler os cinco documentos inteiros.

## Mapa rápido

| Fase do CRISP-DM | Onde ela está no repositório |
|---|---|
| 1. Entendimento do negócio | `business_understanding/project_charter.md` e `business_understanding/planejamento_llm.md` |
| 2. Entendimento dos dados | `data_acquisition/data_summary_report.md`, seções 1, 2 e 5, e os scripts `espiar_*.py` e `testa_selenium.py` |
| 3. Preparação dos dados | `data_acquisition/data_summary_report.md`, seções 3 e 4, e os quatro scripts de coleta e cálculo |
| 4. Modelagem | `modeling/calcula_indicadores.py`, `deployment/agente.py`, `modeling/escolha_do_modelo.md` e `modeling/engenharia_de_prompt.md` |
| 5. Avaliação | `data_summary_report.md` seções 6 e 14, `engenharia_de_prompt.md` seções 4 e 5, e os três scripts de teste |
| 6. Implantação | a pasta `deployment` inteira, a seção "Como rodar" do `README.md` e as capturas em `docs/imagens` |

---

## Fase 1 — Entendimento do negócio

**O que a fase pede:** entender o problema antes de olhar para os dados. Quem
tem o problema, por que ele importa, o que conta como sucesso e o que está fora
do escopo.

**O que foi feito.** O problema é a concentração da economia brasileira em
poucos municípios, e a dificuldade de um gestor de cidade pequena enxergar a
posição da sua própria cidade nessa distribuição. O dado é público, mas fica
preso em tabelas técnicas do SIDRA, que não são feitas para consulta de quem não
é da área.

Os números que sustentam o problema: as 27 capitais responderam por 28,3% do PIB
nacional em 2023, contra 36,1% em 2002; e eram necessários 84 municípios, de
5.570, para somar metade do PIB do país em 2023.

O público-alvo, os stakeholders, as metas, as premissas, os riscos e o
enquadramento em ESG e nos ODS estão todos definidos. O Pilar é o Social, com
apoio de Governança, e os ODS atendidos são o 8 e o 10 como principais e o 11 e
o 16 como secundários.

**Onde está:** `business_understanding/project_charter.md`, seções 1 a 12 (do
TP1 ao TP3) e 13 a 21 (do TP4 ao TP5). O enquadramento ESG e ODS revisado está
na seção 17, que termina com uma parte chamada "O que o projeto **não** faz". O
planejamento específico do uso de IA generativa, com as quatro aplicações
previstas e o critério de escolha entre elas, está em
`business_understanding/planejamento_llm.md`.

**Vale registrar:** o entendimento do negócio foi revisto **duas vezes**, e isso
está documentado em vez de escondido. A seção 2 do Project Charter é a
reavaliação feita no TP3, e a seção 13 é a reavaliação feita no TP4 e no TP5,
quando a entrada da IA generativa mudou o que a aplicação entrega na ponta. A
seção 7 do `planejamento_llm.md` admite que a prioridade entre as aplicações
previstas foi invertida, e explica por quê.

---

## Fase 2 — Entendimento dos dados

**O que a fase pede:** olhar o que existe antes de tratar. Quais são as fontes,
em que formato elas vêm, o que falta, o que está estranho.

**O que foi feito.** Esta fase virou **código**, e não só texto. Antes de
escrever qualquer coleta, os scripts `data_acquisition/espiar_sidra.py`,
`espiar_populacao.py` e `espiar_populacao_2.py` consultaram os metadados das
tabelas do SIDRA para descobrir quais variáveis, períodos e níveis territoriais
cada tabela oferecia de verdade, e o `espiar_pagina.py` baixou a página do
produto no site do IBGE para ver se os endereços das notícias estavam de fato no
HTML, antes de tentar raspá-los.

O script `data_acquisition/testa_selenium.py` foi escrito para diagnosticar o
acesso aos sites do IBGE, e foi ele que mostrou que um pedido de script simples
recebe erro 403 e que parte do conteúdo é montada por JavaScript — por isso a
coleta das notícias precisou de Selenium, e não porque foi uma escolha de
ferramenta.

O que o entendimento dos dados revelou, e que mudou o projeto:

- a divulgação de 2022 e 2023 saiu **sem a abertura por setor**, então os
  indicadores de composição setorial só podem existir até 2021;
- as Estimativas de População têm 5.571 municípios por ano, um a mais que o PIB:
  é Boa Esperança do Norte (MT), código 5101837, que ainda não tem PIB publicado;
- há 15 valores de PIB vazios na base, e eles não são erro: são os 5 municípios
  criados em 2013, que não têm dado em 2010, 2011 e 2012;
- a busca da Agência de Notícias devolveu 29 itens, dos quais 14 eram foto, áudio
  ou documento, e só 15 eram matéria de texto.

**Onde está:** `data_acquisition/data_summary_report.md`, seção 1 (visão geral),
seção 2 (as quatro fontes, uma a uma, incluindo a subseção "Por que foi preciso
usar Selenium") e seção 5 (qualidade dos dados, com a contagem dos vazios e a
explicação de cada um).

---

## Fase 3 — Preparação dos dados

**O que a fase pede:** transformar o que veio da fonte em uma base que possa ser
usada, e deixar registrado tudo que foi mexido.

**O que foi feito.** Quatro scripts, nesta ordem:
`data_acquisition/coleta_sidra.py`, `coleta_populacao.py`,
`coleta_noticias_selenium.py` e `modeling/calcula_indicadores.py`.

Os tratamentos aplicados, resumidos: a primeira linha do retorno da API é
cabeçalho e é descartada; os valores chegam como texto e são convertidos para
número; os ausentes, que vêm como `...` ou `-`, viram vazio; o PIB é passado do
formato longo para o largo; a sigla do estado é removida do nome do município,
que chega em dois formatos diferentes; a UF e a região **não** são tiradas do
nome, e sim do código IBGE, porque o código é confiável e o nome não; e o PIB,
que a API entrega em milhares de reais, é multiplicado por mil no cálculo do per
capita.

No texto das notícias, foram descartados os parágrafos com menos de 60
caracteres, o aviso de instabilidade do site e a linha de autoria — todos
apareceriam em todas as matérias e distorceriam a nuvem de palavras.

A saída são dois arquivos em `data_acquisition/cleaned_data`:
`indicadores_municipios.csv`, com 77.980 linhas (uma por município e ano, de 2010
a 2023), e `resumo_brasil.csv`, com uma linha por ano. **Esses dois arquivos são
a única fonte lida pelo painel e pela API.** Nenhuma das duas saídas consulta a
internet em tempo de uso.

**Onde está:** `data_acquisition/data_summary_report.md`, seção 3 (a base tratada,
coluna por coluna) e seção 4 (os tratamentos aplicados).

---

## Fase 4 — Modelagem

**O que a fase pede:** escolher e construir o que vai gerar o resultado, e
justificar a escolha.

Aqui há uma particularidade deste projeto que vale dizer antes: **existem duas
modelagens**, e elas não se misturam.

### 4.1 A modelagem dos indicadores e das regras — sem IA

O script `modeling/calcula_indicadores.py` calcula os sete indicadores do
projeto, entre eles a razão de riqueza (PIB per capita do município dividido pelo
do Brasil), o HHI de concentração setorial e a dependência da administração
pública.

O arquivo `deployment/agente.py` é o analista do projeto, e **não usa IA
nenhuma**. Ele classifica o município por percentil contra a distribuição
nacional e aplica regras de decisão, produzindo três listas: achados, alertas e o
que acompanhar.

A decisão de modelagem mais importante dessa parte: as faixas de classificação
não são limites escolhidos à mão. São os **percentis 25, 50, 75 e 90 da
distribuição nacional daquele ano**, recalculados a cada consulta. Dizer que um
município tem dependência "muito alta" significa, de forma verificável, que ele
está entre os 10% mais dependentes do Brasil naquele ano.

### 4.2 A modelagem de linguagem — os dois modelos locais

| Uso | Modelo | Parâmetros |
|---|---|---|
| Resumo de texto (TP4) | `recogna-nlp/ptt5-base-summ` | 223 milhões |
| Diagnóstico municipal (TP5) | `Qwen/Qwen2.5-1.5B-Instruct` | 1,54 bilhão |

A justificativa do primeiro, com os critérios, os modelos considerados e a
comparação entre eles, está em `modeling/escolha_do_modelo.md`, seção 6. O
experimento que definiu os parâmetros de geração está na seção 7 do mesmo
arquivo.

A engenharia de prompt do segundo está em `modeling/engenharia_de_prompt.md`, com
as **oito versões** do prompt, o defeito que cada uma produziu e a correção que
gerou a versão seguinte.

### 4.3 A decisão central: divisão de trabalho

A decisão que mais mudou o resultado não foi a escolha do modelo nem a redação do
prompt, e sim **separar quem pensa de quem escreve**:

| Arquivo | Papel | Usa IA? |
|---|---|---|
| `deployment/agente.py` | **pensa** — classifica e aplica regras | não |
| `deployment/diagnostico_llm.py` | **escreve** — transforma a análise em três parágrafos | sim |

Isso não foi uma preferência de arquitetura, foi consequência de defeito medido.
Quando o modelo recebia os números crus e a tarefa de analisar, ele somava
percentuais que não podiam ser somados, comparava PIB total com PIB por habitante
e chegou a dizer que Uiramutã fica no Rio Grande do Norte. Tirando a análise das
mãos dele, esses erros deixaram de ser **possíveis**, em vez de ficarem apenas
proibidos por uma regra no prompt.

O registro completo dessa decisão está em `modeling/engenharia_de_prompt.md`,
seção 2.

---

## Fase 5 — Avaliação

**O que a fase pede:** verificar se o resultado atende ao objetivo do negócio, e
não apenas se o código roda.

Esta é a fase que a estrutura de pastas do TDSP não tem, e por isso é a que mais
justifica este documento. Ela foi feita de quatro maneiras.

### 5.1 Conferência dos números contra a publicação oficial

Os indicadores calculados foram comparados um a um com os números divulgados pelo
IBGE na notícia de 19/12/2025 sobre o PIB dos Municípios 2023. Bateram: a
participação das capitais em 2022 (27,5%) e em 2023 (28,3%), a participação dos 10
maiores municípios em 2023 (24,5%), o PIB per capita do Brasil, o de Saquarema
(RJ), o de Brasília (DF) com a razão de 2,41 e os dois menores do Maranhão.

Houve **uma divergência relevante**, e ela ficou registrada em vez de ser
apagada: Manari (PE). O IBGE divulga PIB per capita de R$ 7.201,70 e o cálculo do
projeto dá R$ 7.707,53. A população é a mesma, então a diferença está no PIB da
tabela, e a hipótese mais provável é uma revisão posterior do dado — hipótese que
**não foi confirmada**. O projeto mantém o valor da tabela oficial e avisa o
leitor.

**Onde está:** `data_acquisition/data_summary_report.md`, seção 6.

### 5.2 Avaliação do texto gerado, versão por versão

Cada versão do prompt foi executada, lida e medida. A tabela das execuções, com
pedaços gerados, tempo e velocidade, está na seção 4 de
`modeling/engenharia_de_prompt.md`, e o teste com quatro municípios de perfis
econômicos diferentes está na seção 5.

Essa avaliação encontrou defeitos reais, e três deles merecem destaque porque
mostram que **não todo defeito de texto se conserta no prompt**:

1. a versão 5 passou a escrever **um** parágrafo em vez de três, embora a regra
   dos três parágrafos estivesse no prompt desde a versão 2;
2. a versão 6 inventou "há também um ponto positivo" a respeito de um alerta, ou
   seja, apresentou um risco como vantagem;
3. a versão 8 inverteu o sentido da comparação em municípios de **baixa**
   dependência — e a causa não era o prompt, era a frase ambígua que a análise
   escrevia.

O terceiro caso é o mais instrutivo e está documentado em
`data_acquisition/data_summary_report.md`, seção 14: a correção foi feita no
`agente.py`, escrevendo a direção da comparação por extenso ("Isso é MENOS que a
mediana nacional"). A lição ficou registrada com essas palavras: **quando o dado
sai da análise ambíguo, nenhuma instrução de prompt conserta.**

### 5.3 Testes automáticos

| Script | O que verifica | Quantos |
|---|---|---|
| `modeling/verifica_tp5.py` | o projeto inteiro: arquivos, importações, análise de um município real do CSV, rotas e schemas da API, bibliotecas instaladas | 38 testes |
| `deployment/testa_erros_api.py` | o tratamento de erro da API, situação por situação | 21 testes |
| `modeling/testa_agente.py` | a análise por regras, em perfis econômicos diferentes | 7 casos |

O `verifica_tp5.py` só lê, nunca escreve, e passou a ser o primeiro comando
rodado a cada sessão de trabalho depois que um desligamento forçado da máquina
corrompeu o ambiente virtual.

### 5.4 Avaliação contra o objetivo de negócio

A pergunta de negócio era se um gestor sem equipe de dados conseguiria enxergar a
posição da sua cidade. A resposta que a aplicação dá é verificável pelo próprio
usuário, e isso foi tratado como requisito e não como detalhe: a resposta de
`POST /diagnostico` devolve o campo `prompt_enviado`, com o texto exato que o
modelo recebeu. **Qualquer número do diagnóstico que não esteja ali foi inventado
pelo modelo**, e qualquer pessoa pode conferir isso sem olhar o código.

O registro da transparência como requisito de projeto está no
`business_understanding/project_charter.md`, seção 16.

---

## Fase 6 — Implantação

**O que a fase pede:** entregar a solução de forma que alguém diferente do autor
consiga usá-la, e pensar no que acontece depois que ela está no ar.

**O que foi feito.** Duas saídas, na pasta `deployment`:

- o **painel em Streamlit** (`app.py` e a pasta `paginas`), com nove páginas e
  menu de navegação;
- a **API em FastAPI** (`api.py`), com 12 rotas e 25 Response Models declarados
  em `respostas.py`, e documentação interativa gerada automaticamente em `/docs`.

Tudo roda **localmente**. Os dois modelos são baixados da HuggingFace e executados
na própria máquina, com PyTorch na versão de CPU. Não há chave de API, conta em
serviço externo nem dependência de nuvem: depois do primeiro download, o projeto
funciona sem internet e nenhum dado sai da máquina.

As decisões de implantação que não são óbvias, e o motivo de cada uma:

- **Nenhum modelo é carregado quando a API liga.** Cada um entra na memória na
  primeira vez que alguém pede o que ele faz, porque juntos passam de 3,5 GB.
- **`GET /analise` existe separada de `POST /diagnostico`.** Quem quiser só os
  insights não precisa esperar pelo modelo nem gastar memória com ele — a análise
  por regras responde na hora.
- **Dois `threading.Lock`.** Um impede dois carregamentos simultâneos do mesmo
  modelo; o outro devolve HTTP 429 quando alguém pede um diagnóstico enquanto
  outro está sendo gerado.
- **Dois tempos limite diferentes no painel**, e não um só: 30 segundos para as
  consultas rápidas e 1800 segundos para a geração do diagnóstico, porque um
  diagnóstico leva de 3,5 a 5 minutos e a primeira execução ainda precisa baixar
  3,09 GB de modelo.
- **A API não deve ser executada com `--reload`.** Esse parâmetro serve para
  desenvolvimento: ele reinicia a API a cada arquivo salvo, o que derruba um
  diagnóstico em andamento e mantém um processo Python a mais na memória.
- **`POST /modelo_diagnostico/descarregar`** existe para liberar os 2,9 GB quando
  a máquina precisar.

O que o CRISP-DM chama de **monitoramento e manutenção** está resolvido por dois
mecanismos: o `verifica_tp5.py`, que confere o estado do projeto em 38 testes
antes de qualquer sessão de trabalho, e a rota de descarregar o modelo, que é a
gestão de memória da máquina onde a aplicação roda.

**Onde está:** a pasta `deployment` inteira; a seção "Como rodar" do `README.md`,
com todos os comandos e o aviso do download inicial; e `docs/imagens`, com as
capturas da aplicação funcionando, exibidas na seção "A aplicação funcionando" do
`README.md`.

---

## As voltas do ciclo

O CRISP-DM é um ciclo, e não uma fila. Neste projeto o ciclo voltou atrás três
vezes, e as três estão documentadas:

**1. Da modelagem para o entendimento do negócio.** Quando a IA generativa entrou
no TP4, o que a aplicação entrega na ponta mudou, e o problema de negócio
precisou ser reescrito. Está na seção 13 do Project Charter e na seção 7 do
`planejamento_llm.md`, que admite que a prioridade entre as aplicações previstas
foi invertida.

**2. Da avaliação para a modelagem, oito vezes.** Cada versão do prompt foi
gerada por um defeito observado na versão anterior. O percurso completo está em
`modeling/engenharia_de_prompt.md`.

**3. Da avaliação para a preparação dos dados.** Este foi o retorno mais longo do
ciclo. A avaliação do texto gerado para municípios ricos mostrou uma inversão de
sentido; a investigação mostrou que a causa não estava no modelo nem no prompt, e
sim na frase que a análise produzia. A correção foi feita na origem, no
`agente.py`, e está na seção 14 do `data_summary_report.md`.

A conclusão que ficou dessas voltas está na seção 7 do
`engenharia_de_prompt.md`: **num modelo pequeno, a última linha do pedido pesa
mais que uma regra no prompt do sistema** — e nem todo defeito de texto é um
defeito de prompt.

---

## CRISP-DM e TDSP lado a lado

As duas metodologias não competem neste projeto: o TDSP organizou as pastas e o
CRISP-DM organizou o trabalho. A correspondência é esta:

| Fase do CRISP-DM | Pasta do TDSP | Artefato principal |
|---|---|---|
| Entendimento do negócio | `business_understanding` | `project_charter.md`, `planejamento_llm.md` |
| Entendimento dos dados | `data_acquisition` | `data_summary_report.md`, seções 1, 2 e 5 |
| Preparação dos dados | `data_acquisition` | `data_summary_report.md`, seções 3 e 4 |
| Modelagem | `modeling` | `escolha_do_modelo.md`, `engenharia_de_prompt.md` |
| Avaliação | — (sem pasta equivalente) | este documento, mais as seções 6 e 14 do `data_summary_report.md` e os três scripts de teste |
| Implantação | `deployment` | o painel, a API e a seção "Como rodar" do `README.md` |

A única fase do CRISP-DM que não tem pasta correspondente no TDSP é a
**Avaliação**, e é por isso que ela ficou espalhada: parte no relatório de dados,
parte nos documentos de modelagem e parte em scripts de teste. A seção 5 deste
documento é o lugar onde ela está reunida.

## Autor

Ruan Luiz Fernandes da Silva Lima — Ciência de Dados, Projeto de Bloco:
Inteligência Artificial Aplicada.