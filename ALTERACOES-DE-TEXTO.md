# Alterações e omissões para revisão médica — redesign

Situação: cortes e reescritas autorizados pelo usuário; revisão médica das formulações abaixo pendente. Originais clínicos em src/content/depressao.json; biografia, trajetória e campos HTML em src/content/originais/fontes-redesign.json. Redação proposta em src/content/redesign.json.

- **Abertura e títulos:** “Depressão” → “Avaliação psiquiátrica da depressão”, conforme pedido. “Como é o atendimento?” passa a rótulo de “Cuidado individualizado, com escuta e acompanhamento.”; “O que é?” → “O que é a depressão?”; “Sintomas e Diagnóstico” → “Sintomas e diagnóstico”; “Tratamento” → “Abordagens de tratamento”. Novos rótulos: “O atendimento”, “O médico”, “Formação e trajetória”, “Entenda a depressão”, “Sinais e avaliação”, “Informações gerais” e “Consultório em Nova Lima”. “Medicamentoso” e “Complementares” passam a minúsculas nos subtítulos.

- **Atendimento — ID030:** primeira frase mantida; demais parágrafos condensados em três aspectos. “O psiquiatra realiza uma avaliação completa, identificando…” → “são avaliados…”, mantendo sintomas, fatores desencadeantes e impacto na rotina e nas relações. “Com base nessa análise” → “Com base na avaliação”; “prescrição de medicamentos” → “medicamentos”. Menção à psicoterapia retirada da descrição do consultório e mantida no conteúdo geral de tratamento, para não apresentar oferta local não confirmada. Confiança e empatia condensadas em “O acompanhamento se apoia em uma relação terapêutica baseada na confiança e na empatia, para que o paciente se sinta ouvido, acolhido e compreendido.” Omitidos objetivos de redução/prevenção/bem-estar e o parágrafo final de perspectivas de recuperação.

- **Apresentação do médico:** as três frases da biografia do primeiro piloto foram substituídas por formação e experiência factual. Graduação em Medicina, UniBH, 2019; Residência Médica em Psiquiatria, IPSEMG, 2023; e atuação como residente externo, IPq HC-FMUSP, vêm de sobre.html, elemento 1988729254. Itens separados em título, instituição e ano, sem novos dados. “Com mais de cinco anos de experiência, ele se destaca por sua atuação em diversos níveis de assistência, incluindo…” → “Sua experiência inclui…”, retirando contagem e “se destaca”. “Ele também atuou em instituições renomadas, como…” → “Atuou no Instituto Assistencial André Luiz e na Clínica Novos Rumos.” (biografia, elemento 1730812416). Omitidos superlativos, outros vínculos, atualização/congressos, pesquisa e frases promocionais. Preservada a condição de **residente externo**.

- **Definição — ID027:** primeiro parágrafo integral. Omitidos o parágrafo de apresentação/formação do médico e o parágrafo sobre controle de sintomas e recuperação de motivação, energia e prazer em viver.

- **Sintomas — ID028:** introdução e sete primeiros itens integrais. O oitavo item virou orientação destacada: “Em casos graves, ideias de morte ou pensamentos suicidas, que exigem atenção médica imediata.” → “Em casos graves, ideias de morte ou pensamentos suicidas exigem atenção médica imediata.” Retirados somente “, que”, mantendo gravidade e orientação. Diagnóstico integral, sob “O diagnóstico é clínico”.

- **Medicamentos — ID029:** explicação condensada em três parágrafos, mantendo neurotransmissores cerebrais, serotonina/noradrenalina/dopamina, classes mais prescritas, nomes completos e siglas ISRS/IRSN e acompanhamento regular indispensável para doses, resposta e efeitos adversos. Omitidas “ajudando a restabelecer o equilíbrio químico e reduzir os sintomas” e “garantindo segurança e eficácia”. “As classes mais prescritas incluem” → “Entre as classes mais prescritas estão”; retirada a repetição de “os” antes do segundo grupo de inibidores. Travessões dos exemplos de neurotransmissores substituídos por vírgula.

- **Psicoterapia e complementares — ID029:** primeira frase da psicoterapia integral, incluindo Terapia Cognitivo-Comportamental (TCC) e padrões de pensamento. Omitida a segunda frase, sobre habilidades, autoestima e relacionamentos. Parágrafo de recursos complementares integral, incluindo mindfulness e terapia ocupacional. Omitido o parágrafo final sobre recuperação emocional/funcional, trabalho, relações e atividades. Introdução integral, incluindo “sempre individualizado”, “depende” e “em alguns casos”.

- **Escopo do atendimento:** nova nota “As informações abaixo descrevem abordagens gerais de tratamento. O atendimento apresentado nesta página é a consulta e o acompanhamento psiquiátrico.” Esclarece o escopo sem afirmar oferta local de psicoterapia ou recursos complementares.

- **Localização e contato:** identificação regional separada em “Psiquiatra em Belo Horizonte e Nova Lima” e “Presencial e online”, a partir das informações existentes. Endereço e registros mantidos. “Contato” é o rótulo curto do botão no celular. “Informações de contato em atualização.” permanece. Números divergentes, WhatsApp, formulário, FAQ e depoimentos continuam omitidos. A legenda do vaso foi retirada junto da imagem; legendas atuais identificam somente o médico e registros existentes.

## Refinamento solicitado em 06/10/2026

As entradas acima documentam o primeiro redesign. Esta revisão altera somente os pontos abaixo; a versão anterior está em `historico/redesign-v1`. Revisão médica pendente.

