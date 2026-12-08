## Aviso Oficial — ZCode com PT-BR Nativo (Z.ai) — 08/12/2026

- **Tradução oficial da própria desenvolvedora:** Validado na versão **4.2.0** do ZCode (ainda ausente até a **4.0.0**) que a própria empresa desenvolvedora (**Z.ai**) adicionou suporte nativo oficial ao idioma **Português (Brasil) (`pt-BR`)** diretamente no aplicativo oficial (configurações de idioma, `IntlProvider`, detecção automática do sistema e diálogos nativos do Electron).
- **Status deste projeto:** Trata-se de um recurso oficial adicionado pela própria Z.ai, sem vínculo com este patch. Por isso, **não é mais necessário aplicar este pacote de tradução no ZCode 4.2.0+**, mantendo-se o repositório apenas para histórico e versões anteriores (**3.x até 4.0.0**).

---

## v1.6.0 — ZCode 4.0.0 — 26/11/2026

### Suporte Completo ao ZCode 4.0.0 (`patch-zcode4.cjs`)
- Adicionado suporte dedicado à nova arquitetura do **ZCode 4.0.0** via `patch-zcode4.cjs`, acionado automaticamente pelo `patch-zcode.cjs` mantendo compatibilidade com versões 3.x e preservação do backup limpo em `_backups\4.0.0\app.asar`.
- Catálogo completo atualizado de 8.847 para **9.731 termos** no `pt_dictionary.json`, cobrindo **100% (7.875 / 7.875 chaves)** do `IntlProvider` da versão 4.0.0 (ferramentas pré-instaladas, compartilhamentos, arquivamento, worktrees, extensões e permissões, editor de imagens, sincronização remota, entrada de voz e navegador integrado).
- Adicionado suporte nativo a `"pt-BR"` nos validadores de idioma (`validation-*.js`, `out/host/chunk-*.js` e `out/main/chunk-*.js`), exibindo **"Português (Brasil)"** nas configurações de idioma e persistindo `uiLocale` / `uiLocalePreference`.
- Traduzidos 100% dos menus nativos da barra de título, bandeja do sistema (Tray) e diálogo **"Sobre o ZCode"** com créditos `Tradução PT-BR: Emerson Teles`.

## v1.5.1 — ZCode 3.17.1 — 26/11/2026

- Adicionadas **11 novas entradas** ao `pt_dictionary.json`: `Only Archived` (*Apenas arquivadas*), `Only Automations` (*Apenas automações*), `Submit (↵)` (*Enviar (↵)*), `Submit` (*Enviar*), `Search shortcuts...` (*Pesquisar atalhos...*), `Fill` (*Preencher*), `No` (*Não*), `Yes, and always allow` (*Sim, e sempre permitir*), `Skip (Esc)` (*Pular (Esc)*), `Skip All` (*Pular tudo*) e `Add Context` (*Adicionar contexto*).

## v1.5.0 — ZCode 3.17.1 — 30/10/2026

### Traduções e varredura

- Atualizada a tradução para o ZCode **3.17.1**, a versão instalada e atual.
- O catálogo cresceu de **8.521 para 8.836 entradas**: **315 traduções adicionadas** desde a v1.4.0, incluindo **284 IDs novos do IntlProvider** e textos dinâmicos do marketplace. Os valores adicionados somam **2.881 palavras PT-BR** por contagem lexical, ignorando placeholders.
- Traduzidos os cartões vistos nos prints para Excalidraw, PhotoCraft, VectorCraft, PdfCraft, DesignCraft, WordCraft, GridCraft, DeckCraft, CADCraft, SoundCraft, KiCad, AgentNetwork, Autoresearch, Jev Decisions e Ruic Card. Foram incluídas descrições integrais, mesmo quando a interface as corta visualmente, além da categoria chinesa “游戏/3D” e dos títulos e resumos das categorias de design, produtividade, hospedagem, ferramentas e negócios. Os nomes dos plugins e termos técnicos (A2A, MCP, KiCad, DRC, Gerber, BOM, CPL, Blender e Three.js) foram preservados.
- A primeira auditoria do catálogo 3.17.1 encontrou 284 mensagens sem cobertura; a varredura final do IntlProvider ficou com **0 mensagens sem tradução**. As traduções de marketplace são conferidas separadamente no pré-teste e incorporadas ao mapa DOM para textos dinâmicos.

