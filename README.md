Similaridade do Cosseno com TF-IDF e Visualização Geométrica

Aplicação web interativa desenvolvida para calcular e visualizar geometricamente a similaridade semântica entre duas frases utilizando vetorização TF-IDF e Similaridade do Cosseno convertida em graus (θ).

Acesse a aplicação online: (https://allanmp89.github.io/similaridade-cosseno-tfidf/)

Objetivo do Trabalho

Demonstrar na prática como textos em linguagem natural são transformados em vetores numéricos e comparados geometricamente no espaço vetorial. Ao inserir duas frases, o sistema calcula o peso estatístico de cada termo e exibe o ângulo formado entre os dois vetores (0° para frases idênticas até 90° para frases sem termos em comum).

Como o Algoritmo Funciona

Toda a lógica matemática e de processamento de texto foi implementada diretamente em JavaScript puro, sem dependências externas, dividida em quatro etapas:

1. Pré-processamento e Tokenização
* Conversão de todos os caracteres para letras minúsculas (`.toLowerCase()`).
* Normalização Unicode (`NFD`) para remoção de acentos e sinais diacríticos (ex.: "ação" e "Ação" tornam-se "acao").
* Remoção de pontuações e caracteres especiais.
* Filtragem opcional de stopwords da língua portuguesa (artigos, preposições e conectivos como "de", "o", "para", "que") para evitar falsos positivos de similaridade.

2. Cálculo dos Pesos TF-IDF
Cada termo t em uma frase d recebe um peso dado por `TF(t, d) × IDF(t)`:
* TF (Term Frequency): Frequência relativa do termo dentro da frase analisada.
* IDF (Inverse Document Frequency): Mede a raridade do termo utilizando um Corpus de Contexto configurável com suavização:

IDF(t) = ln((1 + N) / (1 + df(t))) + 1

Onde N é o total de documentos no corpus e df(t) é o número de documentos que contêm o termo t. O uso do corpus impede que palavras compartilhadas apenas entre as duas frases tenham seu peso zerado.

3. Similaridade do Cosseno e Conversão em Graus
Com os vetores A e B montados sobre o vocabulário unificado das duas frases, calcula-se o cosseno do ângulo entre eles:

cos(θ) = (A · B) / (‖A‖ × ‖B‖)

Em seguida, o valor de cos(θ) (entre 0 e 1) é convertido de radianos para graus:

θ = arccos(cos(θ)) × (180 / π)

4. Visualização e Auditoria
Projeção Vetorial (HTML5 Canvas): Representa o plano bidimensional formado pelos dois vetores, mantendo o Vetor A fixo na referência (0°) e rotacionando o Vetor B no ângulo θ calculado.

Tabela de Auditoria: Exibe termo a termo os valores de TF, IDF, pesos finais e a contribuição individual de cada palavra em comum para o produto escalar (A · B).

Estrutura do Repositório
index.html: Contém toda a interface responsiva, o motor de cálculo TF-IDF, o corpus de contexto e a renderização gráfica em Canvas.

README.md: Documentação técnica e explicação matemática do projeto.