- **Experiência antes da formação:** a frase “Atuou no Instituto Assistencial André Luiz e na Clínica Novos Rumos.” passa a um item próprio, sob “Psiquiatra assistente”. Acrescentados, a partir de sobre.html, elemento 1988729254: “Trabalho em ambulatórios dos municípios de Raposos e Nova Lima.” (original: “Trabalho em ambulatórios municipais: Municípios de Raposos e Nova Lima.”) e “Atuação no tratamento da dependência química no Centro de Atenção Psicossocial Álcool e Drogas (CAPS AD) de Nova Lima-MG.” (original separado em título e instituição). São informações de trajetória, sem afirmar oferta desses serviços no consultório. A lista de plantões e os demais trechos antes omitidos continuam fora do piloto.
- **Títulos:** “Formação e trajetória” → “Experiência e formação”; adicionado “Formação e trajetória acadêmica” sobre os três itens existentes, e “Sintomas mais comuns” acima da introdução e lista. Dados acadêmicos, sintomas e diagnóstico permanecem com as mesmas palavras.
- **Escopo da consulta:** substituída a nota “As informações abaixo descrevem abordagens gerais de tratamento. O atendimento apresentado nesta página é a consulta e o acompanhamento psiquiátrico.” por “Na consulta com o Dr. Lúcio, é realizada uma avaliação para o diagnóstico psiquiátrico e a elaboração de um plano terapêutico individualizado. Ele também pode orientar tratamentos complementares, conforme as necessidades de cada paciente.”, sob “Na consulta com o Dr. Lúcio”. A primeira frase se apoia em ID030 (avaliação completa e plano personalizado); a possibilidade de orientação complementar foi expressamente solicitada pelo usuário e se relaciona às explicações de ID029. Mantida separadamente a frase “As informações abaixo descrevem abordagens gerais de tratamento.” Não se afirma oferta de psicoterapia ou dos recursos complementares pelo médico.

Os novos negritos são marcação visual de trechos literais. Não alteram palavras ou ressalvas; a orientação de atenção médica imediata permanece integral.

## Nova ordem e redução de elementos auxiliares — 06/10/2026

- Omitidos os rótulos acima dos títulos: “Atendimento psiquiátrico”, “Como é o atendimento?”, “Experiência e formação”, “Entenda a depressão”, “Sinais e avaliação” e “Informações gerais”. Retirados também “Modalidades” e o rótulo repetido “Atendimento presencial e online” no encerramento; modalidades e atendimento psiquiátrico continuam identificados nos textos existentes. Nenhum trecho clínico foi omitido ou reescrito nesta revisão.
- Retirados os números 01, 02 e 03 dos aspectos do atendimento. Os títulos e textos desses aspectos foram mantidos.

A versão anterior está guardada em `historico/refinamento-v2`. Mudanças de ordem, espaçamento e composição não alteraram a redação clínica.


## Ajuste das fotografias e ação do hero — 06/10/2026

- Retirado o link auxiliar “Conheça o atendimento” da abertura, conforme pedido do usuário. O conteúdo e o botão de agendamento do atendimento permanecem. Nenhuma mudança na redação clínica. Composição anterior guardada em `historico/fotos-v5`.

## Refinamento de autoridade e template — 13/10/2026

Solicitado pelo usuário: aparência mais profissional, ordem pensada para quem busca tratamento e base reutilizável para as demais condições. Ordem aprovada: abertura + credenciais → sinais → médico → o que é + diagnóstico → tratamento → acompanhamento → contato. Fundo claro e foto da abertura da Home aprovados. Títulos em Gotu (fonte do logotipo). Versão anterior em `historico/refino-v6-antes`. Textos clínicos de ID027–ID029 continuam literais; revisão médica das formulações abaixo pendente.

- **Nova frase de abertura (`heroLead`):** “Tristeza persistente, perda de interesse e mudanças no humor, no sono e no apetite podem ser sinais de depressão. A avaliação psiquiátrica ajuda a compreender o quadro e a orientar o tratamento mais adequado.” Origem: termos de ID027 (definição) e de ID028 (“orientar o tratamento mais adequado”, no parágrafo do diagnóstico precoce). Justificativa: linguagem do paciente na abertura. “Podem ser sinais” evita afirmar diagnóstico.
- **Faixa de credenciais (`credentials`):** CRM-MG 82117 · RQE 57394; Residência em Psiquiatria IPSEMG · 2023; Residente externo IPq HC-FMUSP; Atendimento presencial e online. Origem: dados já usados na página e em sobre.html, elemento 1988729254. Rótulos novos: “Registro profissional”, “Residência em Psiquiatria”, “Residente externo”, “Atendimento”.
- **Volta a contagem de experiência (`doctorLead`):** “Com mais de cinco anos de atuação, o Dr. Lúcio Moreira já atendeu centenas de pacientes em hospitais, clínicas e ambulatórios, sempre com um olhar atento às necessidades individuais.” Mesmo texto já aprovado na Home (ALTERACOES-HOME-07-10.md, biografia, elemento 1834890031). Reverte a omissão da contagem registrada no primeiro redesign, a pedido de reforço de autoridade. Informação capturada; confirmar se continua vigente.
- **Duração da consulta (`consultDuration`):** “A consulta geralmente dura em torno de uma hora.” Origem: transcrição do médico já usada na Home em 07/10/2026; mantidos “geralmente” e “em torno de”.
- **Títulos:** “Sintomas e diagnóstico”/“Sintomas mais comuns” → “Sinais que merecem atenção” (sintomas) e diagnóstico agrupado com “O que é a depressão?”. “Cuidado individualizado, com escuta e acompanhamento.” e “Na consulta com o Dr. Lúcio” → “Como é o acompanhamento com o Dr. Lúcio”. “Formação e trajetória acadêmica” → “Formação”. Novos: “Quem vai acompanhar você” (sobre o nome do médico) e trilha “Início › Áreas de atuação › Depressão”.
- **Omissão por redundância:** `careIntro` (“O acompanhamento psiquiátrico tem como foco a individualização do cuidado e a compreensão profunda das necessidades emocionais e clínicas de cada pessoa.”) saiu da página; a seção de acompanhamento abre com `treatmentNote`, que já cita avaliação e plano individualizado. Texto mantido em `redesign.json`.
- **Negritos:** reduzidos a um ou dois destaques por bloco nos textos redigidos para o redesign (`emphasize`). Retirado o negrito acrescentado em “diagnóstico precoce”. Negritos presentes nos originais HTML foram mantidos. Nenhuma palavra alterada.
- **Contato:** mantido “Informações de contato em atualização.” Telefones e WhatsApp seguem fora da página até confirmação. Rodapé no padrão da Home, sem números.