### Instalador e validação

- O pré-teste agora exige os **26 textos dinâmicos** mapeados nesta revisão antes de reconstruir o ASAR.
- Atualização aplicada sobre o backup limpo da versão exata 3.17.1; backup original preservado. Sintaxe dos scripts e JSON conferidos, e o ZCode foi reaberto após a instalação.
- O ZIP de distribuição não inclui README, LEIA-ME, AGENTS, CHANGELOG nem ASAR estático. O changelog completo fica nesta descrição da release e no repositório.

## Varredura de atualização — ZCode 3.17.1 — 30/10/2026

- Reexaminado o catálogo `IntlProvider` do ZCode 3.17.1: **7.208 mensagens** examinadas e **284 mensagens novas/sem cobertura** identificadas na primeira varredura.
- Adicionadas **284 traduções por ID** ao `pt_dictionary.json`, com **2.243 palavras** nos valores PT-BR adicionados. Contagem de palavras por sequências lexicais; placeholders como `{count}` permanecem preservados.
- Cobertos os novos fluxos de gerenciamento e remoção de projetos, sincronização de configuração entre dispositivos, serviços remotos, conexões MCP, personalização, edição de imagens, ações de arquivos e confirmação do modo de acesso total.
- A varredura final do catálogo 3.17.1 agora encontra **0 mensagens sem tradução por ID ou texto**. O scanner conta 7.209 propriedades depois da instalação; uma delas, `integrado: /ilink/bot/getupdates`, é um falso positivo técnico da expressão de extração, não uma mensagem da interface. O patcher foi adaptado ao novo catálogo do diálogo “Sobre” (`ZP`) no ZCode 3.17.x; o ASAR original limpo da versão exata foi preservado em `_backups/3.17.1` e a tradução foi instalada e aberta com sucesso.

## Ajuste de erro na campanha — ZCode 3.16.3 — 30/10/2026

- Corrigida a entrada `marketingTouch.failed`, que estava parcialmente em inglês (“The action failed. Tente novamente later.”), para “A ação falhou. Tente novamente mais tarde.”
- O dicionário continua com **8.526 entradas**; a tradução corrigida será incorporada pelo `patch-zcode.cjs` na próxima instalação. Atualização local, sem publicação no GitHub.

## Detalhes de erros de modelo — ZCode 3.16.3 — 27/10/2026

- “Turn execution failed” já tinha tradução, mas podia permanecer em inglês quando aparecia dentro de detalhes monoespaçados `<pre>`/`<code>`. O tradutor agora localiza apenas linhas que correspondem exatamente aos rótulos conhecidos, preservando IDs, parâmetros e respostas técnicas do provedor.
- Adicionada a tradução “Bad Request” → “Solicitação inválida”.
- O dicionário passa de 8.525 para 8.526 entradas. O pré-teste exige as duas traduções tanto no dicionário quanto no tradutor DOM; a detecção de instalação completa também confere os rótulos gerados.
- Correção local para futura revisão, ainda não publicada no GitHub.

## Correção de rótulos do provedor — ZCode 3.16.3 — 27/10/2026

- Traduzidos os títulos do seletor do provedor: “Models” → “Modelos” e “Effort” → “Esforço”.
- Traduzidos os selos de configuração dos provedores: “default” → “padrão” e “Default” → “Padrão”.
- Adicionadas 4 entradas ao dicionário, que passa de 8.521 para 8.525 termos. Os mesmos rótulos foram incluídos no tradutor DOM para cobrir os menus e selos renderizados dinamicamente.
- Correção complementar posterior à release v1.4.0; o ZIP publicado permanece inalterado até uma nova publicação solicitada.
- Patcher reconstruído a partir do backup limpo 3.16.3; verificações sintáticas dos módulos gerados aprovadas e instalação local detectada como completa. O estado completo agora também exige os quatro rótulos no preload instalado.

## v1.4.0 — ZCode 3.16.3 — 24/10/2026

### Novas traduções

