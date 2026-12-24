# Coleções museológicas

Esta página é para quem trabalha com documentação de acervo em museus. Ela parte da ficha de catalogação e mostra onde cada campo entra no Tainacan.

A referência aqui é a [Resolução Normativa Ibram nº 6/2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021), que define os 15 elementos de descrição dos bens de caráter museológico no Inventário Nacional dos Bens Culturais Musealizados (INBCM). O Tainacan já traz esses elementos prontos.

## Do seu vocabulário para o Tainacan

| No seu dia a dia | No Tainacan |
| --- | --- |
| Coleção ou acervo | [“Coleção”](/pt-br/collections.md) |
| Objeto, peça, bem cultural | [“Item”](/pt-br/items.md) |
| Ficha de catalogação | Conjunto de [“metadados”](/pt-br/metadata.md) da coleção |
| Partes da ficha, como identificação e conservação | [“Seções de Metadados”](/pt-br/metadata-sections.md) |
| Fotografia do objeto | “Documento” do item; as demais fotos entram em “Anexos” |
| Tesauro, lista controlada | [“Taxonomia”](/pt-br/taxonomies.md) |
| Campo de uso interno, como a localização na reserva técnica | “Metadado” com “Status” “Privado” |

## Comece pela ficha do INBCM

Ao criar uma _“coleção”_, escolha **“De um mapeador de metadados”** e depois **“INBCM: Museológico”**. A coleção nasce com os elementos da resolução:

| Elemento | No INBCM | Sugestão no Tainacan |
| --- | --- | --- |
| Nº de Registro | Obrigatório | “Obrigatório” e “Valor único entre os itens” |
| Outros Números | Facultativo | “Permitir valores múltiplos” |
| Situação | Obrigatório | Taxonomia, com o vocabulário abaixo |
| Denominação | Obrigatório | Taxonomia, para manter a mesma grafia |
| Título | Facultativo | É o Título do item |
| Autor | Obrigatório | Taxonomia, ou Relacionamento com uma coleção de autores |
| Classificação | Facultativo | Taxonomia com hierarquia, com o vocabulário abaixo |
| Resumo Descritivo | Obrigatório | Texto longo |
| Dimensões | Obrigatório | Texto simples, ou Composto com altura, largura, profundidade e peso |
| Material/Técnica | Obrigatório | Taxonomia, com “Permitir valores múltiplos” |
| Estado de Conservação | Obrigatório | Taxonomia, com o vocabulário abaixo |
| Local de Produção | Facultativo | Taxonomia com hierarquia, do país para a cidade |
| Data de Produção | Facultativo | Texto simples, porque muitas datas são aproximadas |
| Condições de Reprodução | Obrigatório | Texto longo |
| Mídias Relacionadas | Facultativo | “Anexos” do item |

!> **Antes de preencher:** o mapeador cria os metadados como **Texto simples**, e o tipo não pode ser trocado depois. Para usar um vocabulário em Situação, por exemplo, crie outro metadado do tipo Taxonomia, ligue-o a “Situação” na aba **“Mapeamento”** da tela de Metadados e exclua o de texto.

A ficha do museu costuma ter mais campos. O livro do Ibram [Subsídios para elaboração e gestão de documentação museológica](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf) descreve outros, entre eles localização, forma e data de aquisição, procedência, histórico, exposições e restauro. Crie-os na mesma coleção e agrupe-os em seções.

## No dia a dia

- **Registrar um objeto que chegou:** crie um _“item”_ e salve como rascunho enquanto a ficha não estiver completa.
- **Passar as fichas antigas para o Tainacan:** monte uma planilha com uma linha por objeto e use o [importador CSV](/pt-br/importers.md).
- **Fazer o inventário anual:** use as [Ações em Massa](/pt-br/bulk-actions.md) para atualizar a Situação de vários objetos de uma vez.
- **Achar o que precisa de cuidado:** crie [filtros](/pt-br/filters.md) por estado de conservação e por danos.
- **Acompanhar quem alterou uma ficha:** consulte as [Atividades](/pt-br/activities.md).
- **Mostrar ao público só o que pode ser mostrado:** deixe como “Privado” os metadados de uso interno, como localização e valor de seguro.

## Quem já usa

