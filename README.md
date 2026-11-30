# Web Scraping Integra IF

Coleta automatizada, tratamento e análise de dados de docentes da Plataforma Integra IF para estudar a representatividade racial em cursos de Tecnologia da Informação e Comunicação (TIC) dos Institutos Federais.

Este repositório reúne a implementação desenvolvida para o Trabalho de Conclusão de Curso **“Análise da Representatividade Racial de Docentes dos Institutos Federais que Atuam em Cursos de Tecnologia da Informação e Comunicação”**, de **Pedro Augusto Nascimento**, sob orientação de **Renato Miranda Filho**, no **Instituto Federal de Minas Gerais (IFMG), campus Sabará**.

O projeto disponibiliza os scripts, os perfis coletados, as fotografias e os resultados utilizados na pesquisa. Permite acompanhar o percurso dos dados, desde a extração dos currículos até a geração de tabelas, gráficos, mapas e comparações com o Censo Demográfico de 2022.

> As categorias de cor/raça presentes nesta base foram inferidas automaticamente a partir de fotografias. Elas não representam autodeclarações dos docentes. Os resultados devem ser interpretados considerando as limitações do método descritas neste documento e no TCC.

## Objetivo e recorte da pesquisa

A pesquisa investiga a composição racial da amostra docente e sua relação com região, formação acadêmica, participação em projetos e experiência em gestão. Também compara a distribuição encontrada com a composição populacional das regiões brasileiras.

Foram analisados dez Institutos Federais, distribuídos pelas cinco grandes regiões:

| Região | Institutos |
| --- | --- |
| Norte | IFAM e IFPA |
| Nordeste | IFBA e IFRN |
| Centro-Oeste | IF Goiano e IFB |
| Sudeste | IFMG e IFRJ |
| Sul | IFRS e IFSC |

O TCC delimita seu contexto aos cursos de Ciência da Computação, Engenharia da Computação, Sistemas de Informação e Análise e Desenvolvimento de Sistemas. **Na implementação atual, a seleção automatizada utiliza o filtro de área de atuação “Ciência da Computação” da Plataforma Integra IF**, seguido da verificação do cargo docente. Não há uma busca independente por cada um desses quatro cursos nem uma validação automática da atuação em cada curso.

## Como funciona

```mermaid
flowchart TD
    A[sites.txt: portais dos institutos] --> B[Selenium: busca e paginação]
    B --> C[Verificação do cargo docente]
    C --> D[Extração e limpeza dos currículos]
    C --> E[Decodificação das fotografias]
    D --> F[perfis: arquivos JSON]
    E --> G[fotos: imagens PNG]
    G --> H[DeepFace e RetinaFace: inferência por imagem]
    H --> F
    F --> I[Reestruturação dos dados]
    I --> J[perfis_estruturados]
    J --> K[Análises estatísticas e visualizações]
    G --> K
    L[Percentuais do Censo 2022 definidos no código] --> K
    K --> M[resultados: CSV, PNG, TXT e saídas no terminal]
```

### 1. Coleta dos perfis

O programa lê as URLs de `sites.txt` e abre os portais com Selenium e Google Chrome. Em cada portal, aceita o aviso de cookies quando disponível, seleciona a área de atuação, percorre as páginas de resultados e reúne os links dos perfis.

Cada perfil é aberto individualmente. A coleta prossegue quando a descrição do cargo contém o termo `docente`. São extraídos o instituto, o campus e as informações disponíveis nas abas de dados gerais, produção técnica, produção bibliográfica e outras produções.

As fotografias disponibilizadas em Base64 são decodificadas e salvas em `fotos/`. Os arquivos de imagem e de perfil recebem nomes baseados no nome da pessoa, sem acentos, em letras minúsculas e com espaços substituídos por sublinhados.

### 2. Limpeza e armazenamento

O módulo `cleaner_data.py` utiliza expressões regulares para separar seções e organizar informações como formação, atuações profissionais, direção e administração e participação em projetos. O módulo `save_json.py` grava um JSON por perfil em `perfis/`.

As principais chaves na raiz dos arquivos são:

| Chave | Conteúdo |
| --- | --- |
| `campus` | Unidade vinculada ao perfil |
| `instituto` | Instituto Federal de origem |
| `dados_gerais` | Formação, atuações profissionais, projetos e demais dados gerais |
| `producao_tecnica` | Produção técnica extraída do currículo |
| `producao_bibliografica` | Produção bibliográfica extraída do currículo |
| `producao_outra` | Outras produções disponíveis |
| `Cor/Raça` | Resultado da inferência por imagem, quando disponível |

