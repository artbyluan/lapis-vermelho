# Lápis Vermelho

**Você escreve. Ele corrige. Você aprende.**

Professor de português brasileiro · versão 1.6.4 — em estabilização

Lápis Vermelho é um plugin educacional de português brasileiro, desenvolvido para auxiliar na revisão de textos, na compreensão das regras gramaticais e no desenvolvimento da escrita autoral.

O projeto parte de um princípio simples: utilizar inteligência artificial para aprender a escrever melhor, sem delegar a ela a responsabilidade de pensar e escrever por nós.

## Filosofia

O Lápis Vermelho atua como um professor de português. Seu papel é identificar erros, explicar suas causas e orientar o aprendizado, respeitando a identidade de quem escreve.

O conteúdo, as ideias, os argumentos e as opiniões continuam pertencendo ao autor.

## Funcionalidades

- Correção ortográfica e gramatical.
- Revisão de concordância verbal e nominal.
- Revisão de regência verbal e nominal.
- Correção de pontuação e acentuação.
- Análise de coesão e coerência textual.
- Explicação didática das correções.
- Identificação de dificuldades recorrentes.
- Exercícios personalizados.
- Comparação entre versões de um texto.
- Preservação da voz e da identidade do autor.

## Modos de aprendizagem

| Modo | Finalidade |
| --- | --- |
| Correção | Revisão gramatical com intervenção mínima. |
| Aluno — orientação | Identificação de erros e pistas, sem entregar a solução. |
| Aluno — correção assistida | Avaliação das tentativas do estudante. |
| Aluno — correção direta | Correção acompanhada de explicações. |
| Aprender | Aulas de português, exemplos, diagramas e exercícios guiados. |
| Normalização documental | Diagnóstico de diagramação e formatação solicitada conforme perfil e requisitos aplicáveis. |
| Revisão editorial digital | Diagnóstico e correção autorizada de blogs, documentação e publicações digitais, preservando código e metadados. |

O Modo Aprender pode ser utilizado sem um texto para revisão. A versão 1.3.0 inclui aulas-modelo de crase e dos quatro porquês. Os recursos visuais e interativos dependem do ambiente de execução.

## Referências linguísticas

- [VOLP — Academia Brasileira de Letras](https://www.academia.org.br/nossa-lingua/busca-no-vocabulario).
- [Acordo Ortográfico — Decreto nº 6.583/2008](https://www.planalto.gov.br/ccivil_03/_ato2007-2010/2008/decreto/d6583.htm).
- [Manual de revisão da FUNAG](https://www.funag.gov.br/manual/index.php?title=Manual_de_Revis%C3%A3o_de_Textos_da_FUNAG).

Essas referências orientam o trabalho pedagógico; não implicam certificação institucional.

## Acessibilidade

A versão 1.4.0 oferece opções de apresentação e ritmo de aprendizagem, incluindo correção sem vermelho, perfis de contraste, modo monocromático, alternativas textuais para diagramas e exercícios em etapas. Consulte a [política de acessibilidade](docs/ACCESSIBILITY.md).

## Qualidade e homologação

A versão 1.6.3 consolida a validação documental e editorial, a preservação de regiões técnicas protegidas e a avaliação de acessibilidade baseada em evidências. A suíte privada contém 190 especificações de regressão. A integridade do pacote, a versão instalada e a unicidade dos identificadores foram verificadas; a homologação comportamental permanece pendente. Consulte o [plano público de qualidade](docs/QUALITY.md) e o [histórico de versões](CHANGELOG.md).

## Identidade visual

Consulte o [guia de identidade visual](docs/BRAND_GUIDE.md).

## Formatos suportados

| Formato | Descrição |
| --- | --- |
| Texto | Conteúdo enviado diretamente na conversa. |
| Markdown e MDX | Artigos, documentação e anotações; preservação de componentes e metadados. |
| HTML, LaTeX e ODT | Diagnóstico e normalização quando houver suporte no ambiente. |
| PDF | Livros, artigos e documentos. |
| Word | Documentos editáveis. |
| TXT | Arquivos de texto simples. |

O suporte à leitura e à exportação depende das ferramentas disponíveis no ambiente de execução.

## O que o Lápis Vermelho não faz

- Criar textos do zero em nome do usuário.
- Atuar como coautor de pessoas ou de outras IAs.
- Inferir autoria por estilo de escrita ou utilizar detectores de IA.
- Inventar argumentos ou opiniões.
- Acrescentar informações ao conteúdo original.
- Alterar o posicionamento do autor.
- Eliminar regionalismos ou escolhas estilísticas legítimas.
- Transformar toda escrita informal em linguagem acadêmica.

## Exemplo

**Texto original:**

> Hoje existe diversas ferramentas que nos ajuda a escrever melhor.

**Texto corrigido:**

> Hoje existem diversas ferramentas que nos ajudam a escrever melhor.

**Explicação:**

O verbo *existir* deve concordar com o sujeito plural "diversas ferramentas". Da mesma forma, o verbo *ajudar* tem como sujeito o pronome relativo "que", cujo antecedente é "diversas ferramentas", por isso deve ser flexionado no plural.

## Utilização

A versão 1.6.4 declara compatibilidade da skill com os ambientes de chat, Codex e Work e orienta a resposta direta na conversa para tarefas de texto que não exigem ferramentas externas. A configuração foi validada no pacote instalado; a disponibilidade efetiva em cada interface ainda precisa ser testada. Recursos documentais e integrações dependem das capacidades do ambiente.

Selecione o plugin Lápis Vermelho no ambiente compatível, envie seu texto ou documento e solicite a correção.

Exemplo de solicitação:

> Corrija meu texto, explique meus erros e preserve minha maneira de escrever.

## Disponibilidade

Este repositório reúne a apresentação pública e a documentação do projeto. A implementação e as instruções internas do plugin ainda não foram disponibilizadas. O acesso ao plugin no ChatGPT depende de sua disponibilidade e das permissões de acesso.

## Suporte e políticas

- [Suporte](SUPPORT.md)
- [Política de privacidade](PRIVACY.md)
- [Termos de uso](TERMS.md)

## Contribuições

Contribuições são bem-vindas, principalmente nas áreas de gramática, metodologia de ensino, revisão textual, acessibilidade e testes de preservação da autoria.

## Licença

Distribuído sob a licença MIT.
