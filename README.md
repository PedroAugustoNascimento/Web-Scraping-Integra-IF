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
