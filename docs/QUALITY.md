# Qualidade e homologação

## Estado atual — v1.6.1

Versão de manutenção, não homologada como estável. A publicação no ambiente privado do ChatGPT foi confirmada. A validação estática do pacote confirmou versões sincronizadas, integridade ZIP, preservação dos arquivos não alterados, referências de QA e identificadores únicos. O pacote privado possui 64 arquivos, 45 cenários legados identificados e 20 novos cenários de precedência e regressão. Os cenários são especificações, não resultados de execução.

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

## Limites

A auditoria estática não prova o comportamento do modelo. Não há executor automatizado do plugin instalado disponível nesta etapa; testes manuais, documentos reais e tecnologias assistivas permanecem pendentes. A implementação e os cenários privados não são publicados neste repositório.