## Abertura escura e índice — 13/10/2026

Somente composição; nenhuma redação clínica nova. Abertura volta ao fundo escuro a pedido do usuário, com a foto de jaleco (recorte de `home-banner.png` em `src/assets/dr-lucio-jaleco-retrato.jpg`) emoldurada em arco e as credenciais na base do bloco. Novos rótulos de navegação: índice “Nesta página” (Sinais, O médico, O que é, Tratamento, Acompanhamento, Agendar). Monograma da marca como marca d'água discreta. A fala do médico em primeira pessoa e o selo “Conteúdo revisado por…” foram avaliados e ficam fora por ora (o selo depende da revisão médica). CVV/SAMU e frase de acolhimento não incluídos, por decisão do usuário.

## Atendimento online em evidência — 13/10/2026

A pedido do usuário, contato e rodapé deixam de sugerir atendimento só no consultório. Cartão de contato: “Consulta online — Atendimento a distância, onde você estiver.” e “Consultório em Nova Lima” com o endereço. Rodapé: título “Consultório” → “Atendimento”, com “Online · onde você estiver” e “Presencial · Consultório em Nova Lima”. Origem: modalidade presencial e online já informada no site (“Psiquiatra Online”, “Atendimento Online”). “A distância, onde você estiver” é redação nova; não especifica plataforma, cobertura geográfica ou regras da consulta online, que precisam de confirmação antes de qualquer detalhamento.

## Transtorno de Ansiedade Generalizada (TAG) — 13/10/2026

Página nova em `/enfermidades/transtorno-de-ansiedade-generalizada-tag/` (mesmo endereço do site antigo), no template da Depressão. Usuário autorizou o mesmo tratamento editorial do piloto. Originais: `src/content/originais/tag.json` (campos ID027–ID030 de `transtorno-de-ansiedade-generalizada-tag.html`; versão DOM e dados dinâmicos idênticas, sem divergência). Redação proposta: `src/content/tag.json`. Conferência automática: `scripts/conferir-tag.py`. Revisão médica pendente.

- **Título e abertura:** “Transtorno de Ansiedade Generalizada (TAG)” → “Avaliação psiquiátrica da ansiedade generalizada”, por decisão do usuário (linguagem de busca do paciente); o nome técnico e a sigla permanecem na trilha, no `<title>` e no texto. Nova frase de abertura (`heroLead`): “Preocupação intensa e difícil de controlar, tensão constante, alterações no sono e dificuldade de concentração podem ser sinais de ansiedade generalizada. A avaliação psiquiátrica ajuda a compreender o quadro e a direcionar o tratamento.” Origem: termos de ID028 (“preocupação intensa, constante e difícil de controlar”, “tensão contínua”, lista de sintomas, “direcionar o tratamento”).
- **Títulos:** “Sintomas e Diagnóstico” → “Como a ansiedade generalizada se manifesta” (sintomas) e diagnóstico sob “O diagnóstico é clínico”; “O que é?” → “O que é a ansiedade generalizada?”; “Tratamento” → “Abordagens de tratamento”; “Como é o atendimento?” → “Como é o acompanhamento com o Dr. Lúcio”. “Técnicas Complementares” mantido como no original (Depressão usa “Tratamentos complementares”, conforme a sua fonte).
- **Literais (ID027–ID029):** definição (1º parágrafo), introdução e os cinco sintomas, parágrafo “em alerta constante”, diagnóstico integral, introdução do tratamento, técnicas complementares e parágrafo de adesão e acompanhamento regular.
- **Omissões em ID027:** parágrafo de apresentação do médico (“formado pelo IPSEMG… base científica e abordagem humanizada… retomar o equilíbrio emocional”), por repetir a seção do médico e apresentar a residência como formação; e o parágrafo sobre plano terapêutico, gatilhos e bem-estar emocional.
- **Medicamentos (ID029):** duas primeiras frases literais, incluindo ISRS/IRSN, **ansiolíticos de curta duração**, **acompanhamento médico rigoroso** e **risco de dependência**. Omitida “O ajuste gradual e o monitoramento constante garantem segurança e eficácia terapêutica.”, por conter garantia de resultado (mesmo critério da Depressão).
- **Psicoterapia (ID029):** duas primeiras frases literais. Omitida “A prática regular de técnicas aprendidas em sessão contribui para a manutenção dos resultados a longo prazo.”
- **Acompanhamento (ID030), condensado em três aspectos:** (1) “Durante as consultas, são avaliados a frequência, a intensidade e o contexto dos sintomas, para compreender como a ansiedade interfere na rotina, nas relações e na autopercepção do paciente.” — original “o psiquiatra realiza uma avaliação minuciosa da frequência, intensidade e contexto dos sintomas, buscando compreender…”. (2) Plano terapêutico personalizado com “medicamentos e orientações práticas… estratégias de relaxamento, organização de tarefas e técnicas de respiração” — original “medicação de manutenção, psicoterapia e orientações práticas”; psicoterapia retirada da descrição do consultório e mantida no conteúdo geral, como na Depressão. (3) “O acompanhamento se baseia em acolhimento, escuta ativa e vínculo terapêutico, criando um ambiente seguro para o paciente expressar suas angústias.” Omitidos a frase de visão global (aspectos biológicos, emocionais e sociais), o parágrafo de objetivos e “alcançar equilíbrio e qualidade de vida duradouros” (promessa de resultado). Título novo: “Acolhimento e vínculo terapêutico”.
- **Sem aviso de atenção imediata:** o original de TAG não tem orientação equivalente; nada foi acrescentado, por decisão do usuário.
- **Navegação:** cartão de TAG na Home (“Conheça a página sobre ansiedade”), item no menu “Áreas de Atuação” e mapa do site passam a apontar para a página. Rótulo do mapa do site: “Ansiedade generalizada (TAG)”.
- **Ajuste do usuário, 13/10/2026 — ansiolíticos:** “Em alguns casos, podem ser associados ansiolíticos de curta duração, sempre sob acompanhamento médico rigoroso, devido ao risco de dependência.” → “Em alguns casos, podem ser associados ansiolíticos de curta duração, sempre sob acompanhamento médico rigoroso.” Retirada, por orientação expressa do usuário, a menção ao **risco de dependência**, que é uma ressalva do texto original; destaque para revisão médica. Negritos do card de medicamentos removidos.

