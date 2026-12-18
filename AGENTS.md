# Engenharia orientada a resultados

Ao trabalhar neste repositório, deixe uma evidência verificável do efeito de cada mudança relevante. Respeite a linguagem, os comandos e a estrutura existentes. Para documentação e ajustes sem efeito operacional, valide diretamente o que mudou. Evite criar infraestrutura de benchmark sem necessidade.

## Antes de modificar o comportamento

1. Identifique quem usa a entrega, qual decisão ou tarefa ela melhora e o que pode regredir.
2. Defina um indicador principal, uma proteção contra regressão e o critério de aceitação. Especifique unidade, população, denominador, exclusões e direção desejada. Diferencie metas de resultados.
3. Registre o commit inicial e alterações locais. Execute os testes existentes e meça o cenário antes da mudança. Se faltar um avaliador, isole-o da aplicação e rode a mesma versão nas duas revisões. Para uma funcionalidade nova, reporte o valor absoluto ou a condição antes inexistente.
4. Use entradas públicas ou sintéticas e ambientes descartáveis. Preserve o trabalho local. Não publique dados de clientes, credenciais, prompts confidenciais ou logs brutos sensíveis.

## Medição e comparação

- Repita o cenário com as mesmas entradas, ambiente, versões, configuração, carga e política de cache. Documente tamanho da amostra, aquecimento, repetições, falhas e variabilidade. Se algo mudar, qualifique a comparação.
- Diferencie saída gerada, resultado correto e impacto no negócio. Não converta testes, linhas de código ou volume em economia, produtividade ou impacto sem medição direta.
- Para taxas, mostre contagens e denominador. Compare percentuais em pontos percentuais. Para variação relativa, informe a base e evite divisão por zero. Registre regressões e resultados inconclusivos.
- Em dados, confira contagens por camada, completude, duplicatas, idempotência e recuperação quando aplicáveis. Em streaming, diferencie velocidade de replay, vazão sustentada e atraso ponta a ponta.
- Em IA, separe desenvolvimento e avaliação reservada. Congele dados, referências e regras de pontuação antes do ajuste. Separe casos sintéticos, mocks e provedor real. Inclua recusas indevidas, erros e tentativas extras. Reporte modelo, tokens e custo estimado apenas com uso e preços conhecidos.
- Em APIs, descreva carga, concorrência, taxa de erros, p50 e p95 quando a amostra permitir. Verifique permissões e efeitos persistidos. Em interfaces, teste o fluxo do usuário e a correção dos cálculos.
- Mantenha verificações determinísticas no CI, sem segredos ou chamadas pagas. Deixe benchmarks de rede e carga sob execução explícita. Não introduza limites de tempo instáveis no CI.

## Evidência para entrega

Use o relatório existente ou, se necessário, um arquivo em reports/. Registre a revisão do código avaliado, versão ou hash das entradas, ambiente, comando reproduzível, valores antes e depois, unidade, erros, limitações e caminho para a evidência. Vincule resultados estáveis no README. Para uma correção pontual, um teste que falhava antes e passa depois pode bastar.

No resumo da entrega, inclua uma frase curta em português que possa ser usada no currículo. Descreva contribuição pessoal, problema, tecnologia relevante, resultado e contexto da medição. Aponte a evidência. Se o impacto ainda for desconhecido, descreva a capacidade entregue e a medição pendente. Não atribua resultados coletivos a uma pessoa. Nunca invente números nem apresente uma simulação local como resultado de produção.
