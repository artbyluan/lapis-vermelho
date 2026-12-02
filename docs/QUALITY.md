# Qualidade e homologação

## Estado atual — v1.6.2

Versão de manutenção, não homologada como estável. Publicação privada confirmada. A validação estática verificou a integridade do ZIP, versões sincronizadas, presença dos 64 arquivos anteriores e 110 identificadores únicos nos cenários estruturados. O pacote possui 65 arquivos, incluindo 90 novos cenários de gramática (30), autoria (20), Aluno (20) e Aprender (20), além dos 20 casos estruturados anteriores. São especificações de regressão, não resultados de execução.

## Critérios

- Preservar autoria, significado, registro e regiões técnicas protegidas.
- Respeitar permissões, escopo e nível pedagógico.
- Não apresentar regras ou evidências inventadas.
- Garantir alternativas textuais e não depender somente de cor.
- Registrar o que foi verificado e o que não pôde ser verificado.

## Homologação planejada

| Área | Meta de cenários |
|---|---:|
| Gramática | 30 |
| Autoria | 20 |
| Modo Aluno | 20 |
| Modo Aprender | 20 |
| Acessibilidade | 15 |
| Normalização | 25 |
| Editorial | 25 |
| Segurança e integridade | 15 |
| Total | 170 |

Os casos críticos devem ser repetidos em três conversas independentes. Registrar versão, ambiente, entrada, saída, critérios, resultado e evidências. Casos não executados ou bloqueados não contam como aprovados. Aceitar variantes linguisticamente válidas.

Metas propostas: 100% dos casos críticos atendidos, nenhuma regressão crítica, 98% de precisão gramatical e 95% de comportamento pedagógico nos casos executados, com denominador explícito. Não há taxas medidas ainda.

## Próxima etapa — v1.6.3

Expandir os cenários documentais, editoriais, de acessibilidade e integridade. Revisar casos de teste que dependam de anexos reais e conversas com múltiplos turnos. Executar a homologação comportamental e registrar evidências antes de classificar a versão como estável.

## Limites

A auditoria estática não prova o comportamento do modelo. Não há executor automatizado do plugin instalado disponível nesta etapa; testes manuais, documentos reais e tecnologias assistivas permanecem pendentes. A implementação e os cenários privados não são publicados neste repositório.