## Agendamento ativo e chamadas — 13/10/2026

Por orientação do usuário, todos os botões de agendamento das páginas de Depressão e TAG (cabeçalho, abertura, chamada após os sinais, médico, acompanhamento e contato) e o novo botão flutuante de WhatsApp levam a `https://api.cqc.onpromedia.com.br/t/2F04D22F` (nova aba). O link foi informado pelo usuário e não foi acessado durante o desenvolvimento. A Home continua com os botões apontando para o formulário demonstrativo, conforme pedido.

- **Nova chamada após os sinais (`signsCta`), nas duas páginas:** “Reconheceu alguns desses sinais? Uma avaliação psiquiátrica ajuda a entender o que está acontecendo.” Botão: “Agende uma avaliação”. Redação nova; não afirma diagnóstico.
- **Contato:** “Informações de contato em atualização.” substituído pelo botão “Agende uma consulta”.
- **WhatsApp flutuante:** rótulo acessível “Agendar consulta pelo WhatsApp”; no desktop, o texto “Agendar pelo WhatsApp” aparece ao passar o mouse.

## TDAH, Transtorno Bipolar, Borderline e Esquizofrenia — 13/10/2026

Quatro páginas novas no template das condições, nos mesmos endereços do site antigo. Usuário autorizou o mesmo tratamento editorial de Depressão e TAG. Originais em `src/content/originais/{tdah,bipolar,borderline,esquizofrenia}.json` (campos ID027–ID030; diferenças DOM × dados limitadas a espaços antes de parênteses, sem divergência de conteúdo). Redação proposta em `src/content/{tdah,bipolar,borderline,esquizofrenia}.json`. Conferência automática: `scripts/conferir-condicoes.py`. Critérios comuns: definição, introdução dos sintomas, listas de sintomas, diagnóstico e introdução do tratamento literais; omitidos em ID027 o parágrafo de apresentação do médico (repete a seção do médico; em bipolar, borderline e esquizofrenia contém “ampla atuação/experiência no tratamento”, afirmação não verificada) e o parágrafo final de perspectiva; omitidas frases com promessa de resultado. Títulos de abertura escolhidos pelo usuário: “Avaliação psiquiátrica do TDAH / do transtorno bipolar / do transtorno de personalidade borderline / da esquizofrenia”. Novos títulos de seção: “Como … se manifesta”, “O que é …?”, “O diagnóstico é clínico”, “Abordagens de tratamento”, “Como é o acompanhamento com o Dr. Lúcio”. Revisão médica pendente.

### TDAH
- **Atendimento infantil:** o usuário informou que o Dr. Lúcio **não atende crianças**. Omitidas “No caso de crianças e adolescentes, o envolvimento familiar é fundamental para reforçar hábitos e rotinas estruturadas.” (psicoterapia) e “Para crianças, adaptações pedagógicas — como planos de ensino individualizados e acompanhamento por profissionais de apoio — são importantes para o sucesso acadêmico.” Mantida, por descrever o transtorno, “Embora seja frequentemente identificado na infância, o TDAH pode persistir na vida adulta…”. A menção “em qualquer fase da vida” estava no parágrafo do médico, também omitido.
- **Card “Intervenções Educacionais e Ambientais” → “Ajustes na rotina e no ambiente”:** “Para adultos, ajustes na rotina, ambiente de trabalho e uso de ferramentas de produtividade contribuem para melhorar a performance e reduzir distrações.” (original: “Já para adultos, …”).
- **Literais:** medicamentos integral (estimulantes, metilfenidato, anfetaminas, atomoxetina, acompanhamento regular); diagnóstico com escalas e diferenciação; parágrafo de impactos (“frustrações… autoestima”) em destaque após os sintomas. Omitido o parágrafo final do tratamento (autonomia, equilíbrio e qualidade de vida).
- **Nova abertura (`heroLead`):** “Dificuldade em manter a atenção, esquecimentos frequentes, impulsividade e tendência à procrastinação podem ser sinais de TDAH, que pode persistir na vida adulta. A avaliação psiquiátrica ajuda a compreender o quadro e a orientar o tratamento.”
- **Acompanhamento (ID030):** (1) segunda frase literal; (2) “Com base nessa análise, é elaborado um plano terapêutico personalizado…” (original “o psiquiatra elabora”), sem a frase sobre apoio psicoterápico; (3) “Olhar individual e acolhimento”: junção da primeira frase (pontos fortes e áreas de suporte) com “acolhimento, empatia e escuta ativa”; omitidos objetivos e “garantindo que o paciente se sinta… confiante para superar desafios”.