- Auditada a compilação oficial **3.16.3 (build 8992)** e as mudanças de interface introduzidas desde a 3.15.3, incluindo os recursos da 3.16.2.
- Adicionadas **629 entradas**: **621 IDs do catálogo atual** e **8 textos adicionais da campanha/capturas**. Uma tradução existente da mensagem de falha também foi revisada. O dicionário passou de **7.892 para 8.521 entradas**.
- Os valores adicionados somam **3.726 palavras PT-BR**, por contagem lexical automática de sequências de letras, ignorando placeholders. Essa métrica não é uma contagem de strings únicas.
- Traduzidos gerenciamento de sessões arquivadas, compartilhamento de conversas e artefatos, projetos com várias pastas, dispositivos remotos, SSH, WSL, Docker, sincronização, migração, recuperação de conexões, pesquisa de ferramentas e controles do painel lateral.
- Incluídos os textos da campanha ZCode 1024, os estados de disponibilidade dos modelos GLM-5.3/GLM-5.3-Flash, “Got it” → “Entendi”, “Share” → “Compartilhar” e a mensagem “A ação falhou. Tente novamente mais tarde.” Nomes de modelos e identificadores técnicos são preservados.
- As datas “Valid until …” passam a usar ordem e nomes dos meses em português, com suporte aos 12 meses. Os textos da campanha são aplicados também nos preloads de Recompensas e Planos.
- Varredura final de **6.942 mensagens em inglês do IntlProvider: zero mensagens sem correspondência por ID ou texto**. Conteúdos externos dinâmicos continuam sujeitos às regras específicas do preload; a contagem do catálogo não equivale a uma garantia sobre qualquer conteúdo remoto.

### Compatibilidade e consistência

- Adaptados o diálogo Sobre, o crédito, os catálogos de menus, o menu da bandeja, os seletores de idioma e os manipuladores da compilação 3.16.3.
- Os pontos de alteração dos menus e seletores passam a reconhecer IDs e estruturas estáveis, preservando os nomes minificados encontrados em cada build.
- Preservada a escolha Português (Brasil), inglês e chinês; a bandeja relê a preferência e reconstrói seu menu ao abrir. O serviço de configurações aceita e persiste `pt-BR`.
- Ajustadas as integrações de campanhas e recompensas: a interface permanece PT-BR, e somente os contextos/cabeçalhos enviados aos serviços que aceitam inglês/chinês são normalizados para inglês.
- Corrigido o escape das expressões regulares geradas para tempos relativos e contagens de indicação. A leitura de preferências das webviews também aceita BOM UTF-8.

### Confiabilidade dos scripts

- A validação sintática chama o Node por `process.execPath` e mostra o stderr real, sem depender de `node` no PATH.
- Incluído **Node.js portátil 24.21.0**, com licença. Instalador e restaurador procuram primeiro o runtime do pacote e depois o Node global.
- Acrescentado um marcador calculado a partir do patcher e do dicionário. Uma tradução de revisão anterior não é confundida com o pacote atual durante a reinstalação.
- O patcher verifica o original limpo e a versão exata antes de criar ou usar backups, inclusive quando executado diretamente. Backups modificados são preservados e rejeitados; não são sobrescritos por arquivos traduzidos.
- Padronizados UTF-8, página de código 65001 e finais de linha dos scripts para manter os acentos no console do Windows.

### Verificações realizadas

- Reconstrução do ASAR da distribuição oficial 3.16.3 e checagem de todos os módulos gerados aprovadas.
- Execução completa com **PATH vazio e Node portátil** aprovada.
- **44 verificações do código gerado** aprovadas: textos da campanha, 12 meses, webviews, preservação do locale inglês e proteção de campos/mensagens.
- Instalação, restauração e reinstalação locais concluídas; o SHA-256 do ASAR restaurado correspondeu exatamente ao original 3.16.3. Detecção da revisão atual retornou estado completo.

### Pacote de distribuição

- Versão de tradução seguinte à v1.3.0 publicada anteriormente: **v1.4.0**.
- ZIP com dicionário, scripts de instalação/restauração, verificadores necessários, runtime e licenças.
- **Sem README, README.ag, LEIA-ME, AGENTS, CHANGELOG ou app-pt.asar dentro do ZIP.** O changelog fica nesta descrição da release e no repositório.

