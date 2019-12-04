# XX/XX/2019
* Classe e gênero passarão a ser fixos como opções
* O label Lema passa a ser lido como **Palavra**
* O campo Acepção será transferido para o formulário de **equivalências**, sendo um valor que organiza a apresentação dos resultados na busca
* O preenchimento da Referência no formulário de equivalências é opcional
* Os exemplos de uso da conjugação são separados por tempo verbal (organizar melhor a apresentação)

# XX/XX/2019
* Conferir erro na carga do idioma no formulário de Palavras: As entradas em inglês surgem com o idioma Espanhol
* Rubrica passará a ser lido como **Keyword** (palavra-chave; palavra guia). O campo deve ser texto corrido
* Adicionar gênero _Sem gênero_
## Conjugações
Para auxiliar na busca e possível implementação de PLN, preparar cadastro de entradas aqui para reconhecer algum nível de expressão regular.
* Ignorar a pessoa verbal, caso ela fora cadastrada, ou seja, somente considerar o verbo em questão
* O verbo será utilizado na busca de palavras
* A presença de pessoa só é detectada com o uso de espaços na entrada
* O campo de construções servem para a busca, mas devem ser apresentadas somente quando a palavra em questão for a estrangeira
* Criar campos específicos para cada tempo verbal, para cada língua. Separar em duas tabelas, talvez

# XX/XX/2019
* Retornar mensagem de erro avisando que um dado registro já existe
* Remover exemplos de equivalência
* Quando o usuário salva e continua criando a partir do formulário recém limpo, ele reutiliza o último id, sobrescrevendo o último criado no banco
## Palavras
* Fazer a primeira proposta de apresentação, baseado no formato Oxford
## Fraseologia
Basicamente, são as expressões populares e frases "prontas". Exemplo: _O casamento vai acabar em divórcio_ não pode ser traduzida literalmente, existe uma tradução especial neste caso.
* Vínculo 1:1
* Incluir notas culturais, notas gramaticais, exemplo e exemplo traduzido.
* A ideia é guardar expressões verbais
**Categorias**: Uso comum e expressão idiomática (aguardar outras definições)

# 21/05/2019
* Confirmadas as categorias de **Fraseologia** : Uso comum e expressão idiomática