### 3. Processamento das fotografias

O módulo `recognition.py` utiliza `DeepFace.analyze`, com a ação `race` e o detector RetinaFace. Para cada imagem processada, utiliza o primeiro resultado retornado e associa a categoria dominante ao JSON de mesmo nome.

A conversão adotada no estudo é:

| Categoria original do modelo | Categoria utilizada na análise |
| --- | --- |
| `white` | Branca |
| `black` | Preta |
| `asian` | Amarela |
| `latino hispanic`, `middle eastern` ou `indian` | Parda |

O campo `Cor/Raça` armazena `raca_original`, `raca_ibge`, `confiança` e `probabilidades_originais`. Apesar do nome da chave, o valor de `confiança` corresponde a `face_confidence`, relacionado à detecção facial; ele não mede a acurácia da categoria racial atribuída.

Esse mapeamento é uma aproximação metodológica do estudo. A categoria parda não existe como saída nativa do modelo, e a categoria indígena não é contemplada na análise. A opção `enforce_detection=False` também permite que o processamento continue sem exigir uma detecção facial válida; portanto, a existência de uma saída não comprova a identificação correta de um rosto ou de sua cor/raça.

### 4. Reestruturação dos dados

O módulo `reestrutura_json.py` lê `perfis/` e gera `perfis_estruturados/`. Nessa etapa:

- Os períodos textuais são convertidos em `ano_inicio` e `ano_fim`.
- Os cargos são separados em função, vínculo e descrição.
- A natureza dos projetos é padronizada.
- Os nomes dos integrantes das equipes são normalizados.

### 5. Análise e apresentação dos resultados

A classe `AnaliseDadosTCC`, em `analise_dados.py`, transforma os perfis estruturados em um DataFrame e produz análises sobre:

- Cobertura da coleta e disponibilidade de fotografias por instituto.
- Distribuição de cor/raça por instituto e região, em números absolutos e percentuais.
- Maior nível de formação registrado no currículo.
- Indicador de participação em projetos e experiência em gestão ou chefia.
- Distribuição dos anos de ingresso identificados, agrupados em períodos.
- Comparação entre os grupos e mapas regionais da amostra e do Censo 2022.
- Teste qui-quadrado de aderência para os valores da amostra original.

Algumas regras influenciam a leitura dos resultados:

| Indicador | Regra implementada |
| --- | --- |
| Amostra das análises de cor/raça | Inclui perfis com categoria Branca, Parda, Preta ou Amarela registrada no JSON |
| Cobertura fotográfica | Cruza os nomes dos JSONs com os arquivos existentes em `fotos/` |
| Formação máxima | Prioriza Doutorado, Mestrado e Especialização, conforme os níveis registrados; não verifica a conclusão pela data |
| Gestão/chefia | Procura palavras como coordenador, chefe, diretor e gerente nas atuações e na seção de direção e administração |
| `total_projetos` | Soma os anos de duração extraídos dos projetos, contando cada intervalo de forma inclusiva; não é uma contagem de projetos distintos |
| Ano de ingresso | Seleciona o menor ano inicial identificado em vínculos com instituições reconhecidas pela regra textual, entre 1950 e 2026 |

Os percentuais de formação gerados em `tabela_formacao_raca_pct.csv` são normalizados por nível de formação. Já `comparacao_curriculos_todas_racas.csv` apresenta a distribuição da formação dentro de cada grupo de cor/raça. Esses denominadores são diferentes.

