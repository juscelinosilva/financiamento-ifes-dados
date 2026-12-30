# Bases de dados e notas técnicas dos modelos de financiamento das IFES

Repositório: <https://github.com/juscelinosilva/financiamento-ifes-dados>

Base de referência para uso geral das Instituições Federais de Ensino Superior (IFES) e da Secretaria de Educação Superior (SESu/MEC): bases de dados de ensino, orçamento e despesa de custeio e as notas técnicas da Diretoria de Modelos de Financiamento da Rede de IFES (DMF/SESu/MEC) que as descrevem e as aplicam aos modelos de financiamento (matrizes OCC, PNAES, INCLUIR, Atividade Embarcada e IFES sem HU). A tese *Modelo Estoque-Fluxo (MEF) e Θ-Equilíbrio aplicado ao Financiamento das IFES: uma proposta para o PNAES*, de Juscelino Silva (UFCA), é uma das aplicações.

As IFES podem reproduzir os cálculos, conferir os valores da sua instituição e reutilizar as bases em análises próprias. Todos os dados são **agregados** (por curso, turno, programa, IFES, município ou UF); não há dados individuais de estudantes.

Para começar, leia o `guia_notas.pdf`, que traz a sequência, o conteúdo e o encadeamento das notas, e a `nt_bases_dados`, que descreve as fontes e as regras de construção de cada base. As bases se relacionam pelos identificadores `id_ies`, `id_curso`, `id_cine_grau`, `id_municipio` e `id_uf`; as de custeio, por `id_natureza_despesa`, `id_ubc` e `id_fonte`, e às IFES pela unidade orçamentária (`id_uo`).

## Resumo

| Conteúdo | Quantidade |
|---|---|
| Tabelas em `bases_elaboradas/` | 36 (14 fato e 22 dimensão), com 315.024 linhas e 3.772.592 valores |
| Tabelas em `resultados_elaborados/` | 5 (4 fato e 1 dimensão), com 53.986 linhas e 1.517.149 valores, mais as planilhas `pesos_curso_2025.xlsx` e `pesos_pos_2025.xlsx` |
| Total de tabelas (CSV) | 41 (18 fato e 23 dimensão), com 369.010 linhas e 5.289.741 valores |
| Notas técnicas em `notas/` | 22 (PDF), mais o guia das notas |

Valores são o número de linhas vezes o de colunas de cada tabela. As linhas não incluem o cabeçalho.

Convenção dos nomes: `tb_f_` é uma tabela **fato**, que guarda medidas (contagens, valores, notas) por chave, como `tb_f_curso_ano` (matrículas por curso e ano); `tb_d_` é uma tabela **dimensão**, que guarda os atributos descritivos de uma entidade, como `tb_d_ifes` (sigla, município e UF de cada IFES). O nome termina, quando útil, com a granularidade (`_ies`, `_curso`, `_programa`, `_uf`) e com o nível de ensino (`_grad`, `_pos`).

## Estrutura

```
bases_elaboradas/      bases elaboradas a partir de dados observados (UTF-8, vírgula como separador, ponto decimal)
resultados_elaborados/ aluno equivalente, qualidade da graduação, PLOA por modelo de financiamento e pesos de custo
datapackage.json       descrição legível por máquina: colunas, tipos, chaves primárias e estrangeiras de cada arquivo
dicionario_colunas.csv tipo, nulos, chaves e descrição de cada coluna de cada arquivo
notas/                 notas técnicas em PDF
```

## Bases elaboradas

Convenções: tabelas fato têm o prefixo `tb_f_` e tabelas dimensão, `tb_d_`; nomes de colunas em `snake_case`; identificadores com prefixo `id_`; indicadores 0/1 com o nome direto do atributo; turno com as letras N, I, M e V (noturno, integral, matutino e vespertino); chave do rótulo CINE com o grau (`id_cine_grau`).

