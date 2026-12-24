# Aparência do Admin

Desde o Tainacan `1.0.0`, Administradores ou usuários com a permissão `tnc_rep_edit_users` podem personalizar certos aspectos da Aparência do Admin do Tainacan de forma avançada *por função de usuário*. Isso significa principalmente ocultar elementos, controlar certas funcionalidades padrão (como a presença do menu Admin do WordPress) e cartões do painel.

![Captura de tela da edição da função Editor, aberta na aba Aparência do admin](_assets/images/admin-appearance-1.png)

Como explicado em nossa página [Funções e Permissões](pt-br/manage-user-roles.md), você pode editar uma Função de Usuário acessando, no menu do Tainacan, "Outros" > "Funções de usuário". Na lista de funções, escolha a função desejada para editá-la e abra a aba "Aparência do admin". As opções das abas "Repositório" e "Coleções" têm um controle mais rigoroso sobre o acesso e modificabilidade de certos dados do Tainacan, no entanto há certos casos onde você desejará ajustar as coisas de uma forma mais estética.

> [!NOTE]
> **Por exemplo**: um *Autor* pode não ter permissões para editar nenhuma Taxonomia, no entanto ele/ela pode ver as Taxonomias na interface do Admin. Porque eles são capazes de selecionar termos para metadados relacionados. O Tainacan cuida de desabilitar a funcionalidade de edição em si (por exemplo, *ocultando botões de edição*) mas não ocultará a página de Taxonomias do Administrador, porque o usuário tem permissão para ver Taxonomias lá, pelo menos aquelas que são públicas. *Este é o tipo de situação onde você pode querer ocultar esta opção de uma perspectiva de aparência: **para limpar a interface***.  

## Opções disponíveis

Aqui está uma visão geral do tipo de opções que você encontrará:

### Navegação