O site oficial do Tainacan reúne casos de uso por tipo de acervo. Veja os da categoria [Museológico](https://tainacan.org/tipo-de-acervo-no-tainacan/museologico/ ":ignore") ou [todos os casos de uso](https://tainacan.org/casos-de-uso/ ":ignore").

## Vocabulários prontos para baixar

| Vocabulário | O que traz | Fonte |
| --- | --- | --- |
| <a href="pt-br/_assets/vocabularios/classes-de-objetos.csv" download>Classes de objetos</a> | 16 classes, com definição resumida, e 76 subclasses | [Ferrez, 2016](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf), p. 10 a 13 e Plano Geral |
| <a href="pt-br/_assets/vocabularios/forma-de-aquisicao.csv" download>Forma de aquisição</a> | 11 termos em 2 níveis, com definições | [Ibram, 2025](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf), p. 36 e 37 |
| <a href="pt-br/_assets/vocabularios/estado-de-conservacao.csv" download>Estado de conservação</a> | Bom, Regular e Ruim | [Ibram, 2025](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf), p. 56 |
| <a href="pt-br/_assets/vocabularios/danos.csv" download>Danos</a> | 24 termos para laudos de conservação | [Ibram, 2025](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf), p. 85 |
| <a href="pt-br/_assets/vocabularios/situacao-inbcm.csv" download>Situação</a> | Localizado, Não localizado e Excluído | [Resolução Normativa Ibram nº 6/2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021), art. 7º |

O livro do Ibram deixa para cada museu definir o que é bom, regular e ruim. Escreva essa definição na descrição de cada termo. A lista de danos também não é exaustiva e pode ser alterada.

**Licença:** o livro do Ibram permite reproduzir qualquer parte, desde que citada a fonte. A resolução é um ato oficial, que não tem proteção de direito autoral ([Lei nº 9.610/1998](https://www.planalto.gov.br/ccivil_03/leis/l9610.htm), art. 8º). Ao publicar, cite a fonte.

**Licença do tesauro:** a reprodução parcial é permitida, desde que citada a fonte. Por isso o arquivo traz só uma parte da obra. Os demais termos estão no [tesauro completo](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf).

### Como subir um vocabulário no Tainacan

1. Baixe o arquivo. Se quiser adaptá-lo, abra-o num editor de planilhas e salve de novo como “.csv”, sem linhas em branco;
2. No painel do Tainacan, abra **Importadores** e escolha **“Vocabulário CSV”**;
3. Em **“Delimitador CSV”**, deixe a vírgula. Em **“Taxonomia destino:”**, escolha **“Criar uma nova taxonomia”** e dê um nome a ela;
4. Selecione o arquivo e clique em **“Executar”**. O andamento aparece em **Processos**;
5. Na sua _“coleção”_, crie um _“metadado”_ do tipo **Taxonomia** e escolha a _“taxonomia”_ que acabou de criar.

O passo a passo com imagens está em [Importar CSV de vocabulários](/pt-br/importers.md). Importe cada arquivo uma vez só: uma _“taxonomia”_ pode ser usada por várias _“coleções”_.

### Outros vocabulários, para consultar na fonte

- [Tesauro de Objetos do Patrimônio Cultural nos Museus Brasileiros](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf), de Helena Dodd Ferrez (2016), para os termos de Denominação;
- [Tesauro de Folclore e Cultura Popular Brasileira](http://www.cnfcp.gov.br/tesauro);
- [Nomenclature for Museum Cataloging](https://page.nomenclature.info/index.app), em inglês e francês.

O livro do Ibram observa que o tesauro de Ferrez não atende bem a todos os acervos, como os etnográficos e os de arte contemporânea.

## Fontes

- Instituto Brasileiro de Museus. [Resolução Normativa Ibram nº 6, de 31 de agosto de 2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021).
- Instituto Brasileiro de Museus. [Subsídios para elaboração e gestão de documentação museológica](https://www.gov.br/museus/pt-br/centrais-de-conteudo/publicacoes-acessiveis/livro-digital-acessibilidade-subsidios-documentacao-museologica.pdf). Brasília: Ibram, 2025.
- Ferrez, Helena Dodd. [Tesauro de Objetos do Patrimônio Cultural nos Museus Brasileiros](https://cultura.rs.gov.br/upload/arquivos/carga20190600/17110012-tesauro-de-objetos-do-patrimonio-cultural-dos-museus-brasileiros.pdf). 2016.

Outros guias por tipo de acervo: [Coleções biológicas](/pt-br/colecoes-biologicas.md), [Coleções artísticas](/pt-br/colecoes-artisticas.md), [Coleções arquivísticas](/pt-br/colecoes-arquivisticas.md).