| Arquivo | Conteúdo |
|---|---|
| `tb_f_curso_ano.csv` | Censo da Educação Superior (cursos de graduação das IFES), por curso e ano, 2010 a 2025, com o rótulo-grau CINE |
| `tb_f_curso_ano_turno.csv` | Vagas, ingressantes, matrículas e concluintes por curso, ano e turno |
| `tb_d_curso.csv` | Ano de início de cada curso e indicador de curso novo |
| `tb_d_cine_duracao.csv` | Duração padrão por rótulo-grau CINE, com a carga horária normativa |
| `tb_d_cine_carga_horaria_ativo.csv`, `tb_d_cine_carga_horaria_inativo.csv`, `tb_d_cine_carga_horaria_sem_curso.csv` | Carga horária mínima normativa por rótulo CINE, segundo a situação do rótulo |
| `tb_f_forca_trabalho_ies.csv` | Técnico-administrativos, docentes em exercício por regime de trabalho e vínculos de docentes com a pós-graduação, por IFES e ano, 2010 a 2025 |
| `tb_d_campus_novo_pac.csv` | Campi do Novo PAC, com o município e a marca de credenciamento na CERES/MEC em 2025 |
| `tb_d_parametro_cine.csv` | Duração e retenção padrão da estimativa vigente do aluno equivalente, por rótulo CINE |
| `tb_f_cadunico_curso.csv` | Matrículas por faixa de renda *per capita* no Cadastro Único, por curso das IFES |
| `tb_d_bonus.csv` | Bônus de turno, de interiorização e de fora de sede, por IFES, município e turno |
| `tb_d_municipio.csv` | Municípios: Amazônia Legal, classificação REGIC e IDHM 2010 |
| `tb_d_ifes.csv` | Cadastro das IFES: sigla, unidade orçamentária, município e UF da sede, região, ato e data de criação e federalização |
| `tb_d_uf.csv` | UFs com a cesta de alimentos e o aluguel de referência |
| `tb_f_pof_uf.csv` | Pesquisa de Orçamentos Familiares por UF e classe de renda |
| `tb_d_ubc.csv` | Unidades Básicas de Custeio (21), que agrupam as naturezas de despesa de custeio por finalidade |
| `tb_d_natureza_despesa.csv` | Naturezas de despesa de custeio (grupo 3), com a UBC, o elemento de origem das despesas de exercícios anteriores e a marca de serviço terceirizado |
| `tb_d_fonte_recurso.csv` | Fontes de recursos, com a marca de recurso próprio |
| `tb_f_discente_pos_programa.csv` | Discentes matriculados e titulados no mestrado e no doutorado por IFES e programa de pós-graduação, 2025 |
| `tb_f_nota_capes_programa.csv` | Nota CAPES dos programas de pós-graduação das IFES, 2024 e 2025 |
| `tb_d_programa_pos.csv` | Programas de pós-graduação: nome, área de avaliação, ano de início e modalidade |
| `tb_d_nivel_pos.csv` | Níveis da pós-graduação: duração padrão e idade máxima do programa novo |
| `tb_f_enade_curso.csv` | Enade dos cursos presenciais das IFES, 2021, 2022, 2023 e 2025 |
| `tb_f_enamed_curso.csv` | Enamed de 2026 dos cursos de Medicina |
| `tb_f_residencia.csv` | Residência médica e multiprofissional em saúde por IFES, instituição e programa, com a duração e as bolsas, 2026 |
| `tb_f_medicina_sem_hu.csv` | Matrículas de Medicina, por etapa do curso, nas localidades sem hospital universitário próprio, coletadas pela DDES/SESu, 2026 |
| `tb_f_orcamento_ifes_ano.csv` | Orçamento por unidade orçamentária, ação, fonte, GND e resultado primário, 2010 a 2027 (SIOP) |
| `tb_f_rap_ifes_ano.csv` | Restos a pagar não processados, com as mesmas chaves, 2011 a 2026 (SIOP) |
| `tb_f_custeio_ubc.csv` | Empenhado de custeio da rede por fonte, ação e natureza de despesa, 2010 a 2025 (SIOP) |
| `tb_d_acao_orcamentaria.csv`, `tb_d_programa.csv`, `tb_d_subfuncao.csv`, `tb_d_gnd.csv`, `tb_d_resultado_primario.csv` | Classificações do orçamento |
| `tb_d_hospital_residencia.csv` | Instituições (CNPJ) das residências em saúde e a IFES a que se ligam |

## Resultados elaborados

Indicadores calculados a partir das bases acima e o PLOA por modelo de financiamento.

| Arquivo | Conteúdo |
|---|---|
| `tb_f_aluno_equivalente_grad.csv` | Matrícula de Referência e Aluno Equivalente por curso e turno, 2018 a 2025, com os coeficientes do MEF, a origem da referência (MEF ou matrícula observada) e os bônus |
| `tb_f_ploa_matriz_ies.csv` | PLOA de cada IFES por modelo de financiamento, 2022 a 2027 (2027: PLOA enviado ao Congresso) |
| `tb_d_matriz_financiamento.csv` | Modelos de financiamento do orçamento das IFES no SIMEC: OCC, PNAES, CONDETUF, REUNI e outros, 18 linhas |
| `tb_f_qualidade_curso.csv`, `tb_f_qualidade_ies.csv` | Indicador de qualidade da graduação, por curso e por IFES |
| `pesos_pos_2025.xlsx` | Planilha dos pesos de custo do mestrado e do doutorado, por área de avaliação e programa |
| `pesos_curso_2025.xlsx` | Planilha dos pesos de custo por curso de graduação: itens de infraestrutura usados, score, peso e Matrícula de Referência de 2025, mais as ABI com menos de 10 anos e os parâmetros |

