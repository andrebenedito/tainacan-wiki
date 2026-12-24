# Coleções biológicas

Esta página é para quem cuida de um herbário, de uma coleção zoológica, de fungos ou de fósseis, ou de um conjunto de registros de campo. Ela parte das palavras que você já usa e mostra onde cada uma entra no Tainacan.

O padrão de referência aqui é o [Darwin Core](https://dwc.tdwg.org/terms/), mantido pelo TDWG para compartilhar informações sobre a diversidade biológica. O Tainacan não traz o Darwin Core pronto: você cria os _“metadados”_ da _“coleção”_ seguindo os termos dele.

## Do seu vocabulário para o Tainacan

| No seu dia a dia | No Tainacan |
| --- | --- |
| Coleção, herbário | [“Coleção”](/pt-br/collections.md) |
| Espécime, exsicata, lote, registro de observação | [“Item”](/pt-br/items.md) |
| Campo da etiqueta ou da ficha | [“Metadado”](/pt-br/metadata.md) |
| Foto do espécime ou imagem da exsicata | “Documento” do item; as demais fotos entram em “Anexos” |
| Lista de famílias, gêneros e espécies | [“Taxonomia”](/pt-br/taxonomies.md) com hierarquia |
| Ponto de coleta | “Metadado” do tipo GeoCoordenada |

!> **Atenção à palavra “taxonomia”.** No Tainacan, ela quer dizer qualquer vocabulário controlado, como uma lista de métodos ou de estados. A classificação dos seres vivos é só um dos usos possíveis.

## Os metadados da coleção

Comece por estes e acrescente o que a sua coleção precisar. O nome do metadado pode ficar em português. O endereço do termo do Darwin Core, como `http://rs.tdwg.org/dwc/terms/catalogNumber`, vai no campo **“URI Semântica”**, em “Opções avançadas do metadado”.

| Informação | Termo do Darwin Core | Tipo de metadado sugerido |
| --- | --- | --- |
| Número de tombo ou de catálogo | `catalogNumber` | Texto simples, com “Valor único entre os itens” |
| Tipo de registro | `basisOfRecord` | Taxonomia |
| Nome científico, com autoria | `scientificName` | Texto simples, ou o próprio Título do item |
| Família | `family` | Taxonomia |
| Quem coletou ou observou | `recordedBy` | Taxonomia, com “Permitir valores múltiplos” |
| Número do coletor | `recordNumber` | Texto simples |
| Data da coleta | `eventDate` | Data |
| Data como está na etiqueta | `verbatimEventDate` | Texto simples |
| País, estado e município | `country`, `stateProvince`, `municipality` | Taxonomia com hierarquia |
| Descrição do local | `locality` | Texto longo |
| Coordenadas | `decimalLatitude`, `decimalLongitude` | GeoCoordenada |
| Ambiente | `habitat` | Texto simples ou longo |
| Quem identificou e quando | `identifiedBy`, `dateIdentified` | Taxonomia e Data |
| Preparação e preservação | `preparations` | Taxonomia, com “Permitir valores múltiplos” |
| Tipo nomenclatural | `typeStatus` | Texto simples |

> O tipo de um metadado não pode ser trocado depois de criado. Vale decidir antes o que será Taxonomia e o que será texto.

O metadado do tipo Data pede dia, mês e ano. Se muitas etiquetas trazem só o ano ou “primavera de 1910”, guarde o que está escrito em `verbatimEventDate` e preencha a Data apenas quando ela for completa.

## No dia a dia

- **Tombar um espécime:** crie um _“item”_, envie a imagem como “Documento” e preencha os metadados. Para muitos de uma vez, use a planilha do [importador CSV](/pt-br/importers.md), com uma linha por espécime.
- **Atualizar uma identificação:** edite o _“item”_. As mudanças ficam registradas em [Atividades](/pt-br/activities.md). Se a mesma mudança vale para vários espécimes, use as [Ações em Massa](/pt-br/bulk-actions.md).
- **Ver os espécimes no mapa:** com um metadado GeoCoordenada, a coleção pode usar o [modo Mapa](/pt-br/view-modes.md).
- **Encontrar por família, coletor ou município:** crie [filtros](/pt-br/filters.md) para esses metadados. Numa _“taxonomia”_ com hierarquia, buscar a família traz também os itens dos termos abaixo dela.
- **Proteger a localidade de espécies ameaçadas:** deixe os metadados de localidade e coordenadas com o “Status” **“Privado”**. Eles continuam visíveis para a equipe com permissão.
- **Levar os dados para outro sistema:** use os [exportadores](/pt-br/exporters.md). O arquivo CSV sai com os nomes dos seus metadados. Para enviá-lo a uma rede de biodiversidade, troque os cabeçalhos pelos termos do Darwin Core.

## Quem já usa

O site oficial do Tainacan reúne casos de uso por tipo de acervo. Veja os da categoria [Biociência](https://tainacan.org/tipologia-do-acervo-no-tainacan/biociencia/ ":ignore"), a mais próxima das coleções biológicas, ou [todos os casos de uso](https://tainacan.org/casos-de-uso/ ":ignore").

## Vocabulários prontos para baixar

| Vocabulário | O que traz | Fonte |
| --- | --- | --- |
| <a href="pt-br/_assets/vocabularios/tipo-de-registro-darwin-core.csv" download>Tipo de registro</a> (`basisOfRecord`) | 7 valores, de `PreservedSpecimen` a `HumanObservation` | [Darwin Core](https://dwc.tdwg.org/terms/#dwc:basisOfRecord) |
| <a href="pt-br/_assets/vocabularios/meio-de-estabelecimento-darwin-core.csv" download>Meio de estabelecimento</a> (`establishmentMeans`) | 7 valores: nativo, introduzido e outros | [TDWG](http://rs.tdwg.org/dwc/doc/em/) |
| <a href="pt-br/_assets/vocabularios/grau-de-estabelecimento-darwin-core.csv" download>Grau de estabelecimento</a> (`degreeOfEstablishment`) | 11 valores, de cativo a invasor | [TDWG](http://rs.tdwg.org/dwc/doc/doe/) |

Os termos ficam em inglês porque é assim que o padrão os define para a troca de dados. Cada um traz a definição em português, seguida da original.

**Licença:** Darwin Core, de Biodiversity Information Standards (TDWG), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br). A tradução das definições foi feita para esta wiki e não é oficial. O arquivo de tipo de registro traz só os valores que se aplicam a espécimes e observações.

### Como subir um vocabulário no Tainacan

1. Baixe o arquivo. Se quiser adaptá-lo, abra-o num editor de planilhas e salve de novo como “.csv”, sem linhas em branco;
2. No painel do Tainacan, abra **Importadores** e escolha **“Vocabulário CSV”**;
3. Em **“Delimitador CSV”**, deixe a vírgula. Em **“Taxonomia destino:”**, escolha **“Criar uma nova taxonomia”** e dê um nome a ela;
4. Selecione o arquivo e clique em **“Executar”**. O andamento aparece em **Processos**;
5. Na sua _“coleção”_, crie um _“metadado”_ do tipo **Taxonomia** e escolha a _“taxonomia”_ que acabou de criar.

O passo a passo com imagens está em [Importar CSV de vocabulários](/pt-br/importers.md). Importe cada arquivo uma vez só: uma _“taxonomia”_ pode ser usada por várias _“coleções”_.

### Outros vocabulários, para consultar na fonte

- [Métodos de preservação do GBIF](https://rs.gbif.org/vocabulary/gbif/preservation_method.xml), com termos em português, como “Seco e prensado” e “Montado com alfinetes”;
- [Tipos nomenclaturais do GBIF](https://rs.gbif.org/vocabulary/gbif/type_status.xml), em inglês;
- [Flora e Funga do Brasil](https://reflora.jbrj.gov.br/), do Jardim Botânico do Rio de Janeiro, para conferir nomes de plantas, algas e fungos.

## Fontes

- Darwin Core Maintenance Group. [Darwin Core Quick Reference Guide](https://dwc.tdwg.org/terms/). Biodiversity Information Standards (TDWG).
- TDWG. [Establishment Means Controlled Vocabulary](http://rs.tdwg.org/dwc/doc/em/) e [Degree of Establishment Controlled Vocabulary](http://rs.tdwg.org/dwc/doc/doe/).

Outros guias por tipo de acervo: [Coleções museológicas](/pt-br/colecoes-museologicas.md), [Coleções artísticas](/pt-br/colecoes-artisticas.md), [Coleções arquivísticas](/pt-br/colecoes-arquivisticas.md).