### Arquivo da release

ZCode-Traducao-PTBR-v1.4.0-Portable.zip — 14 arquivos, 36303749 bytes.

SHA-256: 0E9C72F5D1B3FFA40988EC36274A623DD80B3AD2539496FDA6FE85685F6A3D81


### Preferência do seletor PT-BR — ZCode 3.15.3 — 16/10/2026
- Corrigida a prioridade de idioma na inicialização: a preferência atual registrada pelo serviço de configurações do ZCode prevalece sobre um valor antigo de `localStorage`, que podia manter a interface em inglês mesmo com `setting.json` em `pt-BR`.
- O patcher valida esse resolvedor do `IntlProvider` e aborta se a estrutura esperada não existir. O instalador também distingue builds anteriores sem essa correção e os reconstrói a partir do backup original, em vez de encerrar como se já estivesse atualizado.
- Refeito o pacote portátil v1.3.0 para substituir o ZIP da release existente.

### Textos da página de Recompensas — ZCode 3.15.3 — 14/10/2026
- Traduzidos os rótulos que ainda apareciam em inglês na página de indicações: link, copiar link, compartilhar imagem, tarefas e nomes das recompensas.
- Adicionada tradução dinâmica para contadores de novos usuários indicados e metas semanais ou da campanha, incluindo valores numéricos variáveis.

### Recompensas e marketplace — ZCode 3.15.3 — 14/10/2026
- Corrigida a ponte da tela Recompensas: o contexto local aceita `pt-BR`, mas envia `en-US` ao conteúdo remoto, mantendo a localização visual feita pelo preload. O patch reconhece o serializador usado nesta compilação e interrompe a geração se não reconhecer a estrutura, em vez de deixar a tela de recompensas sem contexto.
- Ampliadas as traduções dinâmicas dos novos itens do marketplace vistos nas capturas: Showcase, Hyper3D Rodin, MCP App Dev, Disk Cleaner, Video2code, Video Agent Kit, Blender, Excalidraw, OpenPencil, Tripo 3D, Visualize e itens de finanças, incluindo nomes e descrições em inglês e chinês.
- O pacote precisa ser reinstalado com o ZCode fechado para carregar a correção; a instância atualmente aberta não é alterada por esta edição.

# Histórico de Alterações

### Seletor rápido e menu da bandeja — ZCode 3.15.3 — 16/10/2026
- Corrigido o manipulador do seletor de idioma no menu do perfil: a opção `pt-BR` agora é enviada ao serviço de configurações, em vez de ser ignorada.
- O menu do ícone da bandeja agora resolve a preferência de idioma atual no momento da abertura e é reconstruído ao clicar com o botão direito. Português (Brasil), inglês e chinês acompanham a seleção ativa.
- A detecção de instalação completa agora exige os dois ajustes; instalações com o patch antigo são atualizadas a partir do backup original limpo.
- Reconstrução isolada do ASAR ZCode 3.15.3 validada, incluindo os módulos JavaScript e os marcadores de seleção PT-BR e idioma dinâmico da bandeja.

### Seletor de idioma e detecção automática — ZCode 3.15.3 — 14/10/2026
- Corrigidos os seletores de idioma das Configurações Gerais e da barra lateral para exibir “Português (Brasil)” na compilação 3.15.3.
- Corrigidos os schemas centrais de preferências para aceitar e persistir `pt-BR`, preservando os catálogos originais de inglês e chinês.
- “Padrão do sistema” agora prioriza o locale `pt-*` do Windows antes do fallback `en-US` do serviço do ZCode.
- O instalador confirma que `locale` e `localePreference` foram gravados em `pt-BR`; se não conseguir, informa erro em vez de declarar sucesso.
- Gerado e inspecionado um ASAR temporário da versão 3.15.3. O aplicativo instalado não foi substituído nesta correção.

### Teste no ZCode 3.15.3 — 14/10/2026
- O usuário confirmou que testou o instalador e o restaurador; os dois reconhecem corretamente os estados traduzido e original e estão funcionando.