### Transtorno Bipolar
- **Literais:** sintomas das fases maníacas/hipomaníacas e depressivas com seus subtítulos originais, parágrafo de sintomas mistos (destaque), diagnóstico, medicamentos integral — incluindo a ressalva **“O uso de antidepressivos requer cautela e sempre deve ser feito sob supervisão médica, pois pode desencadear sintomas maníacos em alguns casos.”** —, psicoterapia (TCC), educação e suporte familiar e nota de processo contínuo.
- **Título:** “Terapia Psicoterapêutica” → “Tratamento psicoterápico”, por padronização.
- **Nova abertura (`heroLead`):** “Oscilações intensas de humor e energia, com fases de euforia, irritabilidade ou impulsividade alternadas com períodos de tristeza profunda, podem ser sinais de transtorno bipolar. A avaliação psiquiátrica ajuda a compreender o quadro e a escolher o tratamento adequado.”
- **Acompanhamento:** (1) “o psiquiatra investiga” → “são investigados”; (2) plano individualizado literal, incluindo encaminhamento para psicoterapia; (3) “A condução de um tratamento eficaz depende de uma relação terapêutica…” → “O acompanhamento se apoia em uma relação terapêutica…”. Omitidos objetivos e “é possível viver com autonomia, estabilidade e bem-estar”.

### Transtorno de Personalidade Borderline
- **Sintomas literais**, incluindo “Comportamentos autodestrutivos ou pensamentos de autoagressão”. **Sem aviso de atenção imediata**, por decisão do usuário (o original não traz orientação equivalente).
- **Medicamentos:** primeira frase literal; “O uso de medicações deve sempre ser acompanhado por um psiquiatra, garantindo segurança, acompanhamento próximo e ajustes individualizados.” → “O uso de medicações deve sempre ser acompanhado por um psiquiatra.” (retirada a garantia).
- **Psicoterapia (DBT):** duas primeiras frases literais; omitida a terceira (redução de comportamentos impulsivos e autodestrutivos, conscientização e rotina).
- **Literais:** diagnóstico (dois parágrafos), educação e suporte familiar e nota de foco do tratamento (estabilidade emocional, autocontrole e autocompaixão).
- **Nova abertura (`heroLead`):** “Instabilidade emocional intensa, impulsividade, medo de abandono e dificuldade em manter relacionamentos estáveis podem ser sinais de transtorno de personalidade borderline. A avaliação psiquiátrica ajuda a compreender o quadro e a traçar um plano terapêutico adequado.”
- **Acompanhamento:** (1) “o psiquiatra avalia” → “é avaliado”; (2) literal; (3) “O sucesso do tratamento depende de um vínculo terapêutico sólido…” → “O acompanhamento se apoia em um vínculo terapêutico sólido, pautado na confiança, na empatia e na continuidade do cuidado.” Omitidos objetivos e “é possível reduzir oscilações de humor…”.

### Esquizofrenia
- **Omitidas promessas e afirmação não verificada:** “o tratamento adequado permite o controle dos sintomas…”, “médico psiquiatra com ampla experiência no tratamento da Esquizofrenia”, “Com a abordagem correta, é possível reconstruir rotinas…”, “A combinação dessas abordagens permite que o paciente recupere…” e “é possível controlar a doença e resgatar a autonomia e o bem-estar”.
- **Literais:** sintomas (alucinações, delírios, pensamento desorganizado, sintomas negativos), parágrafo de impactos (destaque), diagnóstico com exclusão de causas neurológicas ou metabólicas e diagnóstico precoce, medicamentos integral com a lista de antipsicóticos típicos e atípicos e seus efeitos colaterais, psicoterapia (TCC) e reabilitação psicossocial.
- **Nova abertura (`heroLead`):** “Alterações na forma de pensar, sentir e perceber a realidade, como ouvir vozes, crenças persistentes de perseguição ou retraimento social, podem estar relacionadas à esquizofrenia. A avaliação psiquiátrica ajuda a compreender o quadro e a iniciar o tratamento o quanto antes.”
- **Acompanhamento:** (1) “o psiquiatra avalia” → “são avaliados”; (2) e (3) literais (plano com antipsicóticos de manutenção; adesão e envolvimento da família). Omitidos a primeira frase de ID030 e o parágrafo final.

### Navegação
Todas as seis áreas da Home, do menu “Áreas de Atuação” e do mapa do site passam a ter página. Rótulos do mapa do site: “TDAH”, “Transtorno bipolar”, “Transtorno borderline”, “Esquizofrenia”. Títulos de abertura longos (como o de Borderline) usam corpo menor para caber em menos linhas.

