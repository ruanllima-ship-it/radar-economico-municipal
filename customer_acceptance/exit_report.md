# Exit Report — Radar Econômico Municipal

Projeto de Bloco: Inteligência Artificial Aplicada — Ciência de Dados
Aluno: Ruan Luiz Fernandes da Silva Lima
Versão final (Assessment) — encerramento do projeto
Repositório: https://github.com/ruanllima-ship-it/radar-economico-municipal

## 1. O que este documento é

O Project Charter diz o que o projeto **ia** fazer. Este diz o que ele **fez**.

É o artefato da fase de Customer Acceptance do TDSP: o fechamento. Ele confere
as metas uma a uma, informa o desempenho medido, explica como operar a solução e
registra o que ficou de fora. Nada aqui é repetição dos outros documentos — onde
o assunto já está escrito em outro lugar, este documento aponta para lá.

## 2. O que foi entregue

Uma aplicação local completa, em duas portas:

- **Painel em Streamlit**, com nove páginas e menu de navegação, filtros de ano,
  estado e município válidos para todas elas.
- **API em FastAPI**, com 12 rotas, 25 Response Models e documentação interativa
  gerada automaticamente em `/docs`.

Dentro dela, três camadas de inteligência, nessa ordem de dependência:

1. **Sete indicadores** calculados a partir das bases oficiais do IBGE, cobrindo
   os 5.570 municípios de 2010 a 2023 (77.980 linhas).
2. **Um analista em Python sem IA** (`deployment/agente.py`), que classifica o
   município por percentil contra a distribuição nacional do ano e produz
   achados, alertas e o que acompanhar.
3. **Dois modelos de linguagem locais**, um que resume texto e outro que
   transforma a análise acima em três parágrafos de texto corrido.

A documentação do projeto são sete arquivos: `README.md`, `docs/crisp_dm.md`,
`business_understanding/project_charter.md`,
`business_understanding/planejamento_llm.md`,
`data_acquisition/data_summary_report.md`, `modeling/escolha_do_modelo.md` e
`modeling/engenharia_de_prompt.md`.

## 3. As metas, conferidas

As metas estão declaradas nas seções 4 e 18 do Project Charter. O resultado
final de cada uma:

| Meta | Situação final |
|---|---|
| Cobertura: 5.570 municípios, 10 anos ou mais desde 2010 | **Atingida** — 5.570 municípios e 14 anos, 77.980 linhas |
| Confiabilidade: base reconstruída por script, menos de 1% de nulos | **Atingida** — 0,03%, todos com explicação documentada |
| Usabilidade: três filtros e resposta abaixo de 3 segundos | **Atingida** — primeira carga de 2 a 4 s, depois cerca de 0,02 s por cache |
| Validação: os indicadores baterem com os números oficiais | **Atingida com uma ressalva** — ver seção 4 abaixo |
| Interoperabilidade: indicadores consumíveis por outro programa, com documentação | **Atingida** — API com 12 rotas e `/docs` |
| IA generativa rodando localmente, sem chave e sem enviar dado para fora | **Atingida** — dois modelos locais em CPU |
| O modelo nunca produzir número que não esteja na análise | **Atingida e verificável** pelo campo `prompt_enviado` |
| A análise funcionar sem o modelo | **Atingida** — `GET /analise` responde na hora |
| A aplicação subir mesmo sem o PyTorch instalado | **Atingida** — imports dentro da função, rota responde 503 |
| Documentar a evolução do prompt com defeito e correção | **Atingida** — oito versões registradas |
| Testar o agente em perfis econômicos opostos | **Atingida** — quatro municípios, de 0,31× a 10,83× a riqueza nacional |

**Uma meta não foi atingida inteiramente, e não é por falta de trabalho:** a
análise setorial não existe para 2022 e 2023, porque o IBGE publicou esses dois
anos sem a abertura por setor. O agente detecta a ausência e faz a análise
reduzida à riqueza e à trajetória, em vez de inventar o que não tem.

## 4. A ressalva da validação

Os indicadores foram conferidos contra a divulgação oficial do IBGE de
19/12/2025 e bateram, com diferenças de centavos por arredondamento — exceto
**Manari (PE)**. O projeto calcula R$ 7.707,53 de PIB per capita e o IBGE divulga
R$ 7.201,70. A população é a mesma, então a diferença está no PIB da tabela, e a
hipótese mais provável é uma revisão posterior do dado, **que não foi
confirmada**.

