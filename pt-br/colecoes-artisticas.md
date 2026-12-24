# Coleções artísticas

Esta página é para quem cuida de pinturas, gravuras, esculturas, fotografias e outras obras, em museus, galerias, universidades ou acervos de artistas. Ela parte da ficha técnica da obra e mostra onde cada dado entra no Tainacan.

Os campos seguem duas publicações do Ibram: a [Resolução Normativa nº 6/2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021), que define os elementos do INBCM, e os [Subsídios para elaboração e gestão de documentação museológica](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf).

## Do seu vocabulário para o Tainacan

| No seu dia a dia | No Tainacan |
| --- | --- |
| Acervo, coleção | [“Coleção”](/pt-br/collections.md) |
| Obra | [“Item”](/pt-br/items.md) |
| Artista | Termo de uma “taxonomia”, ou “item” de uma coleção de artistas |
| Ficha técnica, legenda | [“Metadados”](/pt-br/metadata.md) da obra |
| Reprodução fotográfica da obra | “Documento” do item; detalhes e verso entram em “Anexos” |
| Técnica, material, suporte | [“Taxonomia”](/pt-br/taxonomies.md) |
| Exposição | “Item” de uma coleção de exposições, ligado à obra por Relacionamento |

## Os metadados da obra

| Informação | Tipo de metadado sugerido |
| --- | --- |
| Número de tombo ou registro | Texto simples, com “Valor único entre os itens” |
| Título | É o Título do item |
| Autoria | Relacionamento com a coleção de artistas, ou Taxonomia |
| Data de produção | Texto simples, porque muitas datas são aproximadas |
| Local de produção | Taxonomia com hierarquia, do país para a cidade |
| Tipo de obra | Taxonomia com hierarquia, com o vocabulário abaixo |
| Técnica | Taxonomia, com “Permitir valores múltiplos” |
| Material | Taxonomia, com “Permitir valores múltiplos” |
| Dimensões | Composto, com altura, largura e profundidade |
| Resumo descritivo | Texto longo |
| Procedência e histórico | Texto longo |
| Exposições | Relacionamento, com “Permitir valores múltiplos” |
| Forma e data de aquisição | Taxonomia e Data |
| Estado de conservação | Taxonomia |
| Condições de reprodução | Texto longo |

Se o acervo faz parte de um museu que envia dados ao INBCM, crie a coleção pelo mapeador **“INBCM: Museológico”**, como explica o guia de [coleções museológicas](/pt-br/colecoes-museologicas.md), e acrescente os campos que faltarem.

### Artista como termo ou como item?

- **Termo de uma taxonomia** é mais simples. O nome vira um link que reúne todas as obras dele, e a descrição do termo guarda uma biografia curta.
- **Item de uma coleção de artistas** vale a pena quando você quer uma página completa, com retrato, datas e locais. A obra aponta para o artista por um metadado do tipo [Relacionamento](/pt-br/metadata.md).

## No dia a dia