### Acentuação do instalador — ZCode — 14/10/2026
- Adicionado BOM UTF-8 a `aplicar-traducao.ps1`, que o Windows PowerShell 5.1 interpretava como ANSI, causando textos como `TRADUÃ‡ÃƒO`. Nenhum `chcp 65001` foi acrescentado aos lançadores.
- Corrigida a acentuação de duas mensagens de diagnóstico do patcher Node. Nenhuma string de interface foi alterada.

### Reconhecimento da tradução aplicada — ZCode — 13/10/2026
- Quando o ASAR já tem a marca PT-BR, o backup limpo da versão é válido e `locale`/`localePreference` já estão em `pt-BR`, o instalador agora informa que a tradução está aplicada e encerra sem reaplicar nem fechar o aplicativo.
- Se só a preferência estiver incompleta, o fluxo de reparo continua reconstruindo a partir do backup limpo. A restauração original permanece inalterada.

### Compatibilidade com ZCode 3.15.3 — 13/10/2026
- Atualizada a estrutura do diálogo “Sobre” para o catálogo e resolvedor `QS`/`bu` da versão 3.15.3. Foram adicionadas 7 strings em PT-BR: título, rótulo da versão, botão, otimização para Apple Silicon, direitos autorais, nome do aplicativo e crédito.
- Corrigidos os seletores do locale do sistema e da API de campanhas para os identificadores usados nessa versão; inglês e chinês permanecem disponíveis, e a API remota recebe `en-US` quando a interface está em PT-BR.
- A checagem de segunda execução agora reconhece o marcador PT-BR do diálogo “Sobre” junto ao preload. Corrigida também a leitura de `setting.json` com BOM UTF-8.
- A interface de recompensas continua localizada pelo preload; o esquema local dessa compilação agora aceita `pt-BR`. Nenhuma tradução do catálogo principal foi contada novamente nesta correção.

### Verificação da instalação atual — 13/10/2026
- Conferido o ZCode instalado no computador: permanece na versão 3.15.3. A varredura do catálogo IntlProvider mapeou 6.313 mensagens em inglês e encontrou 0 lacunas por ID ou texto.

### Console e consistência do pacote — 13/10/2026
- Lançadores CMD e scripts PowerShell foram configurados para UTF-8, preservando acentos e cedilhas.
- Esta revisão não adiciona strings à interface do ZCode.

## [Em desenvolvimento] — ZCode 3.15.3 (13/10/2026)

### Correção da busca de instalações — 13/10/2026
- Instalador e restaurador validam primeiro caminhos do processo, registro e locais conhecidos; só quando nenhum candidato válido contém ZCode.exe e `resources\app.asar` iniciam a busca profunda em unidades fixas e removíveis. A busca ignora pastas raiz do sistema e junctions, deduplica caminhos, mantém instalações distintas selecionáveis e não usa a barra sobreposta do PowerShell. Mantenha `Find-Installations.ps1` ao lado dos scripts.
- A busca mostra a unidade atual, o número de pastas verificadas e as candidatas encontradas; não segue junctions/reparse points para evitar ciclos. Por cobrir todo o volume, pode levar mais tempo em discos grandes ou externos.
- Esta correção altera apenas a localização: 0 novas strings de interface foram adicionadas nesta etapa.

### Busca em camadas sem barra sobreposta — 13/10/2026
- O instalador e o restaurador validam primeiro caminhos obtidos do processo, registro e locais conhecidos. Só se nenhum contiver `ZCode.exe` e `resources\app.asar` fazem busca profunda em unidades fixas/removíveis.
- A busca profunda ignora pastas de sistema na raiz e junctions, valida o executável junto com `resources\app.asar`, deduplica caminhos e mantém instalações distintas selecionáveis. O progresso aparece no título da janela; a barra `Write-Progress` foi removida.
- Esta melhoria altera a busca, não a interface: 0 novas strings.