A origem de cada base e as regras de construção estão na nota `nt_bases_dados`; o aluno equivalente, na `nt_mef_indicadores` e na `nt_mef_vigente`. A planilha `pesos_curso_2025.xlsx` está descrita na nota `nt_pesos_curso`; a `pesos_pos_2025.xlsx`, na `nt_pesos_pos`; e a `tb_d_campus_novo_pac.csv`, na `nt_novos_campi_pac`. Chaves e relações entre os arquivos estão em `datapackage.json`. Os microdados do Censo e as demais fontes originais não fazem parte do repositório; as fontes são citadas nas notas.

## Notas técnicas

As notas estão na ordem de leitura do `guia_notas.pdf`. Versão de 29 de dezembro de 2026, exceto a `nt_pesos_curso`, de 30 de dezembro de 2026.

| Nº | Arquivo (`notas/`) | Título |
|---|---|---|
| 1 | `nt_bases_dados.pdf` | Bases de dados das IFES: ensino, orçamento e despesa de custeio |
| 2 | `nt_base_turno.pdf` | Base por turno: construção e rótulo de turno |
| 3 | `nt_regra_abi.pdf` | Cursos de Área Básica de Ingresso: permanência nas bases e uso no financiamento |
| 4 | `nt_duracao_padrao.pdf` | Duração padrão dos cursos de graduação: regra, normas e resultado |
| 5 | `nt_mef_indicadores.pdf` | Modelo de Estoque-Fluxo de Matrículas (MEF): indicadores, Coeficiente de Continuidade e matrícula estimada |
| 6 | `nt_mef_vigente.pdf` | Modelo de Estoque-Fluxo de Matrículas (MEF) e estimativa vigente de matrículas na graduação: comparação por curso-turno |
| 7 | `nt_rap.pdf` | Relação Aluno-Professor de referência (RAP): graduação e pós-graduação das IFES |
| 8 | `nt_bonus_turno.pdf` | Bônus de turno: oferta em turno único (noturno, matutino e vespertino) na graduação das IFES |
| 9 | `nt_bonus_interiorizacao.pdf` | Bônus de interiorização: hierarquia urbana da REGIC e oferta de graduação nas IFES |
| 10 | `nt_bonus_amazonia.pdf` | Bônus Amazônia: reconhecimento do território na graduação das IFES |
| 11 | `nt_ajuste_alimentacao_moradia.pdf` | Fator de Ajuste Alimentação–Moradia |
| 12 | `nt_ubc.pdf` | Unidades Básicas de Custeio: classificação da despesa de custeio das IFES |
| 13 | `nt_pesos_curso.pdf` | Pesos de custo por curso: ponderação da graduação pela infraestrutura de ensino |
| 14 | `nt_pesos_pos.pdf` | Pesos de custo da pós-graduação: mestrado e doutorado por área de avaliação da CAPES |
| 15 | `nt_pesos_residencia.pdf` | Pesos de custo da residência em saúde: médica e multiprofissional |
| 16 | `nt_equalizacao.pdf` | Equalização: o modelo de Θ-equilíbrio |
| 17 | `nt_matriz_occ.pdf` | Matriz OCC: participação das IFES e equalização |
| 18 | `nt_matriz_pnaes.pdf` | Matriz PNAES: participação das IFES e equalização |
| 19 | `nt_matriz_incluir.pdf` | Matriz INCLUIR: participação das IFES e equalização |
| 20 | `nt_matriz_embarcada.pdf` | Matriz Atividade Embarcada: participação das IFES e equalização |
| 21 | `nt_matriz_sem_hu.pdf` | Matriz IFES sem HU: participação das IFES |
| 22 | `nt_novos_campi_pac.pdf` | Modelo de Financiamento para novos campi: aplicação para os novos campi do PAC |

## Elaboração

Diretoria de Modelos de Financiamento da Rede de IFES (DMF/SESu/MEC), com a Coordenação-Geral de Planejamento e Orçamento das Instituições Federais de Educação Superior (CGPO), coordenada por Aline Pereira Leal, e a Coordenação-Geral de Estudos e Estratégias de Financiamento (CGEEF), coordenada por Wescley de Freitas Barbosa.

## Dados de 2026 e de 2027

Os valores de 2027 em `tb_f_ploa_matriz_ies.csv` e em `tb_f_orcamento_ifes_ano.csv` são os do PLOA enviado ao Congresso Nacional e podem mudar na tramitação. Os de 2026 em `tb_f_orcamento_ifes_ano.csv` e em `tb_f_rap_ifes_ano.csv` ainda podem mudar, porque o exercício não estava encerrado na data da extração.

## Licença e citação

Bases e notas estão sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br): o uso, a cópia e a adaptação são livres, com citação da autoria e indicação de eventuais alterações.

Como citar:

> SILVA, Juscelino; DMF/SESu/MEC. *Bases de dados e notas técnicas dos modelos de financiamento das IFES*. 2026. Repositório GitHub. Disponível em: https://github.com/juscelinosilva/financiamento-ifes-dados.

As fontes originais das bases (Censo da Educação Superior, Cadastro Único, IBGE, entre outras) têm as suas próprias condições de uso e estão citadas na nota `nt_bases_dados`.