Os percentuais do Censo 2022 estão definidos diretamente no código, com referência à [Tabela 9605 do SIDRA/IBGE](https://sidra.ibge.gov.br/tabela/9605). Não há consulta automática à API do IBGE. A geração dos mapas baixa a malha dos estados em GeoJSON do projeto [Click That 'Hood](https://github.com/codeforamerica/click_that_hood/blob/master/public/data/brazil-states.geojson).

## Estrutura do repositório

```text
Web-Scraping-Integra-IF/
├── main.py                  # Orquestra as etapas do pipeline
├── browser.py               # Inicializa Chrome e ChromeDriver
├── scrapper.py              # Navega, filtra, pagina e extrai perfis
├── cleaner_data.py          # Trata os textos extraídos
├── save_json.py             # Salva os perfis em JSON
├── recognition.py           # Processa imagens e atualiza os JSONs
├── reestrutura_json.py      # Padroniza períodos, cargos e projetos
├── analise_dados.py         # Gera análises, tabelas e visualizações
├── requirements.txt         # Dependências declaradas
├── sites.txt                # Portais utilizados na coleta
├── fotos/                   # Fotografias dos perfis
├── perfis/                  # Perfis coletados e resultados por imagem
├── perfis_estruturados/      # Dados preparados para análise
└── resultados/              # Tabelas e visualizações
```

## Preparação do ambiente

Para o fluxo completo, utilize **Python 3.12**, Git, Google Chrome e conexão com a internet. O código importa `imghdr`, módulo removido da biblioteca padrão a partir do Python 3.13.

Clone o repositório e crie um ambiente virtual:

```bash
git clone https://github.com/PedroAugustoNascimento/Web-Scraping-Integra-IF.git
cd Web-Scraping-Integra-IF
python -m venv .venv
```

Ative o ambiente conforme seu sistema:

```powershell
# Windows / PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# Linux / macOS
source .venv/bin/activate
```

Instale as dependências:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install numpy pandas opencv-python scikit-learn scipy
```

O segundo comando de instalação explicita bibliotecas importadas pelo código que não estão listadas diretamente no `requirements.txt`; algumas também podem ser instaladas como dependências transitivas.

O ChromeDriver é gerenciado por `webdriver-manager`. O primeiro processamento com DeepFace pode exigir o download dos pesos dos modelos. As versões das bibliotecas não estão fixadas no arquivo de dependências; o TCC informa o uso do DeepFace 0.0.100, mas a instalação atual não garante essa mesma versão.

Execute os comandos abaixo **na raiz do repositório**, pois os caminhos utilizados são relativos a esse diretório.

## Reprodução com os dados disponíveis

Para refazer as análises sem uma nova coleta nem novo processamento das fotografias, utilize os JSONs de `perfis_estruturados/` e as imagens de `fotos/` já incluídos no repositório:

```bash
python -c "from analise_dados import AnaliseDadosTCC; AnaliseDadosTCC(pasta_perfis='perfis_estruturados', pasta_resultados='resultados_reproducao', pasta_fotos='fotos').executar_todas()"
```

As novas saídas serão gravadas em `resultados_reproducao/`, permitindo compará-las com os arquivos originais de `resultados/`. A conexão com a internet continua necessária para baixar a malha geográfica dos mapas.

Caso queira refazer também a estruturação dos JSONs de `perfis/`, execute antes:

```bash
python reestrutura_json.py
```

Esse comando regrava os arquivos correspondentes em `perfis_estruturados/`. Preserve uma cópia da base original se precisar comparar versões.

## Execução de uma nova coleta

Confira os portais de `sites.txt`, mantendo uma URL por linha. O arquivo já contém os endereços utilizados para os dez institutos da pesquisa.

Inicie o fluxo completo com:

```bash
python -c "from main import main; main()"
```

**Esse é o comando necessário na versão atual:** `main.py` define a função `main()`, mas não contém a chamada `if __name__ == '__main__': main()`. Da mesma forma, executar somente `python analise_dados.py` não inicia as análises; utilize a chamada explícita mostrada anteriormente.

O fluxo completo abre o navegador, coleta os perfis, encerra o Chrome, processa as imagens, reestrutura os JSONs e executa as análises. Erros tratados no nível de cada portal são acrescentados a `sites_com_erro.txt`.

Uma nova execução pode sobrescrever perfis, fotografias e resultados de mesmo nome. Ela também mantém arquivos antigos que não forem substituídos. Para obter uma coleta independente e preservar o recorte original, utilize uma cópia separada do projeto com as pastas de dados vazias.

## Resultados da amostra original

Os números centrais apresentados no TCC e nos arquivos de resultados são:

| Indicador | Resultado |
| --- | ---: |
| Institutos Federais analisados | 10 |
| Perfis coletados | 1.384 |
| Perfis com fotografia | 964 |
| Perfis sem fotografia | 420 |
| Perfis com categoria de cor/raça atribuída | 955 |
| Fotografias sem classificação contabilizada | 9 |

O TCC registra 135 campi, sete reitorias e um polo de inovação, totalizando 143 unidades organizacionais.

Entre os 955 perfis classificados:

| Categoria inferida | Quantidade | Percentual |
| --- | ---: | ---: |
| Branca | 530 | 55,50% |
| Parda | 325 | 34,03% |
| Preta | 32 | 3,35% |
| Amarela | 68 | 7,12% |

A proporção de docentes classificados como pretos variou de **0,82% no Sul** a **5,29% no Nordeste**. Esses valores descrevem a amostra analisada e não podem ser generalizados automaticamente para todos os docentes dos Institutos Federais.

A taxa de 99,1% corresponde aos 955 perfis classificados entre as 964 fotografias disponíveis. Ela não representa uma medição de acurácia racial contra autodeclarações ou uma base de referência validada.

### Arquivos para consultar

| Conteúdo | Saídas principais em `resultados/` |
| --- | --- |
| Cobertura por instituto | `tabela_cobertura_institutos.csv`, `grafico_cobertura_if.png` |
| Cor/raça por instituto | `tabela_raca_if.csv`, `tabela_raca_if_pct.csv` e gráficos correspondentes |
| Cor/raça por região | `tabela_raca_regiao.csv`, `tabela_raca_regiao_pct.csv` e gráficos correspondentes |
| Formação acadêmica | `tabela_formacao_raca.csv`, `tabela_formacao_raca_pct.csv` e gráficos correspondentes |
| Indicador de projetos | `tabela_projetos_raca.csv`, `grafico_projetos_raca.png` |
| Gestão e chefia | `tabela_gestao_raca.csv`, `grafico_gestao_raca.png` |
| Ingresso por período | `tabela_evolucao_raca_absoluta.csv`, `tabela_evolucao_raca_pct.csv` e gráficos de evolução |
| Comparação dos currículos | `comparacao_curriculos_todas_racas.csv` |
| Mapas regionais | `mapa_raca_regioes_pct.png`, `mapa_raca_regioes_censo2022.png` |

A execução também gera `lista_campi_coletados.txt`. O teste qui-quadrado imprime sua tabela no terminal, sem exportá-la para CSV.

O repositório inclui ainda `arvore_decisao_demografica.png` e um método para gerar uma árvore exploratória de gestão. Esse método não é chamado por `executar_todas()` e não constitui uma demonstração de causalidade.

## Comparação estatística e limites de reprodução

O teste qui-quadrado compara as frequências observadas com frequências esperadas calculadas a partir do Censo 2022. Os percentuais das quatro categorias são normalizados para somar 100%, pois as demais categorias não integram o recorte. A frequência esperada de cada categoria é calculada por `E_i = N × p_i / soma(p)`. O nível de significância adotado é de 5%; o TCC apresenta `p < 0,001` nas cinco regiões.

**No código atual, `teste_qui_quadrado()` utiliza contagens observadas fixas da amostra original, em vez de calculá-las a partir do DataFrame carregado.** Assim, uma nova coleta pode atualizar as tabelas e os gráficos, enquanto o teste continua apresentando os valores originais. Para aplicar o teste a outra base, é necessário atualizar sua implementação ou as contagens utilizadas.

A reprodução exata também depende da preservação dos dados, das versões das bibliotecas e dos modelos. Uma coleta posterior pode encontrar perfis novos, currículos alterados ou fotografias diferentes. Os seletores do Selenium dependem da estrutura atual dos portais; mudanças no site podem exigir ajustes, inclusive na paginação.

Os nomes de arquivos são baseados apenas no nome da pessoa, podendo ocorrer colisões entre homônimos. A ausência de informação curricular é tratada por regras de extração e valores padrão e não comprova ausência de atividade. O ano de ingresso é uma aproximação extraída do currículo, e não um registro administrativo de admissão.

Por fim, a inferência por fotografias está sujeita a vieses do modelo, iluminação, enquadramento e qualidade da imagem. A conversão das categorias internacionais para o contexto brasileiro não equivale à autodeclaração. As análises são descritivas e não estabelecem relações causais entre cor/raça, formação, produção ou acesso à gestão.

## Referências

- **TCC:** NASCIMENTO, Pedro Augusto. *Análise da Representatividade Racial de Docentes dos Institutos Federais que Atuam em Cursos de Tecnologia da Informação e Comunicação*. IFMG, campus Sabará, 2026. Orientação: Renato Miranda Filho.
- **Código e dados:** [Web-Scraping-Integra-IF](https://github.com/PedroAugustoNascimento/Web-Scraping-Integra-IF).
- **Referência populacional:** [Censo Demográfico 2022 — Tabela 9605 do SIDRA/IBGE](https://sidra.ibge.gov.br/tabela/9605).

Este repositório acompanha a pesquisa e permite examinar sua implementação e reproduzir suas etapas computacionais, observadas as regras e limitações descritas acima.