- Corrigido o diálogo “Sobre” da versão 3.15.1, que continuava em chinês porque a compilação mudou o catálogo de `Jb` para `ZS`. O patch agora reconhece essa estrutura, usa PT-BR para locales não ingleses e traduz o nome do aplicativo, a versão, os direitos autorais e o botão; o inglês continua preservado.
- Corrigida a deduplicação do instalador e restaurador: caminhos encontrados por fontes diferentes são normalizados antes de aparecer no seletor; instalações em pastas distintas continuam selecionáveis.
- Busca automática ampliada para localizar `ZCode.exe` recursivamente em todas as unidades montadas, inclusive discos externos; cada resultado é validado por `resources\app.asar`.
- Traduzidas duas mensagens ainda visíveis na tela inicial do Composer — o placeholder “Plan, Build...” e a orientação sobre mensagens durante a execução — no mapa DOM do ZCode. A orientação cobre duas pontuações e o formato misto da captura (quatro padrões literais no total, contando o placeholder); esses textos não fazem parte da contagem de 225 novas chaves do `IntlProvider`.
- Corrigidos 5 textos de saída do patcher com acentos em “módulo”, “configurações”, “possível”, “injeção” e “código”; nenhuma nova string da interface foi adicionada nesta correção.
- Ajustado o patch de idioma para a estrutura `IntlProvider` do ZCode 3.15.1: o catálogo PT-BR é adicionado ao mapa de idiomas e a validação aceita `pt-BR`; o patcher deve abortar sem alterar o ASAR se a estrutura esperada não for localizada.

### Compatibilidade, localização e restauração
- Auditado o catálogo `IntlProvider` da versão ZCode 3.15.1.8093: 225 mensagens sem tradução foram adicionadas ao dicionário PT-BR; nova varredura: 0 mensagens sem tradução por ID ou texto (6312 mensagens em inglês mapeadas).
- Adicionadas traduções para grupos e tópicos de bots, permissões do navegador, câmera/microfone, fluxos de trabalho, subagentes, visualizações interativas, Highspeed, rede, plugins e configurações.
- O instalador e o restaurador verificam `ZCode.exe` e `resources\app.asar`, procurando cópias pelo processo, locais conhecidos, registro do Windows e busca recursiva em todas as unidades montadas, inclusive externas.
- Quando mais de uma cópia válida é encontrada, os dois scripts pedem que o usuário escolha a instalação. Caminhos informados manualmente são validados antes de qualquer alteração; Enter informa que o ZCode pode não estar instalado.
- A restauração continua usando o backup imutável correspondente à versão detectada. A detecção do caminho não substitui nem ignora a validação do backup.

## [1.1.0] - 2026-10-05

