# Projeto de Mineração de Dados Educacionais

## Sobre o Projeto

Este projeto tem como objetivo desenvolver um modelo de mineração de dados educacionais capaz de reconhecer e transcrever a escrita humana, preservando suas características originais, incluindo erros de grafia e marcações textuais.

## Metodologia

### Objetivo Inicial
Treinar um modelo para:
- Reconhecer e transcrever escrita humana
- **Preservar erros e características únicas** da escrita original
- Manter marcas de grafia e inserções do autor

### Resultados Iniciais
- **Desempenho promissor** no conjunto de treinamento
- Médias positivas de detecção
- Taxa de acerto considerável considerando as limitações:
  - Treinamento realizado localmente
  - Limitação no número de imagens processadas pela capacidade computacional

## Testes com diferentes Datasets

Durante a fase de **validação cruzada**, foram realizados testes utilizando um **conjunto de dados completamente diferente** daquele empregado no treinamento inicial. Esta abordagem revelou limitações significativas no modelo atual:

## Limitações Identificadas

### 1. Dependência da Qualidade do Texto
- **Legibilidade influencia diretamente** a precisão das previsões
- Testes com imagens fora do padrão de treinamento revelaram:
  - Resultados mistos
  - Taxa de erro consideravelmente maior

### 2. Fator Vocabulário
- **Palavras de campos específicos** (não presentes no treinamento) apresentam:
  - Taxa de erro significativamente maior
  - Dificuldade de reconhecimento

### 3. Variação na Escrita
- **Grandes diferenças no estilo de escrita** afetam o desempenho
- Observado ao comparar redações de diferentes contextos
- Limitação na capacidade de generalização

## Possíveis Melhorias

### 1. Expansão do Treinamento
- **Aumentar o escopo de palavras** no conjunto de dados
- **Estender a duração do treinamento** para melhor performance

### 2. Diversificação dos Dados
- Incluir maior variedade de:
  - Estilos de escrita
  - Tipos de documentos
  - Contextos educacionais

## Conclusão

O modelo demonstrou **potencial promissor** para aplicações educacionais, porém requer:
- **Ampliação do conjunto de treinamento**
- **Otimização para diferentes contextos**
- **Melhoria na capacidade de generalização**

Apesar das limitações atuais, o projeto estabeleceu uma **base sólida** para desenvolvimento futuro de ferramentas de análise de escrita no contexto educacional.