Opções relacionadas à navegação geral do plugin, como o menu lateral e o modo em tela cheia. Lembre-se de que algumas opções aqui podem sobrescrever umas às outras e que elas só valem depois que você clica em "Salvar alterações".

 - **Forçar o Tainacan a sempre sobrepor o menu e a barra lateral do admin do WordPress** - Isso significa que o usuário começará sempre com o layout "tela cheia" das páginas do plugin, como costumava ser nas versões anteriores à `1.0.0`.
 - **Esconder os caminhos de navegação** - Esconde a linha no topo da página que mostra onde você está (por exemplo, "Outros > Funções de usuário").
 - **Esconder o botão de atalho para o WordPress** - Isso prende o usuário na interface do plugin, tornando mais difícil voltar ao admin do WordPress. Pode ser útil se o usuário não tem o que fazer no restante da interface do WordPress.
 - **Esconder o botão de atalho para o site**
 - **Esconder o botão de alternar para modo tela cheia** - Isso apenas esconde o botão, mas não muda o modo escolhido no momento.
 - **Esconder o botão de recolher menu** - É o botão "Recolher menu", no canto inferior esquerdo, que encolhe o menu lateral.
 - **Esconder completamente o menu de navegação lateral** - Para casos muito restritos, em que você quer prender o usuário num fluxo de navegação baseado apenas nos caminhos de navegação e em links internos.
 - **Esconder o botão de início no menu lateral** - Esconde o link "Inicio", que leva à Página Inicial. Observe que o logo do Tainacan ainda leva para ela.
 - **Esconder o botão do menu "Repositório" no menu lateral** - Isso esconde apenas o agrupador "Repositório", levando seu conteúdo para o primeiro nível do menu. Para esconder esse conteúdo, desative cada botão, um por um.
 - **Esconder o botão de `algo` no submenu do repositório** - Remove o acesso a uma página do repositório (taxonomias, metadados, filtros, importadores, exportadores, atividades, permissões, processos ou relatórios).
 - **Esconder o botão do menu "Coleções" no menu lateral** - Diferente do "Repositório", isso também esconde o conteúdo interno, por causa da sua natureza dinâmica. Pode ser útil apenas nos raros casos em que o usuário cuida só da administração do repositório, e não do conteúdo principal, que geralmente está dentro das coleções.
 - **Esconder o botão da lista de coleções no submenu das coleções**
 - **Esconder o botão "Todos os itens" no submenu das coleções** - Esconde o acesso, no nível do repositório, a todos os itens de todas as coleções.
 - **Esconder o botão "Meus itens" no submenu das coleções** - Esconde a lista de itens do repositório filtrada para mostrar apenas os itens criados pelo usuário atual.
 - **Esconder o nome da coleção no submenu da coleção atual** - Quando uma coleção é selecionada, suas opções de menu aparecem abaixo do nome da coleção no menu lateral. Esta opção esconde esse nome.
 - **Esconder o botão "Todos os itens" no submenu da coleção atual** - Esconde o link padrão para a lista de itens da coleção. Se ele estiver escondido e "Meus itens" continuar visível, "Meus itens" passa a ser a página para onde o usuário volta depois de editar um item.
 - **Esconder o botão "Meus itens" no submenu da coleção atual** - Esconde a lista de itens da coleção filtrada para mostrar apenas os itens criados pelo usuário atual.
 - **Esconder o botão de configurações no submenu da coleção atual**
 - **Esconder o botão de `algo` no submenu da coleção atual** - Remove o acesso a uma página da coleção (metadados, filtros, exportadores, atividades, permissões ou relatórios).
 - **Esconder links externos do site para item, coleção, taxonomias e outras páginas públicas** - Remove os botões, geralmente no canto superior direito de páginas como a da coleção, da taxonomia ou do item, que levam para a versão pública dessa página no site.
 - **Esconder o botão "Outros" no menu lateral** - Isso remove apenas o agrupador "Outros", levando seu conteúdo para o primeiro nível do menu. Para esconder esse conteúdo, desative cada botão, um por um.
 - **Esconder o botão "Configurações" no menu lateral**
 - **Esconder o botão "Funções do usuário" no menu lateral**
 - **Esconder o botão "Diagnóstico do Sistema" no menu lateral**
 - **Esconder botão "Ferramentas de manutenção" no menu lateral**

### Página Inicial

Opções relacionadas à Página Inicial e seus cartões. Note que cada usuário pode ainda escolher esconder cartões que restarem na tela.

- **Desativar reordenação de cartões da página inicial**
- **Esconder cartão do repositório**
- **Esconder botão de `algo` no cartão de repositório** - Use para esconder links do cartão do repositório (taxonomias, metadados, filtros ou importadores).
- **Mostrar botão de `algo` no cartão de repositório** - Use para mostrar links que não aparecem por padrão no cartão do repositório (exportadores, processos, atividades, permissões ou relatórios).
- **Esconder cartão das coleções**
- **Esconder botão de `algo` no cartão de coleções** - Use para esconder links do cartão de coleções (lista de coleções, nova coleção, itens ou "Meus itens").
- **Esconder cartões de coleções**
- **Mostrar apenas coleções que o usuário pode editar itens** - Carrega apenas os cartões das coleções em que o usuário pode editar itens. Por padrão, aparece qualquer coleção que o usuário pode ver.
- **Mostrar apenas coleções de autoria do usuário** - Carrega apenas os cartões das coleções de que o usuário é autor.
- **Esconder botão de `algo` nos cartões de coleção** - Use para esconder links de cada cartão de coleção (itens, link externo, "Meus itens" ou metadados).
- **Mostrar botão de `algo` nos cartões de coleção** - Use para mostrar links que não aparecem por padrão em cada cartão de coleção (filtros, importadores, exportadores, atividades, permissões ou relatórios).
- **Esconder cartão de informações**
- **Esconder botão de `algo` no cartão de informações** - Use para esconder links do cartão de informações (fórum de usuários, Perguntas Frequentes, wiki ou código fonte).
- **Mostrar botão de vídeos no cartão de informações**
- **Esconder cartão de notícias**