## Transtorno Bipolar — sinais em linguagem do paciente — 13/10/2026

A pedido do usuário (divisão por fases técnica demais e página longa), a seção de sinais passa a ter uma lista única em linguagem do paciente (`signs` em `src/content/bipolar.json`), redação nova derivada de ID028 e ID027:
“Fases de muita energia, euforia ou irritabilidade”; “Menor necessidade de sono, com fala e pensamento acelerados”; “Impulsividade ou comportamentos de risco”; “Períodos de tristeza profunda e sensação de vazio”; “Cansaço, perda de interesse e alterações no sono e no apetite”; “Mudanças de humor que afetam a rotina e os relacionamentos”.
As listas originais das fases (com os subtítulos “Nas fases maníacas ou hipomaníacas, é comum observar:” e “Já nas fases depressivas, predominam:”) e o parágrafo de sintomas mistos continuam literais, agora no bloco expansível “Entenda as fases do transtorno” (rótulos “Mania ou hipomania” e “Depressão”), após o diagnóstico. Nenhum sintoma original foi omitido da página.

## Dúvidas frequentes no fim das páginas — 13/10/2026

A pedido do usuário, o FAQ deixa de ser página separada e entra como seção “Dúvidas frequentes” (sanfona) antes do contato em todas as páginas de condição e na Home. O item “FAQ” do menu passa a levar a `#duvidas`. Fonte: `faq.html` do site antigo (`planejamento/evidencias/faq-respostas.json`); o usuário enviou prints de `drluciomoreira.com.br/faq` em 13/10/2026 mostrando as mesmas respostas publicadas, tomados como confirmação de vigência. Redação em `src/content/faq.json`. Revisão pendente.

- **Perguntas:** numeração retirada; “através do meu convênio/plano” → “pelo meu convênio ou plano de saúde”; “Quais os dias…” → “Quais são os dias…”.
- **Primeira consulta:** condensada, mantendo histórico (medicamentos, períodos e doses), exames de sangue recentes, anotação de sintomas e lista de dúvidas. Omitidas as frases finais de benefício (“atendimento cuidadoso, eficaz e direcionado…”).
- **Convênio:** mantidos atendimento apenas particular, reembolso, nota fiscal e relatórios. Omitidas “Assim, você pode ter acesso ao atendimento de qualidade…” e “estamos à disposição para ajudar!”.
- **Consulta online:** **retirada a afirmação “com a mesma qualidade das consultas presenciais”** (equivalência não afirmada no site novo, mesmo critério da Home). Mantidos o público da modalidade, receitas digitais e envio da receita física de medicamentos de controle especial. Omitida a frase de convite final.
- **Horários:** secretária de segunda a sexta, 8h–18h; consultas às segundas, quartas e sextas, 8h–18h. Omitida a frase de convite final.
- **Retorno:** mantidos o “Não”, a ideia de nova consulta completa e seus componentes; condensadas as frases sobre processo contínuo.

## Home — revisão de autoridade e leitura — 13/10/2026

Aprovada pelo usuário após prévias. Versão anterior preservada na branch `backup/versao-publicada-2026-10-13` (commit `fee730a`). Ordem das seções mantida. Revisão pendente apenas para os textos novos indicados.

- **Abertura:** “Lúcio Moreira” → “Dr. Lúcio Moreira”, na fonte do logotipo (Gotu). “Psiquiatra em Belo Horizonte, Nova Lima e Atendimento Online” → “Médico psiquiatra em Belo Horizonte e Nova Lima” / “Atendimento presencial e online” (mesmas informações, padronizando “Médico psiquiatra”). Lema “Cuidar da mente é um ato de coragem.” e frase de apoio mantidos, agora em Gotu sem itálico e alinhados à esquerda. Foto própria no celular, enviada pelo usuário (`src/assets/dr-lucio-jaleco-mobile.jpg`), com o médico centralizado.
- **Credenciais:** faixa nova após a abertura com os mesmos dados das páginas de condição (CRM/RQE, Residência IPSEMG 2023, residente externo IPq HC-FMUSP, presencial e online).
- **Biografia e diferenciais:** a seção escura “Propósito na Medicina / Conheça os Diferenciais” foi incorporada à biografia, com os três diferenciais em cartões (títulos sem os dois-pontos, textos iguais aos aprovados). Retirados da lista de fatos “Experiência em diferentes contextos” e “Atualização científica contínua”, cujo conteúdo está nos cartões “Atuação em múltiplos contextos” e “Atualização científica constante”. “Psiquiatria” → “Médico psiquiatra”.
- **Depoimentos:** mesmos 12 textos. Três em destaque (itens 4, 7 e 9 da lista original — escuta, atenção à família e explicação clara, sem promessa de resultado); os demais em “Ver mais depoimentos”. Subtítulo “Palavras gentis de pacientes satisfeitos” → “Palavras gentis de pacientes”. Carrossel e foto de fundo retirados. A adequação dos depoimentos à Resolução CFM 2.336/2023 continua pendente de revisão.
- **Agendamento:** formulário demonstrativo (“Prévia local: formulário demonstrativo, sem envio…”) substituído pelo bloco de agendamento das páginas de condição; todos os botões da Home levam ao link de agendamento informado pelo usuário, e o WhatsApp flutuante passa a aparecer na Home.
- **Informações ao lado do botão de agendar (Home e páginas de condição), redação nova a partir de dados confirmados:** “Consulta que geralmente dura em torno de uma hora” (transcrição do médico); “Presencial em Nova Lima ou online”; “Receitas emitidas em formato digital” (FAQ); “Atendimento particular, com nota fiscal e relatório para reembolso do plano” (FAQ).
- **Rodapé:** igual ao das páginas de condição; retirados os telefones “(31) 98998-0356” e “(31) 9541-0374” e a nota “Dados da referência, aguardando confirmação.”. Ano do copyright automático.
- **Títulos e navegação:** “Áreas de Atuação” → “Áreas de atuação” (Home, menu e rodapé), em frase normal como os demais títulos.
- **Leitura e contraste:** textos de 13–15px aumentados levemente; rótulos cinza-claros escurecidos (Home e páginas de condição).
- **Rolagem:** links internos (FAQ, índice, “Conheça o Dr. Lúcio” etc.) passam a rolar suavemente com duração proporcional à distância, respeitando a preferência de reduzir animações.

