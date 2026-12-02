# Qualidade e homologação

## Estado atual — v1.6.4

Versão de manutenção, ainda não homologada como estável. Publicação privada confirmada. O pacote possui 67 arquivos, com os 66 caminhos anteriores preservados. A integridade do ZIP, a sintaxe JSON/YAML, a sincronização de versões e a preservação dos arquivos não modificados foram verificadas. Permanecem os 190 cenários estruturados da v1.6.3, sem resultados comportamentais registrados nesta versão.

### Verificação de compatibilidade

A política da skill declara CHAT, CODEX e HERMES e permite invocação implícita. A configuração instalada foi conferida após publicação. A seleção pelo chat convencional, o uso de texto simples sem Work e a disponibilidade de referências e ferramentas em cada ambiente ainda exigem testes reais. A configuração não garante exposição em todas as interfaces ou contas.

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
| Regressão transversal inicial | 20 |
| Total | 190 |

Os casos críticos devem ser repetidos em três conversas independentes. Registrar versão, ambiente, entrada, saída, critérios, resultado e evidências. Casos não executados ou bloqueados não contam como aprovados. Aceitar variantes linguisticamente válidas.

Metas propostas: 100% dos casos críticos atendidos, nenhuma regressão crítica, 98% de precisão gramatical e 95% de comportamento pedagógico nos casos executados, com denominador explícito. Não há taxas medidas ainda.

## Próxima etapa — homologação para v1.7.0

Preparar fixtures sintéticas para cenários documentais, registrar hashes e versões, executar cenários com o plugin instalado, incluindo três sessões independentes para casos críticos, e registrar resultados e evidências. Casos dependentes de anexos ou ferramentas ausentes devem ser marcados como bloqueados, nunca aprovados. A versão estável depende do atendimento aos critérios; não há data de aprovação definida.

## Limites

A auditoria estática não prova o comportamento do modelo. Não há executor automatizado do plugin instalado disponível nesta etapa; testes manuais, documentos reais e tecnologias assistivas permanecem pendentes. A implementação e os cenários privados não são publicados neste repositório.