### Lista de itens

Opções relacionadas às páginas do admin que exibem uma busca facetada com a lista de itens. Essas opções podem deixar a página mais limpa e esconder recursos que podem pesar no servidor, como as edições em massa.

- **Esconder título da página**
- **Esconder botão de ações em massa**
- **Esconder a seleção múltipla de itens**
- **Esconder a seleção individual de itens**
- **Esconder o botão "Ver como..."**
- **Esconder o botão seletor de modos de visualização**
- **Esconder o botão de metadados exibidos**
- **Esconder a busca avançada**
- **Esconder abas de status**
- **Esconder o total de itens nas abas de status**
- **Esconder o botão de inserção em massa no menu suspenso de criação**
- **Esconder o botão de importar no menu suspenso de criação**
- **Esconder o menu de contexto que aparece com o clique direito do mouse**
- **Esconder o botão de criar filtros**
- **Esconder o botão "Ir para a página"**
- **Esconder o botão "Itens por página"**

### Página de edição do item

Opções relacionadas ao formulário de edição de itens. Algumas destas opções podem ser alcançadas por configurações na coleção, mas fazendo aqui serão sobrescritas. Enquanto algumas opções limpam a interface, outras a mudam para um layout com abas.

- **Esconder título da página**
- **Mostrar seção de publicação dentro de abas**
- **Mostrar entrada de documento dentro de abas**
- **Mostrar anexos dentro de abas**
- **Esconder seção de publicação**
- **Esconder opções de status**
- **Esconder opção de status público**
- **Esconder opção de status privado**
- **Esconder opção de status pendente**
- **Esconder opção de comentários**
- **Esconder entrada do documento por completo**
- **Esconder entrada tipo arquivo do documento**
- **Esconder entrada tipo texto do documento**
- **Esconder entrada tipo URL do documento**
- **Esconder miniatura**
- **Esconder anexos**
- **Mostrar opções de status no menu suspenso do rodapé** - Isso coloca o seletor de status de volta ao lugar onde ficava nas versões anteriores, junto do botão de concluir, como um menu suspenso.
- **Permitir um modal de criação de item dentro de outro modal (experimental)**

### Página do Item

Opções relacionadas à página do item dentro do admin. A maioria delas espelha as escolhas da página de edição do item, pois esta é a página que você vê no admin quando está visitando um item, mas não editando.

- **Esconder título da página**
- **Esconder status**
- **Esconder status de visibilidade**
- **Esconder situação dos comentários**
- **Esconder documento**
- **Esconder miniatura**
- **Esconder anexos**
- **Esconder atividades**
- **Esconder o botão "Ver como..."**

## Possíveis resultados

Aqui está um exemplo de quão longe você pode chegar com personalizações como as mencionadas acima:

![Captura de tela da edição de um item com a Aparência do admin ajustada: seções em abas, sem o menu do WordPress e com o menu lateral reduzido](_assets/images/admin-appearance-2.png)

> [!WARNING]
> Por mais poderosas que essas configurações sejam, aconselhamos usá-las com cuidado. Para começar, como mencionamos, algumas opções conflitam umas com as outras ou com controles existentes (configurações de nível de coleção, capacidades de nível de função de usuário), o que pode colocá-lo em situações confusas. Também desviar da interface original para alguns usuários e não para outros pode implicar em ter que educar usuários de maneiras diferentes de acordo com seu perfil. Os recursos de navegação são especialmente arriscados porque afetam como parte do fluxo de navegação foi originalmente planejado no Administrador. Algumas das opções acima são até um pouco experimentais, o que significa que podemos considerar mudá-las no futuro.

## Opções sobrescritas

Todas as opções listadas aqui podem ser sobrescritas por um plugin ou tema se seu desenvolvedor implementou um de nossos filtros. Para aprender e entender como isso funciona, leia [nossa documentação para desenvolvedores](/dev/admin-ui-options.md).