### Ajustes de interação na Home — 13/10/2026
Sem mudança de redação. Foto do médico visível ao chegar e fixa no centro da tela durante a seção; cartões de áreas com o título ao lado do ícone; depoimentos em carrossel com setas laterais (os três mais sóbrios abrem o carrossel, os demais seguem; “Ver mais depoimentos” retirado).

### “Como funciona a consulta?” em percurso — 13/10/2026
Mesma redação, sem os negritos internos; destaque visual apenas em “em torno de uma hora”. Retirada a faixa “Atendimento presencial e online · Consultório em Nova Lima · Vila da Serra”, repetida nas credenciais e no agendamento. Os três assuntos aparecem como percurso, na ordem da fala do médico. Também: cartões de áreas com a mesma altura e saturação um pouco maior nas fotos do Dr. Lúcio (sem alteração de texto).

### Depoimentos de volta ao estilo anterior — 13/10/2026
A pedido do usuário, os depoimentos voltam ao formato anterior (um por vez sobre a foto, ordem e subtítulo originais “Palavras gentis de pacientes satisfeitos”), agora com setas laterais, sem contador e com avanço automático a cada 5 segundos (pausa com o mouse ou o foco). Os cartões e o carrossel de três colunas foram retirados.

## Ajustes pedidos pelo usuário — 14/10/2026

- **Home, diferencial “Atuação em múltiplos contextos”:** “…incluindo vivência em perícia psiquiátrica e psiquiatria forense.” → “…incluindo vivência em perícia psiquiátrica.” (retirada a psiquiatria forense, a pedido do usuário).
- **FAQ, horários:** “A secretária atende para agendamentos de segunda a sexta-feira, das 8h às 18h. As consultas com o Dr. Lúcio Moreira acontecem às segundas, quartas e sextas-feiras, das 8h às 18h.” → “Os atendimentos acontecem de segunda a sexta-feira, das 8h às 18h. A secretária também atende para agendamentos de segunda a sexta-feira, das 8h às 18h.” Informação atualizada pelo usuário; diverge do FAQ do site antigo (segundas, quartas e sextas). O horário das consultas (8h–18h) foi mantido do original; confirmar.
- **TDAH, “desde a infância”, a pedido do usuário (redação nova, revisão médica pendente):**
  - Abertura: acrescentado “, presentes desde a infância,” após os sinais.
  - “Como o TDAH se manifesta” (ID028, 1º parágrafo, antes literal): “…que se manifesta de forma diferente em cada pessoa. Esses sintomas não decorrem…” → “O TDAH é caracterizado por um padrão persistente de desatenção, hiperatividade e impulsividade. Esses sintomas estão presentes desde a infância e se manifestam de forma diferente em cada pessoa.” / “Eles não decorrem de falta de esforço ou interesse…”.
  - “O que é o TDAH?” (ID027, antes literal): “Embora seja frequentemente identificado na infância, o TDAH pode persistir na vida adulta e impactar…” → “Seus sintomas estão presentes desde a infância e podem persistir na vida adulta, impactando…”.
  - Diagnóstico (ID028, antes literal): “…considera o histórico de desenvolvimento do paciente, os relatos…” → “…considera o histórico de desenvolvimento do paciente para identificar se os sintomas estão presentes desde a infância, os relatos…”.
  - Acompanhamento, avaliação: “são avaliadas as situações em que…” → “são avaliadas a história dos sintomas desde a infância e as situações em que…”.
  - Os textos originais continuam em `src/content/originais/tdah.json`.

### Cartões da Home — TDAH e Transtorno bipolar — 14/10/2026
A pedido do usuário, com nomes populares pesquisados em fontes de divulgação. TDAH: subtítulo “(déficit de atenção)”; “Desatenção, hiperatividade e impulsividade.” → “Falta de foco, desorganização, impulsividade e dificuldade de concluir tarefas.” (termos da lista de sintomas de ID028). Transtorno bipolar: subtítulo “(bipolaridade)”; “Episódios de mania ou hipomania e períodos de depressão.” → “Oscilações intensas de humor e energia, com fases de euforia ou irritabilidade e períodos de depressão.” (da abertura da página). TDAH também passou a ser o primeiro na ordem do menu e dos cartões.
- **Cartão de Depressão (Home), texto do usuário — 14/10/2026:** “Sintomas, diagnóstico e abordagens de tratamento.” → “Tristeza persistente, desânimo, cansaço e perda de interesse pelas atividades do dia a dia.” Sem subtítulo.

## SEO e desempenho — 15/10/2026