- **Cadastrar uma obra:** crie um _“item”_, envie a reprodução como “Documento” e preencha a ficha.
- **Publicar imagens com segurança:** ter a obra não dá o direito de reproduzi-la. Pela [Lei nº 9.610/1998](https://www.planalto.gov.br/ccivil_03/leis/l9610.htm), quem compra uma obra de arte plástica recebe o direito de expô-la, mas não o de reproduzi-la, salvo acordo em contrário (art. 77), e a autorização deve ser por escrito (art. 78). Em regra, os direitos patrimoniais duram setenta anos, contados de 1º de janeiro do ano seguinte à morte do autor (art. 41). Registre a situação de cada obra em Condições de reprodução.
- **Montar uma seleção para uma exposição:** crie um _“item”_ para a exposição e relacione as obras.
- **Deixar o público explorar o acervo:** crie [filtros](/pt-br/filters.md) por artista, técnica e local, e escolha os [modos de visualização](/pt-br/view-modes.md) que valorizam a imagem.
- **Guardar dados internos:** deixe como “Privado” os metadados de valor de seguro e de localização.

## Quem já usa

O site oficial do Tainacan reúne casos de uso por tipo de acervo. Veja os da categoria [Artístico](https://tainacan.org/tipologia-do-acervo-no-tainacan/artistico/ ":ignore") ou [todos os casos de uso](https://tainacan.org/casos-de-uso/ ":ignore").

## Vocabulários prontos para baixar

| Vocabulário | O que traz | Fonte |
| --- | --- | --- |
| <a href="pt-br/_assets/vocabularios/tipos-de-obra.csv" download>Tipos de obra</a> | 116 termos em até 5 níveis, partindo de desenho, escultura, pintura, estampa e fotografia | [Ferrez, 2016](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf), partes 6.2.4, 6.3.2 e 6.6.2 |
| <a href="pt-br/_assets/vocabularios/forma-de-aquisicao.csv" download>Forma de aquisição</a> | 11 termos em 2 níveis, com definições | [Ibram, 2025](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf), p. 36 e 37 |
| <a href="pt-br/_assets/vocabularios/estado-de-conservacao.csv" download>Estado de conservação</a> | Bom, Regular e Ruim | [Ibram, 2025](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf), p. 56 |
| <a href="pt-br/_assets/vocabularios/danos.csv" download>Danos</a> | 24 termos para laudos de conservação | [Ibram, 2025](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf), p. 85 |
| <a href="pt-br/_assets/vocabularios/situacao-inbcm.csv" download>Situação</a> | Localizado, Não localizado e Excluído | [Resolução Normativa Ibram nº 6/2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021), art. 7º |

Os quatro últimos são os mesmos arquivos do guia de coleções museológicas. Se já importou algum, use a mesma _“taxonomia”_.

**Licença:** o livro do Ibram permite reproduzir qualquer parte, desde que citada a fonte. A resolução é um ato oficial, que não tem proteção de direito autoral ([Lei nº 9.610/1998](https://www.planalto.gov.br/ccivil_03/leis/l9610.htm), art. 8º). Ao publicar, cite a fonte.

**Licença do tesauro:** a reprodução parcial é permitida, desde que citada a fonte. Por isso o arquivo traz só uma parte da obra. Os demais termos estão no [tesauro completo](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf).

### Como subir um vocabulário no Tainacan

1. Baixe o arquivo. Se quiser adaptá-lo, abra-o num editor de planilhas e salve de novo como “.csv”, sem linhas em branco;
2. No painel do Tainacan, abra **Importadores** e escolha **“Vocabulário CSV”**;
3. Em **“Delimitador CSV”**, deixe a vírgula. Em **“Taxonomia destino:”**, escolha **“Criar uma nova taxonomia”** e dê um nome a ela;
4. Selecione o arquivo e clique em **“Executar”**. O andamento aparece em **Processos**;
5. Na sua _“coleção”_, crie um _“metadado”_ do tipo **Taxonomia** e escolha a _“taxonomia”_ que acabou de criar.

O passo a passo com imagens está em [Importar CSV de vocabulários](/pt-br/importers.md). Importe cada arquivo uma vez só: uma _“taxonomia”_ pode ser usada por várias _“coleções”_.

### Técnicas e materiais

Não encontramos uma lista de técnicas e materiais em português do Brasil com licença que permita redistribuir. Monte a sua a partir das obras que você tem e confira os termos nestas fontes:

- [Tesauro de Objetos do Patrimônio Cultural nos Museus Brasileiros](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf), de Helena Dodd Ferrez (2016), na classe de objetos de atividades artísticas;
- [Art & Architecture Thesaurus (AAT)](https://www.getty.edu/research/tools/vocabularies/aat/), do Getty, com licença [ODC-By 1.0](https://opendatacommons.org/licenses/by/1-0/). O idioma principal é o inglês.

Para cadastrar vários termos de uma vez, abra a _“taxonomia”_ e use **“Múltiplos termos”**.

## Fontes

- Instituto Brasileiro de Museus. [Resolução Normativa Ibram nº 6, de 31 de agosto de 2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021).
- Instituto Brasileiro de Museus. [Subsídios para elaboração e gestão de documentação museológica](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf). Brasília: Ibram, 2025.
- Ferrez, Helena Dodd. [Tesauro de Objetos do Patrimônio Cultural nos Museus Brasileiros](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf). 2016.
- Brasil. [Lei nº 9.610, de 19 de fevereiro de 1998](https://www.planalto.gov.br/ccivil_03/leis/l9610.htm).
- Getty Research Institute. [Getty Vocabularies as Linked Open Data](https://getty.edu/research/tools/vocabularies/lod).

Outros guias por tipo de acervo: [Coleções biológicas](/pt-br/colecoes-biologicas.md), [Coleções museológicas](/pt-br/colecoes-museologicas.md), [Coleções arquivísticas](/pt-br/colecoes-arquivisticas.md).