A decisão foi manter o valor da tabela oficial e registrar a divergência, em vez
de ajustar o número para bater. O caso está detalhado na seção 6 do
`data_acquisition/data_summary_report.md`.

## 5. Desempenho medido

| O que | Medida |
|---|---|
| Primeira carga do painel | 2 a 4 segundos |
| Cliques seguintes, com cache | cerca de 0,02 segundo |
| `GET /analise` (análise sem IA) | resposta imediata |
| Resumo de texto | 5 a 15 segundos |
| Diagnóstico escrito pelo modelo | 3,5 a 5 minutos |
| Memória do modelo de diagnóstico | cerca de 2,9 GB em `bfloat16` |
| Velocidade de geração | 6,3 pedaços/s isolado, 1,4 a 1,7 em uso real no painel |

Os dois números de velocidade estão registrados separados de propósito. A
diferença é disputa de memória com o painel e com o navegador, e informar só o
número bom seria enganar quem for rodar.

## 6. Como o projeto é operado

Tudo roda na máquina local. Não há chave de API, conta em serviço externo nem
dependência de nuvem: depois do primeiro download dos modelos, a aplicação
funciona sem internet e nenhum dado sai da máquina.

Os comandos completos estão na seção "Como rodar" do `README.md`. O essencial:

- `py modeling\verifica_tp5.py` confere o projeto inteiro em 38 testes, só lê e
  nunca escreve. É o primeiro comando de qualquer sessão.
- `streamlit run deployment\app.py` abre o painel.
- `py -m uvicorn deployment.api:app` liga a API, em outro terminal. **Sem
  `--reload`**: esse parâmetro reinicia a API a cada arquivo salvo e derruba um
  diagnóstico em andamento.
- `POST /modelo_diagnostico/descarregar` libera os 2,9 GB quando a máquina
  precisar.

## 7. O que fica de fora

Registrado aqui para que ninguém use a ferramenta esperando o que ela não faz:

1. **Não há análise setorial em 2022 e 2023**, pelo motivo da seção 3.
2. **Os valores são correntes e não foram deflacionados.** Comparar valor entre
   anos distantes exige cuidado; os indicadores de participação e de razão não
   sofrem com isso, porque comparam valores do mesmo ano.
3. **PIB per capita alto não significa população rica.** Municípios com petróleo,
   mineração ou refinaria distorcem o indicador, e o painel avisa quando a razão
   de riqueza passa de 3.
4. **O agente analisa um município por vez.** Comparação entre municípios
   continua sendo trabalho da página de Comparação, não do diagnóstico.
5. **O texto gerado tem deslizes de redação conhecidos**, documentados na seção 6
   do `modeling/engenharia_de_prompt.md`. Nenhum deles afeta um número, e a
   conferência está disponível pelo `prompt_enviado`.
6. **O projeto mede concentração econômica, não desenvolvimento.** O que ele
   mostra não diz se a população vive bem. A seção 17 do Project Charter tem a
   lista completa do que o projeto não mede.

## 8. O que eu aprendi, e faria diferente

**Tirar a análise das mãos do modelo foi a decisão que mais mudou o resultado.**
Quando ele recebia os números crus, somava percentuais que não podiam ser
somados e chegou a colocar Uiramutã no Rio Grande do Norte. Separando quem pensa
de quem escreve, esses erros deixaram de ser possíveis, em vez de ficarem apenas
proibidos por uma regra.

**Nem todo defeito de texto se conserta no prompt.** A inversão de sentido da
versão 8 era ambiguidade do dado, a truncagem da versão 4 era erro no meu código
de limpeza, e o ideograma chinês precisou de filtro em código. Gastei tempo
reescrevendo prompt para problemas que não estavam no prompt.

**O que eu faria diferente:** escreveria o `verifica_tp5.py` no começo, e não
depois que um desligamento forçado corrompeu o ambiente. Ter um comando que diz
em dez segundos se o projeto está inteiro teria economizado horas de
diagnóstico. E manteria o ambiente virtual fora de pasta sincronizada por nuvem
desde o primeiro dia — o OneDrive esvaziou as DLLs do PyTorch e quebrou o
ambiente inteiro.

## 9. Encerramento

A solução está funcionando, versionada, documentada e reproduzível a partir do
repositório público. Qualquer pessoa com o Python instalado consegue
reconstruir a base do zero, subir o painel e a API e gerar um diagnóstico, só com
o que está no `README.md`.

O projeto é entregue como está, com os limites da seção 7 declarados.