Sem mudança no texto visível das páginas. Aprovado pelo usuário: novos títulos e descrições para o Google (aparecem só na busca e no compartilhamento):
- Títulos no padrão “Psiquiatra para {condição} em BH e Nova Lima | Dr. Lúcio Moreira” (TDAH, depressão, ansiedade, transtorno bipolar, transtorno borderline, esquizofrenia). Antes: “Avaliação psiquiátrica d… | Dr. Lúcio Moreira”.
- Descrições no padrão “Avaliação e tratamento d{e/a/o} {condição} com o psiquiatra Dr. Lúcio Moreira, em Nova Lima (BH) e online. Sintomas, diagnóstico e acompanhamento.”
Também: endereço canônico, Open Graph (imagem `public/assets/og-dr-lucio.jpg`), dados estruturados (Physician com CRM/RQE e endereço, MedicalWebPage, BreadcrumbList, FAQPage com o FAQ já publicado), `robots.txt`, `sitemap.xml` e página 404. O `noindex` foi mantido (decisão do usuário). A tag do Google Ads passa a ser baixada após o carregamento da página (aprovado pelo usuário).

### Abertura da Home — subtítulo e formas de atendimento — 15/10/2026
A pedido do usuário (opção A entre prévias): “Médico psiquiatra em Belo Horizonte e Nova Lima / Atendimento presencial e online” → “Médico psiquiatra” + lista “Atendimento online” e “Presencial em Belo Horizonte e Nova Lima”, com o mesmo peso e o online primeiro. Lema “Cuidar da mente é um ato de coragem.” em uma linha a partir de ~1024 px.

## Remédios fora das páginas, pela política do Google Ads — 09/11/2026

O Google Ads reprovou o anúncio da página de TDAH ("destino contém: ANFETAMINAS"; medicamentos controlados não são permitidos no Brasil). A pedido do usuário, as áreas de atuação deixam de citar nomes e classes de remédios. Revisão médica pendente. Os textos originais continuam em `src/content/originais/`.

- **TDAH, card "Tratamento medicamentoso"** (ID029, tratamento.3, antes literal, com metilfenidato, anfetaminas e atomoxetina) → "Quando indicada, a medicação é definida após uma avaliação individual, considerando a idade, o histórico e as necessidades de cada paciente. / O acompanhamento médico regular é essencial para avaliar a resposta ao tratamento e fazer ajustes com segurança."
- **Transtorno bipolar, card "Tratamento medicamentoso"** (tratamento.3, antes literal, com lítio, ácido valproico, lamotrigina e classes) → texto genérico sobre medicação, cautela e acompanhamento. Acompanhamento: "o uso de estabilizadores de humor, ajuste de medicamentos" → "medicação, ajustes no tratamento".
- **Esquizofrenia, card "Tratamento medicamentoso"** (tratamento.3+4+5, antes literal, com haloperidol, risperidona, quetiapina e olanzapina) → texto genérico sobre medicação como pilar do tratamento e acompanhamento. Acompanhamento: "o uso de antipsicóticos de manutenção, ajustes de dose" → "medicação de manutenção, ajustes no tratamento".
- **Depressão, TAG e Borderline, card "Tratamento medicamentoso":** retiradas as classes (antidepressivos, ISRS, IRSN, ansiolíticos, estabilizadores de humor, antipsicóticos) e os neurotransmissores; texto genérico sobre medicação individualizada e acompanhamento.
- **FAQ (todas as páginas e dados estruturados):** "nomes dos medicamentos utilizados, períodos de uso e doses prescritas" → "o histórico das medicações já utilizadas e por quanto tempo foram usadas"; "Quando há prescrição de medicamentos de controle especial, a receita física é enviada" → "Quando necessário, a via física é enviada".

## Segunda limpeza para o Google Ads e SEO local — 27/11/2026

O bloqueio por "anfetaminas" continuou depois da limpeza de 09/11. Nenhum nome de remédio restava no site; o que ainda ligava o site a remédio controlado era a receita física enviada pelo correio junto com consulta online. A pedido do usuário. Revisão médica pendente.

- **FAQ "São realizadas consultas online?"** (todas as páginas e dados estruturados): retirado o parágrafo "As receitas são emitidas em formato digital. Quando necessário, a via física é enviada para o seu endereço."
- **Bloco "Agende uma consulta"** (todas as páginas): retirado o selo "Receitas emitidas em formato digital".
- **Bio, "Dependência química"**: "no Centro de Atenção Psicossocial Álcool e Drogas (CAPS AD) de Nova Lima-MG" → "no CAPS AD de Nova Lima-MG".
- **Home, "Como funciona a consulta"**: "Outros tratamentos e medicamentos / Também são considerados medicamentos em uso e tratamentos com outras especialidades" → "Outros tratamentos em andamento / Também são considerados os tratamentos em andamento, inclusive com outras especialidades".
- **Home, depoimentos do site antigo**: retirados os slides 18 ("Não me entupiu de remédio…") e 19 ("…assertivo na prescrição dos medicamentos…"). Ficam 10. Os textos continuam em `src/content/originais/home.json`.
- **Título principal da Home (h1)**: "Dr. Lúcio Moreira" + parágrafo "Médico psiquiatra" → um só h1 com "Dr. Lúcio Moreira" e "Médico psiquiatra em BH e Nova Lima" (mesma aparência).
- **Dados estruturados (Physician)**: telefone (31) 98998-0356, CEP 34006-053, coordenadas, horário de segunda a sexta, 8h às 18h, link do mapa e do Doctoralia (Perfil da Empresa no Google e Doctoralia, 27/11/2026). O Doctoralia lista também um consultório na Savassi (Rua Paraíba, 1352, sala 301); o usuário decidiu manter só Nova Lima.
