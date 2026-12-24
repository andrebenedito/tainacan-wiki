# Coleções arquivísticas

Esta página é para quem descreve fundos e coleções de documentos em arquivos, centros de memória e museus. Ela parte da descrição arquivística e mostra como representá-la no Tainacan.

As referências são a [NOBRADE](https://www.gov.br/conarq/pt-br/centrais-de-conteudo/publicacoes/nobrade.pdf), a Norma Brasileira de Descrição Arquivística, publicada pelo Conselho Nacional de Arquivos (Conarq), e a [Resolução Normativa Ibram nº 6/2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021), que define os 16 elementos de descrição dos bens de caráter arquivístico no INBCM.

## Do seu vocabulário para o Tainacan

| No seu dia a dia | No Tainacan |
| --- | --- |
| Fundo ou coleção | [“Coleção”](/pt-br/collections.md), ou “item” que descreve o conjunto |
| Dossiê, processo, item documental | [“Item”](/pt-br/items.md) |
| Elemento de descrição | [“Metadado”](/pt-br/metadata.md) |
| Área da NOBRADE, como identificação ou contextualização | [“Seção de Metadados”](/pt-br/metadata-sections.md) |
| Quadro de arranjo | [“Taxonomia”](/pt-br/taxonomies.md) com hierarquia |
| Ponto de acesso | “Metadado” do tipo Taxonomia, com um [filtro](/pt-br/filters.md) |
| Representante digital | “Documento” do item; as demais páginas ou arquivos entram em “Anexos” |

> No Tainacan, “coleção” é qualquer conjunto de itens com a mesma ficha. Ela pode guardar um fundo, uma coleção no sentido arquivístico ou vários fundos juntos.

## Como representar a hierarquia

A NOBRADE considera seis níveis principais: acervo da entidade custodiadora (0), fundo ou coleção (1), seção (2), série (3), dossiê ou processo (4) e item documental (5). O Tainacan não impõe essa estrutura, então é você quem a monta. Uma forma simples:

1. Crie uma _“taxonomia”_ chamada, por exemplo, “Quadro de arranjo”, com **“Permitir hierarquia de termos”** marcado;
2. Cadastre o fundo como termo principal, as seções abaixo dele e as séries abaixo das seções;
3. Na descrição de cada termo, resuma o conteúdo daquela parte do fundo;
4. Na _“coleção”_, crie um metadado do tipo Taxonomia ligado a esse quadro;
5. Descreva cada dossiê ou item documental como um _“item”_ e escolha a série a que ele pertence.

Assim, quem abre uma seção encontra também os documentos das séries abaixo dela. Se você precisa descrever cada nível com a ficha completa, crie um _“item”_ para cada unidade de descrição e ligue-o à unidade superior com um metadado do tipo Relacionamento.

## Os elementos de descrição

Ao criar uma _“coleção”_, escolha **“De um mapeador de metadados”** e depois **“INBCM: Arquivístico”**. Ela nasce com estes elementos:

| Elemento | No INBCM | Sugestão no Tainacan |
| --- | --- | --- |
| Código de referência | Obrigatório | “Obrigatório” e “Valor único entre os itens” |
| Título | Obrigatório | É o Título do item |
| Data | Obrigatório | Texto simples, para aceitar datas-limite |
| Nível de descrição | Obrigatório | Seleção ou Taxonomia |
| Dimensão e suporte | Obrigatório | Texto simples; o gênero documental pode ser uma Taxonomia à parte |
| Nome do produtor | Obrigatório | Taxonomia, ou Relacionamento com uma coleção de produtores |
| História administrativa / Biografia | Facultativo | Texto longo |
| História arquivística | Facultativo | Texto longo |
| Procedência | Facultativo | Texto longo |
| Âmbito e conteúdo | Facultativo | Texto longo |
| Sistema de arranjo | Facultativo | Texto longo |
| Condições de reprodução | Obrigatório | Texto longo |
| Existência e localização dos originais | Facultativo | Texto longo |
| Notas sobre conservação | Facultativo | Texto longo |
| Pontos de acesso e indexação de assuntos | Facultativo | Taxonomia, com “Permitir valores múltiplos” |
| Mídias relacionadas | Facultativo | “Anexos” do item |

!> **Antes de preencher:** o mapeador cria os metadados como **Texto simples**, e o tipo não pode ser trocado depois. Para usar outro tipo, crie um metadado novo, ligue-o ao elemento na aba **“Mapeamento”** da tela de Metadados e exclua o de texto.

A NOBRADE tem 28 elementos, sete deles obrigatórios. Um dos obrigatórios não está na lista do INBCM: as **condições de acesso**, exigidas nos níveis 0 e 1. Se você segue a NOBRADE, acrescente esse metadado.

## No dia a dia

- **Descrever um lote já listado em planilha:** use o [importador CSV](/pt-br/importers.md), com uma linha por unidade de descrição.
- **Evitar repetição:** a NOBRADE recomenda não repetir nos níveis inferiores o que já foi dito nos superiores. Deixe a história do produtor no fundo, e não em cada documento.
- **Controlar o acesso:** um _“item”_ “Privado” só aparece para a equipe com permissão. Para esconder apenas um dado, mude o “Status” do _“metadado”_.
- **Tornar os PDFs pesquisáveis:** veja como [buscar no conteúdo dos documentos](/pt-br/indexing-pdf.md).
- **Compartilhar as descrições:** o Tainacan entrega registros em Dublin Core por [OAI-PMH](/pt-br/oai-pmh.md). Para o [Diretório Brasil de Arquivos (Dibrarq)](https://www.gov.br/conarq/pt-br/centrais-de-conteudo/publicacoes/Dibrarq_manual_FINAL_19082214h22.pdf), que recebe um CSV no padrão do AtoM, exporte a coleção e ajuste os cabeçalhos conforme o manual.

## Quem já usa

O site oficial do Tainacan reúne casos de uso por tipo de acervo. Veja os da categoria [Arquivístico](https://tainacan.org/tipo-de-acervo-no-tainacan/arquivistico/ ":ignore") ou [todos os casos de uso](https://tainacan.org/casos-de-uso/ ":ignore").

## Vocabulários prontos para baixar

| Vocabulário | O que traz | Fonte |
| --- | --- | --- |
| <a href="pt-br/_assets/vocabularios/genero-documental.csv" download>Gênero documental</a> | 9 gêneros, de Bibliográfico a Tridimensional | [Resolução Normativa Ibram nº 6/2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021), art. 7º, § 3º |

**Licença:** a resolução é um ato oficial, que não tem proteção de direito autoral ([Lei nº 9.610/1998](https://www.planalto.gov.br/ccivil_03/leis/l9610.htm), art. 8º). Ao publicar, cite a fonte.

### Como subir um vocabulário no Tainacan

1. Baixe o arquivo. Se quiser adaptá-lo, abra-o num editor de planilhas e salve de novo como “.csv”, sem linhas em branco;
2. No painel do Tainacan, abra **Importadores** e escolha **“Vocabulário CSV”**;
3. Em **“Delimitador CSV”**, deixe a vírgula. Em **“Taxonomia destino:”**, escolha **“Criar uma nova taxonomia”** e dê um nome a ela;
4. Selecione o arquivo e clique em **“Executar”**. O andamento aparece em **Processos**;
5. Na sua _“coleção”_, crie um _“metadado”_ do tipo **Taxonomia** e escolha a _“taxonomia”_ que acabou de criar.

O passo a passo com imagens está em [Importar CSV de vocabulários](/pt-br/importers.md). Importe cada arquivo uma vez só: uma _“taxonomia”_ pode ser usada por várias _“coleções”_.

### Outros vocabulários, para consultar na fonte

A NOBRADE está num site com licença que não permite distribuir adaptações, por isso não a oferecemos como arquivo. Ela traz listas úteis:

- **Níveis de descrição:** elemento 1.4;
- **Espécies e tipos por gênero documental**, como mapas, cartazes e microfichas: item 1.5.5;
- **Suportes**, como papel, vidro e acetato: item 1.5.9.

Para cadastrar uma dessas listas, abra a _“taxonomia”_ e use **“Múltiplos termos”**.

## Fontes

- Conselho Nacional de Arquivos. [NOBRADE: Norma Brasileira de Descrição Arquivística](https://www.gov.br/conarq/pt-br/centrais-de-conteudo/publicacoes/nobrade.pdf). Rio de Janeiro: Arquivo Nacional, 2006.
- Instituto Brasileiro de Museus. [Resolução Normativa Ibram nº 6, de 31 de agosto de 2021](https://www.gov.br/museus/pt-br/assuntos/legislacao-e-normas/outros-instrumentos-normativos/resolucao-normativa-ibram-no-6-de-31-de-agosto-de-2021).
- Arquivo Nacional. [Diretório Brasil de Arquivos (Dibrarq): manual de procedimentos](https://www.gov.br/conarq/pt-br/centrais-de-conteudo/publicacoes/Dibrarq_manual_FINAL_19082214h22.pdf). Rio de Janeiro, 2022.

Outros guias por tipo de acervo: [Coleções biológicas](/pt-br/colecoes-biologicas.md), [Coleções museológicas](/pt-br/colecoes-museologicas.md), [Coleções artísticas](/pt-br/colecoes-artisticas.md).