### Páginas de Planos e Recompensas
- Corrigida a detecção do idioma nos preloads: qualquer preferência explícita diferente de português (incluindo inglês e chinês) agora desativa a tradução PT-BR; o idioma do sistema só é consultado em modo automático ou sem preferência salva.
- Corrigida a tradução intermitente dos textos dinâmicos: os observadores agora tratam alterações de texto em nós existentes e traduzem somente valores exatos do mapa, sem percorrer novamente toda a interface.
- Incluídas traduções para os títulos "Reward tasks" e "Your referrals" e para outros rótulos da página de indicações.
- Corrigida a ponte de idioma da página de indicações: o contexto remoto aceita apenas `en-US` e `zh-CN`, então `pt-BR` é normalizado para `en-US` no conteúdo remoto enquanto o preload mantém os textos da interface em português. O usuário confirmou que a página de benefícios carrega.
- Ampliadas as traduções da página carregada: banner de campanha, aviso de status, cabeçalhos, estados vazios e histórico. Textos incorporados em imagens podem continuar no idioma original.
- Traduzido o estado vazio do histórico de recompensas: `No rewards yet` → `Nenhuma recompensa ainda`.
- Incluídos no mapa dinâmico os títulos `Automations`/`Automation` e `Workflows`/`Workflow`.
- Confirmadas no mapa PT-BR as descrições dos quatro modelos de automação exibidos na tela, incluindo “Summarize the events of the week every Friday” e a instrução completa de análise de erros do terminal; também são aceitas variantes sem ponto final.
- Revertida a tentativa de usar `document.documentElement.lang` como fonte prioritária: essa propriedade permanecia em inglês em algumas telas PT-BR e desligava as traduções dinâmicas dos atalhos e descrições. O patch voltou a usar a preferência do ZCode e, quando apropriado, o idioma do sistema.
- O usuário confirmou que as correções dos atalhos e descrições das outras telas estão funcionando; a regressão visual dos atalhos foi identificada nesta atualização e corrigida no código-fonte, aguardando nova instalação para confirmação.
- O atalho `Idle-time task` agora é reaplicado em atualizações de nós e atributos reutilizados pelo React (`title`, `aria-label` e `placeholder`).
- Traduzidas por completo as descrições das habilidades `pptx`, `skill-creator` e `xlsx`, usando as descrições integrais encontradas tanto nos pacotes instalados quanto no cache ZCode (versões de cache correspondentes).
- Corrigida a variante atual da descrição longa da habilidade `xlsx` (inclui a referência ao arquivo por nome ou caminho), que não correspondia à entrada anterior do mapa.
- Traduzidas as descrições em inglês dos cartões de due diligence de empresas e pesquisa de fundos/gestores no Marketplace financeiro.
- Corrigido o idioma do menu da bandeja: como o processo principal resolve o locale nativo apenas em inglês ou chinês, os rótulos chineses agora são traduzidos quando o ZCode está localizado em PT-BR; rótulos ingleses continuam originais para permitir a restauração do inglês.
- O instalador agora reaplica atualizações sobre uma instalação já traduzida, reconstruindo a partir do backup original limpo e validado da mesma versão.
- Corrigido o diálogo “Sobre o ZCode”: o processo principal agora usa os rótulos PT-BR no locale não inglês, incluindo versão, direitos autorais, botão e nome do aplicativo; o catálogo inglês permanece intacto.
- Corrigido o texto nativo de copyright no diálogo “Sobre”, que ignorava o catálogo localizado, e ampliado o schema de configurações para aceitar `pt-BR` em `locale` e `localePreference`, mantendo o português como idioma inicial após reiniciar.
- Corrigido o locale inicial do instalador: `locale` e `localePreference` agora são salvos no nível principal de `setting.json`, evitando que a preferência “Padrão do sistema” faça o ZCode iniciar em inglês.
- Fallback seguro de locale na API de campanhas de bônus, preservando integridade das consultas de benefícios e resgate.

### Idioma e Localização
- Corrigida a seleção de Inglês (English): o locale `en-US` preserva o catálogo original em inglês, e o dicionário da tradução é aplicado somente ao `pt-BR`. O catálogo chinês `zh-CN` também permanece disponível.
- Corrigidos os nomes de Português (Brasil) nos menus de idioma: as chaves `settings.locale.pt-BR` e `sidebar.settings.locale.pt-BR` agora possuem rótulos adequados nos catálogos PT-BR, inglês e chinês, sem expor identificadores internos.
- Corrigido o Padrão do sistema: quando o idioma informado pelo navegador do ZCode inicia com `pt`, tem prioridade sobre o fallback `en-US` do serviço nativo e resolve diretamente para `pt-BR`.
- Corrigida a substituição estática do rótulo do Explorador de Arquivos, garantindo que o nome original do aplicativo seja preservado quando em inglês.
- Limitada a tradução dinâmica das páginas internas de planos e recompensas à preferência `pt-BR`, prevenindo textos misturados quando outros idiomas estiverem selecionados.
- Auditoria do catálogo do ZCode 3.14.4 validada, com 100% dos IDs do catálogo principal traduzidos.
- Traduzidos os rótulos restantes de permissões de acesso e modelos de tarefas agendadas, incluindo horários e frequência.
- Corrigido o idioma em descrições de plugins e habilidades: o instalador não grava traduções em metadados locais e restaura campos alterados por versões anteriores do patch a partir do backup.
- Ampliada a tradução condicional do Marketplace para categorias Ferramentas de desenvolvimento, Utilitários, Produtividade e Finanças, descrições de plugins e cartões de fluxos salvos.
- Otimização do observador de interface (removido observador global de alterações de texto), eliminando qualquer risco de lentidão ou congelamento no Marketplace de Plugins.
- Validação ponta a ponta e auditoria sintática (`node --check`) de todos os módulos gerados do ASAR concluída com sucesso.

## [1.0.0] - 2026-10-04

### Lançamento Inicial
- Localização profunda e completa da interface do ZCode Desktop para Português do Brasil (PT-BR).
- Dicionário com mais de 7.600 expressões mapeadas cobrindo telas, botões, modais, subagentes e comandos.
- Patcher dinâmico automatizado com suporte a detecção de versão e backup modular por compilação.
- Scripts de instalação e restauração em um clique (`Instalar-Traducao.bat` e `Restaurar-Original.bat`).
- Tradução de todos os módulos de ecossistema: Uso do Navegador, Uso do Computador, Emulador Android, Simulador iOS e Habilidades de Documentos.
- Localização dos subagentes de IA: Uso Geral (General), Explorar (Explore) e Juiz (Judge).
### Menu da bandeja do sistema — ZCode 3.15.3 — 14/10/2026
- Completada a tradução do menu mostrado na captura: abrir o ZCode, nova tarefa, abrir espaço de trabalho, verificar atualizações, sobre o ZCode, exportar logs e sair. Adicionado o mapeamento chinês que faltava para “Exportar Logs”; os rótulos já mapeados foram conferidos no mesmo menu.

### Menu da bandeja do sistema — correção de compatibilidade — ZCode 3.15.3 — 14/10/2026
- Corrigida a tradução do menu de contexto da bandeja do Windows: a versão 3.15.3 usa `$t(e.getLocale(),a)` no módulo principal, enquanto o patcher antigo procurava outro formato; agora traduz os rótulos chineses para PT-BR e mantém o inglês quando o locale é inglês.
- Corrigida também a inserção do catálogo PT-BR no menu do sistema. O patcher localiza o catálogo e o resolvedor mesmo quando a compilação muda os nomes minificados; antes, a versão 3.15.3 usava `Ah`/`II`, mas o patch procurava `eh`/`ik` e deixava o menu em chinês sem acusar falha.
- O instalador agora interrompe a aplicação se não reconhecer o resolvedor ou o catálogo do menu, evitando declarar sucesso sem aplicar a tradução. Inglês e chinês continuam usando seus catálogos próprios.

## v1.3.0 — 16/10/2026

### Seletor de idioma e serviço de configurações
- Corrigida a validação do `settingService` no processo host. Antes, o renderizador permitia selecionar `pt-BR`, mas o host rejeitava o valor, devolvia as preferências padrão e regravava o idioma como chinês/sistema.
- O patcher agora inclui `pt-BR` nos schemas de `locale` e `localePreference`, localiza o chunk de configurações pela estrutura real do ZCode e interrompe a instalação se não encontrar exatamente o alvo esperado.
- A interface pode manter Português (Brasil) como idioma escolhido, e as configurações deixam de ser substituídas por `zh-CN`/`system` durante a leitura e gravação.

### Menu da bandeja do sistema
- O menu aberto pelo ícone ao lado do relógio agora consulta o idioma salvo nas configurações do ZCode. `pt-BR`, `en-US` e `zh-CN` exibem seus catálogos correspondentes, sem deixar os rótulos presos em português ao alternar para inglês ou chinês.
- “Exportar Logs” também tem mapeamento em português no menu de contexto.

### Compatibilidade e validação
- Preservados os catálogos originais de inglês e chinês e o seletor de Português (Brasil) nas Configurações Gerais e na barra lateral.
- Validada a geração do patch sobre uma cópia limpa do ZCode 3.15.3; os módulos gerados passaram pela verificação sintática do Node.js.

### Seletor PT-BR e serviço de configurações — ZCode 3.15.3 — 16/10/2026
- Corrigido o schema Zod no bundle do host que rejeitava `pt-BR` em `locale` e `localePreference`. O renderer mostrava a opção e gravava a seleção, mas o serviço host descartava esses campos e retornava ao idioma anterior/padrão.
- O patcher localiza o chunk de configurações pelo conteúdo, inclui Português (Brasil) nas duas enums e falha de forma explícita se a estrutura mudar ou não for única.
- O menu da bandeja do Windows agora consulta o idioma salvo no ZCode e usa os catálogos correspondentes para português, inglês ou chinês; o locale do Windows deixa de sobrepor a escolha do usuário.
