# Workflow de produção de micro dramas com IA (dez/2026): roteiro com LLM (Qwen), vídeo, voz, edição e publicação

> **Nota de método (importante para quem for redigir o relatório):** neste ambiente o WebFetch estava bloqueado (studiobinder.com, invideo.io e news.qq.com retornaram ENOTFOUND, porque estão fora da lista de domínios permitidos). Todas as conclusões abaixo vêm de **resumos e trechos de resultados do WebSearch**, não da leitura completa das páginas. Muitas fontes são blogs de fornecedores (invideo, Lume, ReelShow, Ogun, ScreenWeaver, Jenova, Morphic etc.) que vendem serviços de micro drama com IA. Trate os números deles como benchmarks de marketing. Fontes jornalísticas de maior confiança: Caixin, CNN, SCMP, Axios, TheWrap, Fortune, Yicai/第一财经, CCTV via Eastmoney.

## 1. Qual fórmula de roteiro os micro dramas usam? (estrutura concreta por episódio e por temporada)

### Takeaway
Cada episódio de 60 a 120 s é uma "micro-história" no formato **gancho (0–3 s) → escalada/atrito → virada/revelação → cliffhanger "uma batida antes da resolução"**. A temporada tem de 50 a 100 episódios. As primeiras humilhações e um segredo do protagonista vão sendo sustentados até o **paywall, em geral entre o episódio 8 e o 12**. Os tropos dominantes são CEO/bilionário secreto, identidade oculta, vingança pós-divórcio, alfa lobisomem e mafioso.

### Cited Findings
**Formato e duração**
- A duração de episódio varia conforme a fonte: 1–3 min ([Film Threat](https://filmthreat.com/features/what-are-the-characteristics-of-vertical-micro-dramas-key-insights-on-length-and-format/)); 60–120 s ([Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)); 2–3 min ([InkTip](https://www.inktip.com/article_single.php?a_id=259)).
- Temporadas de 50–100 episódios ([Film Threat](https://filmthreat.com/features/what-are-the-characteristics-of-vertical-micro-dramas-key-insights-on-length-and-format/)) ou de 60–100 ([Jenova](https://www.jenova.ai/en/resources/microdrama-screenwriter-ai), que é marketing de ferramenta).
- Na China, uma AI短剧 costuma somar cerca de 100 minutos no total ([Yicai/第一财经](https://www.yicai.com/news/103084978.html)). Uma série "padrão" de IA com aparência de live-action tem 60 episódios de 2 min ([Tencent News](https://news.qq.com/rain/a/20260422A07P2Z00)).

**Estrutura do episódio**
- Gancho → escalada → revelação → cliffhanger, com o gancho nos primeiros segundos ([Kapwing](https://www.kapwing.com/resources/how-to-create-a-high-quality-micro-drama/)).
- Cada episódio é uma micro-história autossuficiente que ainda assim puxa para o próximo ([Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)).
- Gancho em cerca de 3 s, cliffhanger no último plano e fim do episódio "uma batida antes da resolução" ([invideo – hooks & cliffhangers](https://invideo.io/blog/ai-micro-drama-hooks-cliffhangers/)).
- Esqueleto com timestamps para 90 s: **Hook 0–12 s, Friction 12–55 s, Spike 55–80 s, Button 80–90 s**. Esse é um template de prompt citado num dos sites de templates ([aiprompts.cloud](https://aiprompts.cloud/workflow-templates-for-creating-micro-drama-episodes-with-ll) / [descript.live](https://descript.live/microdrama-engines-how-to-build-a-template-for-episode-at-sc)); o resumo da busca não deixou claro qual dos dois sites é a origem exata.
- Prática chinesa: um episódio de 1–2 min tem "pelo menos 1 pequeno conflito + 1 pequeno 爽点 (momento de catarse/satisfação), sem planos desperdiçados". Um episódio de 2–3 min tem 1 conflito central + 1 foreshadowing. A estrutura rítmica é a mesma para 90 s, 2–3 min e 5 min, apenas escalada; o autor diz ter dissecado mais de 100 dramas verticais com mais de 100 milhões de views ([163.com](https://c.m.163.com/news/a/L30RCS1005340TH8.html)).
- 黄金三秒 ("três segundos de ouro"): se os primeiros 3 s não despertam curiosidade, o espectador desliza. Por isso a informação de maior tensão ou conflito vai para a frente ([TMTPost](https://www.tmtpost.com/4842345.html)). É uma regra de vídeo curto aplicada aos dramas.

**Paywall e monetização**
- O episódio do paywall é "o mais importante da temporada". Recomenda-se revelar só metade da grande revelação nele; ele cai por volta do ep. 10, e depois dele cada episódio mantém um cliffhanger menor ([Bookishelf](https://www.bookishelf.com/?p=39303)).
- Paywall por volta do ep. 11 ([Lab Thoughts](https://labthoughts.substack.com/p/two-minute-titans-the-business-model)). As grandes revelações ficam 1–2 episódios depois do paywall, e no limiar se faz uma pergunta em vez de responder ([Jenova](https://www.jenova.ai/en/resources/microdrama-screenwriter-ai)).
- O guia de preços da própria ReelShort fala em 5 a 12 episódios grátis. Uma contagem da GASP aponta 9 episódios grátis típicos tanto na ReelShort quanto na DramaBox. Anúncios desbloqueiam cerca de 6 episódios em 24 h. A ReelShort desenha narrativas que fisgam nos episódios 5 a 8, antes do paywall. O modelo é híbrido: moedas por episódio mais passe semanal ([resumo de busca: Axios / ppc.land / ScreenWeaver e outros](https://ppc.land/microdrama/)).
- A humilhação dos 3 primeiros episódios vem pareada com um segredo que o protagonista guarda até o paywall ([ScreenWeaver – tropes](https://www.screenweaver.ai/blog/short-drama-tropes)).

**Tropos**
- Bilionário secreto ("The Double Life of My Billionaire Husband"), lobisomem ("Fated to My Forbidden Alpha"), identidade oculta ("My Secret CEO Husband") e vingança de divórcio ("Never Divorce a Secret Billionaire Heiress") ([ScreenWeaver](https://www.screenweaver.ai/blog/short-drama-tropes)).
- Bilionários que resgatam mulheres de parceiros abusivos, identidades ocultas, heranças roubadas e "mafia bad boys" ([ppc.land](https://ppc.land/microdrama/); [The Wrap](https://www.thewrap.com/vertical-short-dramas-industry-explained-8-billion-business/)).
- Na China, produtores pedem ao LLM o primeiro rascunho e depois "como colocar mais 爽点 e reviravoltas" ([woshipm](https://www.woshipm.com/ai/6484731.html)).
- Risco regulatório na China: a NRTA iniciou uma campanha de dois meses contra AI短剧 de baixa qualidade ou vulgares. A Hongguo removeu mais de 10.000 dramas (de IA e live-action) em outubro ([SCMP](https://www.scmp.com/economy/china-economy/article/3376556/china-tells-platforms-rein-vulgar-and-repetitive-microdramas-algorithmic-addiction); resumo de busca).

### Inferences
- **Template por episódio de cerca de 90 s, sintetizado das fontes acima:** 0–3 s gancho visual/verbal (tapa, revelação, frase de humilhação). Até cerca de 12 s, o contexto mínimo por meio de conflito. De 12 a 55 s, atrito e escalada. De 55 a 80 s, o pico (爽点 ou reviravolta). De 80 a 90 s, o cliffhanger cortado uma batida antes da resolução.
- **Arco de temporada (60–80 eps):** eps 1–3 trazem humilhação e o segredo plantado. Eps 4–9 trazem pequenos 爽点 e a escalada. Ep. 9–12 é o paywall com meia revelação. Eps 12–14 entregam a grande revelação. Seguem ciclos de "humilhação → contra-ataque" a cada 5–10 eps e o clímax/vingança final nos últimos 5–10.
- O paywall deve ser decidido **antes** de escrever os episódios, porque ele determina onde fica o segredo central.

### Gaps
- Não encontrei guias oficiais de roteiro da ReelShort/DramaBox/Hongguo. Os números de paywall vêm de blogs e de contagens de terceiros, e diferem entre si (5–12 episódios grátis).
- Nenhum texto foi lido na íntegra (fetch bloqueado). A StudioBinder ("micro drama script") pareceu relevante, mas não pôde ser lida.

## 2. Exemplos de prompts/templates para roteiro e shot list com LLMs (Qwen etc.)

### Takeaway
O padrão documentado é **"bible-first"**. Primeiro se trava a bíblia da série (logline, 3 protagonistas com objetivo e falha, até 4 locações com notas de luz, regras de continuidade). Depois um prompt gera o episódio em **JSON com batidas cronometradas**, e um segundo prompt converte esse JSON num **shot list JSON** (enquadramento, duração, movimento, assets). Não existe template canônico. Para o Qwen especificamente não achei prompts publicados de micro drama; existem pipelines multiagente Qwen+Wan de hackathon.

### Cited Findings
- Bíblia de uma página: título e tropos do gênero, logline, 3 protagonistas com objetivos e falhas, até 4 locações recorrentes com notas de iluminação, template de episódio e regras rígidas de continuidade ([resumo de busca: aiprompts.cloud / descript.live / instruction.top](https://aiprompts.cloud/workflow-templates-for-creating-micro-drama-episodes-with-ll)).
- Prompt de roteiro: "6–10 batidas, 45–60 s, JSON puro com chaves 'hook', 'beat_1', …". Outro pede um episódio de 90 s com o esqueleto Hook 0–12 / Friction 12–55 / Spike 55–80 / Button 80–90 ([mesmo conjunto de fontes](https://descript.live/microdrama-engines-how-to-build-a-template-for-episode-at-sc)).
- Shot list em JSON com dados do quadro, durações, movimento e assets necessários (ator, props, B-roll), gerado por um prompt LLM a partir do JSON do roteiro ([mesmo conjunto](https://aiprompts.cloud/workflow-templates-for-creating-micro-drama-episodes-with-ll)).
- Repositório open source **Microdrama-Continuity-Fact-Extraction**: constrói uma Series Bible canônica, detecta contradições entre episódios e as classifica com LLM. Os prompts ficam em arquivos separados (um de extração, outro de julgamento), e a chamada usa JSON mode ([GitHub](https://github.com/amankumar5345/Microdrama-Continuity-Fact-Extraction)).
- Pipelines Qwen: "Rexgent / AI Showrunner" é multiagente (romance web → short drama), feito para o Qwen Cloud Hackathon e rodando ponta a ponta com Qwen + Wan no DashScope com uma única API key ([Medium](https://medium.com/@ooiruizhe/building-rexgent-with-qwen-cloud-an-ai-showrunner-for-short-dramas-7e6a28fec339); [GitHub MsNan/qwen-hackathon](https://github.com/MsNan/qwen-hackathon)).
- O **LumenX Studio** da Alibaba integra Qwen (análise de roteiro) e Wanx (visual), é local-first e tem licença MIT. O **Shortify AI** (MIT) gera de uma linha de texto um episódio completo em 1080p ([awesome-ai-short-drama](https://github.com/charliewwdev/awesome-ai-short-drama)).
- Pipeline chinês gratuito "剧本→分镜→角色→生图→视频→配音→对口型→成片" (roteiro → storyboard → personagens → imagens → vídeo → dublagem → lip sync → corte final) ([GitHub kelly11139/ai-short-drama-pipeline](https://github.com/kelly11139/ai-short-drama-pipeline)).
- Na China se usam prompts de IA para "adaptar romance em short drama" ([woshipm](https://www.woshipm.com/?p=6260720)).
- **Qwen 4:** o Qwen4-Max foi lançado em 16/11/2026 no QwenCloud (Token Plan/API) ([Alibaba Cloud press release](https://www.alibabacloud.com/press-room/alibaba-unveils-qwen4-max)). Relatos falam em 2,4 trilhões de parâmetros ([HPCwire](https://www.hpcwire.com/aiwire/2026/11/16/alibaba-releases-qwen4-max-with-2-4-trillion-parameters/)). As datas dos modelos open-weight não foram especificadas, e um relato menciona licença customizada em vez de Apache 2.0 ([The New Stack](https://thenewstack.io/qwen4-max-alibaba-open-weights/?p=22843746)). Não achei nenhuma fonte sobre o uso do Qwen 4 para roteiro de short drama.

### Inferences (templates construídos por mim a partir dos padrões acima; não são citações)
- **Prompt 1, bíblia da série (Qwen4-Max ou Qwen3 com JSON mode):** "Você é showrunner de micro dramas verticais no estilo ReelShort. Gere em JSON: `title`, `genre_tropes[]`, `logline`, `paywall_episode` (8–12), `central_secret`, `characters[]` {name, age, role, goal, flaw, secret, visual_anchors[3], voice_profile}, `locations[≤4]` {name, lighting}, `season_arc[]` {ep_range, beat}, `continuity_rules[]`. Total: N episódios de 90 s."
- **Prompt 2, episódio:** "Usando a BÍBLIA abaixo e o resumo do ep. anterior, escreva o ep. K em JSON: `hook` (0–3 s, uma linha de impacto), `beats[]` {t_start, t_end, action, dialogue[{char, line ≤12 palavras}], emotion}, `shuang_point`, `cliffhanger` (cortar uma batida antes da resolução). Máximo de 2 locações e 3 personagens em cena." As falas curtas facilitam o lip sync (ver seção 5).
- **Prompt 3, shot list:** "Converta o JSON do episódio em `shots[]` {id, duration_s (3–8), framing (CU/MCU/MS/WS), camera_move, characters[], location, image_prompt (incluindo os visual_anchors literais), video_prompt, dialogue_line, sfx, needs_lipsync}." A seção 5 recomenda repetir as âncoras visuais verbatim.
- **Prompt 4, QA de continuidade:** um juiz LLM compara cada episódio com a bíblia (padrão do repo Microdrama-Continuity).

### Gaps
- Não há templates oficiais da Alibaba/Qwen para micro drama, nem benchmarks de qualidade de roteiro do Qwen 4 contra GPT/Claude.

## 3. Pipelines documentados, tempo e custo por episódio

### Takeaway
A China industrializou o formato em 2026. Depois do Seedance 2.0 (fev/2026), o Q1 teve cerca de 120 mil microdramas, com 95% gerados por IA segundo a mídia estatal. Uma série passou a levar de 3 a 10 dias com menos de 10 pessoas. Os custos vão de cerca de ¥3.000 a ¥100.000 por série, ou de "algumas centenas de yuan" a ¥1.000 por minuto no padrão, e de ¥10–20 mil por minuto em projetos premium. No Ocidente, estúdios cobram de US$ 300 a 1.300 por episódio de 1–2 min, com gasto de geração pura de US$ 15–80. O maior custo real na China é a mídia paga (cerca de 70%), não a produção.

### Cited Findings
**China**
- "How AI Took Over China's Micro-Drama Industry in 90 Days": o Seedance 2.0 substituiu muitos dramas live-action, com custo abaixo de ¥20.000 e demissões em Hengdian ([Caixin Global](https://www.caixinglobal.com/2026-06-01/cover-story-how-ai-took-over-chinas-micro-drama-industry-in-90-days-102449814.html)).
- Baseline live-action em 2025: 1 semana de pré-produção, 3–5 dias de filmagem, equipe de cerca de 40 pessoas, ¥300–400 mil. Em IA: menos de 10 pessoas e menos de ¥100 mil, alguns abaixo de ¥20 mil ([Caixin](https://www.caixinglobal.com/2026-06-01/cover-story-how-ai-took-over-chinas-micro-drama-industry-in-90-days-102449814.html)). EastFrontier, citando a Caixin, fala em 3–7 dias com menos de 10 pessoas ([EastFrontier](https://eastfrontier.com/2026/06/02/how-ais-rise-is-reshaping-chinas-micro-drama-industry-bytedances-seedance-2-0-sparks-a-creative-revolution/)).
- O exemplo "Zombie Scavenger" foi feito com Seedance 2.0 em 10 dias por ¥3.000 (Caixin, via resumo de busca).
- Preço de geração (DataEye): Seedance 2.0 a cerca de ¥0,6/s em 720p e ¥1,5/s em 1080p (resumo de busca; [EastFrontier](https://eastfrontier.com/2026/06/02/how-ais-rise-is-reshaping-chinas-micro-drama-industry-bytedances-seedance-2-0-sparks-a-creative-revolution/)). Outra estimativa fala em "cerca de ¥1 por segundo" ([CNN](https://www.cnn.com/2026/08/22/style/short-drama-ai-china-intl-hnk), resumo).
- O preço do AI短剧 padrão caiu de ¥5.000/min para algumas centenas de yuan/min em seis meses (queda acima de 90%); projetos customizados premium ficam em ¥10–20 mil/min (CCTV Finance via [Eastmoney](https://finance.eastmoney.com/a/202609073866462596.html)).
- Custo de produção de cerca de ¥1.000/min para uma série de cerca de 100 min. A AI漫剧 da 灵矩动漫 custava perto de ¥15.000/min em 2024 e cerca de ¥1.500/min em março de 2025 ([Yicai](https://www.yicai.com/news/103084978.html)).
- Uma série realista de 60 episódios de 2 min custa cerca de ¥150 mil só em computação + 抽卡 (o processo de gerar várias tentativas e escolher a melhor) + renderização, sem mão de obra. Antes do Seedance 2.0, uma série de qualidade exigia 10 pessoas por mais de 45 dias ([Tencent News](https://news.qq.com/rain/a/20260422A07P2Z00), via resumo).
- A compra de tráfego responde por cerca de 70% do custo total da cadeia (análise citada pelo 财联社, via resumo; [Sina](https://t.cj.sina.com.cn/articles/view/1786788815/6a803bcf0010bbwby)).
- NYT via C21: produtores chineses fecham temporadas a cerca de US$ 30 por minuto finalizado ([C21Media](https://www.c21media.net/news/ai-slashing-cost-of-microdrama-production-in-china-to-30-per-minute/)).
- Escala: mais de 120 mil microdramas no Q1, 95% por IA (mídia estatal); uma contagem posterior da indústria dá 64% de IA no Q2, com o live-action se recuperando. A Hongguo (ByteDance) cancelou contratos garantidos com empreiteiras live-action médias em fevereiro (resumo de busca; [CNN](https://www.cnn.com/2026/08/22/style/short-drama-ai-china-intl-hnk); [Caixin](https://www.caixinglobal.com/2026-06-01/cover-story-how-ai-took-over-chinas-micro-drama-industry-in-90-days-102449814.html)). Atenção: os percentuais de 95% e 64% vêm de contagens diferentes.
- Empresas chinesas de AI短剧 têm dificuldade de lucrar apesar do custo baixo ([Memesita](https://www.memesita.com/chinese-ai-micro-drama-companies-struggle-with-profitability-despite-low-costs/)). A barreira de entrada caiu, mas a barreira de sobrevivência subiu ([Sina](https://t.cj.sina.com.cn/articles/view/1786788815/6a803bcf0010bbwby)).

**Ocidente**
- A invideo documenta US$ 1.000 por episódio all-in, com 3 pessoas em 3 dias e episódios de 1,5–2 min. É estudo de caso do próprio fornecedor ([invideo](https://invideo.io/blog/ai-micro-drama-cost/); ressalva da [SinCoSphere](https://sincosphere.com/learn/ai-short-drama-cost/)).
- A Lume cobra US$ 400–1.200 por episódio de 1–2 min e estima o live-action americano em US$ 150–300 mil por temporada, ou cerca de US$ 2–4 mil por episódio ([Lume](https://lume-studio.ai/blog/micro-drama-production-cost)). A ReelShow cobra US$ 300–900 por 90 s ([ReelShow](https://reelshowstudio.com/blog/ai-micro-drama-cost/)). A calculadora da Plot Party dá US$ 524 por episódio in-house e US$ 1.310 com agência ([Plot Party](https://plotparty.ai/tools/microdrama-budget-calculator)). A Ogun dá US$ 150–500 all-in, sendo US$ 15–80 só de geração ([Ogun](https://ogunstudios.com/blog/ai-short-drama-production-cost)). A Lollipop fala em US$ 7–20 por episódio num caso de webtoon para drama ([Lollipop](https://www.lollipop.im/blog/ai-short-drama-industry-data-report-2026/)).
- "O número que decide a conta é a taxa de retry, não o preço por segundo do modelo" ([ScreenWeaver](https://www.screenweaver.ai/blog/short-drama-production-cost)). Pela matemática da aliteq com o Higgsfield, um episódio de 90 s tem cerca de 18 clipes, com 3–5 takes por clipe utilizável: 1.890–3.150 créditos, ou cerca de US$ 93–155 no plano Plus ([aliteq](https://aliteq.com/how-to-make-an-ai-micro-drama)).
- Plataformas: a Holywater mantém o MyDrama (com atores; IA só para dublagem e legendas) e o MyMuse (só IA), com meta de 100 séries de IA por mês em 2026. A conversão em assinante relatada pela empresa é de 23,6% no MyMuse contra 23,9% no MyDrama. A Fox comprou participação em outubro. A ReelShort (CEO Joey Jia) adota modelo híbrido: sala de roteiristas sem IA para conceitos e IA para VFX. A Owl & Co estima que dramas de IA passaram de 3% dos lançamentos fora da China no Q1/2026 para cerca de 2/3 no Q3. Fontes secundárias: [The Wrap](https://www.thewrap.com/vertical-short-dramas-industry-explained-8-billion-business/), [Wikipedia – My Drama](https://en.wikipedia.org/wiki/My_Drama), [Axios](https://www.axios.com/2026/11/30/microdramas-ai-generated-china-tv-tiktok).

### Inferences
- **Orçamento típico por episódio de 90 s:** cerca de 18 planos de 5 s, ou 90 s úteis, multiplicados por 3–5 tentativas, dão 270–450 s gerados. Ao preço DataEye do Seedance em 1080p (¥1,5/s), isso fica em cerca de ¥400–680 de vídeo, mais imagens, voz e música. Esse cálculo é coerente com "algumas centenas de yuan por minuto".
- **Tempo:** para um criador solo, 1 episódio por dia é plausível com APIs comerciais. Com estúdio de menos de 10 pessoas, saem 60–80 eps em 3–10 dias (Caixin).

### Gaps
- Não há dados auditados de custo/tempo para pipelines 100% locais Qwen/Wan por episódio, nem números verificados de ROI por série. A matéria da Caixin não foi lida na íntegra.

## 4. Ferramentas (consistência, lip sync, edição) e Qwen/Wan open source vs Kling/Veo/Seedance/Hailuo

### Takeaway
Nas plataformas comerciais, o **Seedance 2.0** lidera em consistência multi-plano e gera lip sync no mesmo passe. O **Kling 3.0** tem sistema de múltiplas referências, planos de até cerca de 15 s e bom diálogo entre vários personagens. O **Veo 3.1** é forte em precisão de lip sync com áudio nativo. O **Hailuo 2.3** é forte em rostos e microexpressões, mas tem áudio nativo limitado e teto de 1080p. No open source, o stack documentado é **ComfyUI + Qwen-Image / Qwen-Image-Edit (keyframes, com LoRA de personagem) + Wan 2.2 I2V (movimento) + InfiniteTalk (lip sync)**. Ele é mais barato e controlável, mas a deriva de identidade entre cenas continua sendo um problema aberto. Wan 2.5/2.6/2.7 e Qwen Image 2.0 aparecem como API hospedada, e não confirmei pesos abertos.

### Cited Findings
- O Seedance 2.0 lidera em física e consistência multi-plano. O Kling 3.0 tem multi-referência (que o Seedance não teria). O Veo 3.1 usa imagens de referência com menos controle e tem lip sync "best-in-class" com áudio integrado. O Kling 3.0 é mais nítido em diálogo de múltiplos personagens. O Seedance faz lip sync em nível de fonema em 8+ idiomas. O Kling é o melhor para planos cinematográficos multi-shot de 15 s ([3DAIStudio](https://www.3daistudio.com/blog/best-ai-video-generator-2026); [Pixo](https://pixo.video/blog/seedance-vs-veo-vs-kling); [aivideobootcamp](https://aivideobootcamp.com/blog/seedance-vs-kling-vs-veo-2026/)). As comparações são de blogs e se contradizem (por exemplo, limite do Kling de 15 s contra 120 s).
- Hailuo 2.3: foco em rostos e microexpressões, áudio nativo "não" ou "parcial", máximo de 1080p ([TokenMix](https://tokenmix.ai/blog/hailuo-2-3-video-review-2026)).
- Template oficial do ComfyUI para lip sync com Wan 2.1 InfiniteTalk (imagem + áudio → boca sincronizada), usando os nós ComfyUI-WanVideoWrapper e de separação de áudio ([Comfy.org](https://www.comfy.org/workflows/templates-wan2_1_infinitetalk_music-1eab7aa23f6a/)).
- O InfiniteTalk usa janela de contexto deslizante de 81 frames para manter consistência. Combinado com Wan 2.2 Animate (V2V), o modelo precisa casar com a variante (GGUF com GGUF) ([infinitetalk.org](https://infinitetalk.org/infinitetalk-wan-animate)).
- Problema relatado: o Wan 2.2 I2V não tem condicionamento por LoRA de personagem nem por referência, só o keyframe único, e por isso deriva. Empilhar duas LoRAs de rosto fundiu os rostos em planos de grupo. O workaround foi gerar o keyframe sem LoRA e aplicar LoRAs por rosto num pós-passe com detecção facial ([DEV Community](https://dev.to/rajat_kumar_886f5760ae172/need-help-character-consistency-in-1-min-multi-scene-pipeline-qwen-image-edit-wan-22-i2v-1dj1)).
- Pipeline local: ComfyUI + Qwen-Image + Wan2.2 + OpenCV + FFmpeg, com quality gates ([GitHub weinx001/local-ai-video-pipeline](https://github.com/weinx001/local-ai-video-pipeline)). A Atlas Cloud lista Wan 2.2/2.5/2.6/2.7 e Qwen Image 2.0 como API, com o Wan 2.6 criando uma história multi-shot a partir de um único prompt ([Atlas Cloud](https://www.atlascloud.ai/providers/qwen-wan)).
- Muitos projetos "open source" de Qwen/Wan dependem de nuvem (DashScope, muapi.ai) ([awesome-ai-short-drama](https://github.com/charliewwdev/awesome-ai-short-drama)).
- Pesquisa: "Découpage", controle audiovisual diretorial para vídeo multi-shot longo ([arXiv 2611.18866](https://arxiv.org/pdf/2611.18866)).

### Inferences
- **Divisão prática de ferramentas:** LLM (Qwen4-Max ou Qwen3 local) para bíblia, roteiro e shot list. Qwen-Image(-Edit) ou um gerador de imagem com referência para character sheets e keyframes. Seedance 2.0 ou Kling 3.0 para planos com consistência; Veo 3.1 ou Kling para diálogo; Wan 2.2 local para B-roll e planos sem fala (custo marginal perto de zero). InfiniteTalk ou o lip sync da própria plataforma. CapCut para edição rápida e legendas automáticas; DaVinci Resolve para cor e mixagem. Os papéis de CapCut e DaVinci são inferência minha, sem fonte nesta pesquisa.
- **Open source vs comercial:** o local troca dinheiro por tempo de GPU e mão de obra técnica (ComfyUI). O comercial (Seedance, Kling) reduz retries de consistência, que são o principal fator de custo segundo a ScreenWeaver.

### Gaps
- Não achei fontes sobre CapCut/DaVinci, legendas, música e ElevenLabs específicas para micro drama. Também não confirmei se o Wan 2.5+ tem pesos abertos, nem encontrei benchmarks independentes entre os modelos.

## 5. Armadilhas comuns (deriva de personagem, rostos uncanny, sincronia de áudio) e soluções

### Takeaway
A consistência entre episódios é o problema mais difícil. Soluções documentadas: travar character/reference sheets; repetir verbatim 2–3 atributos-âncora em todo prompt, em vez de super-especificar; usar modelos com multi-referência ou consistência nativa; evitar close-ups com falas longas, perfis e falas rápidas; dividir falas em takes curtos; manter tabela de perfis de voz por personagem. Há também riscos legais de uso de rostos reais e riscos regulatórios.

### Cited Findings
- A consistência é o problema mais difícil, e as correções nem sempre se sustentam numa cena de 60 s. Super-especificar sai pela culatra: o recomendado são 2–3 atributos-âncora repetidos verbatim em todo prompt, com reference sheets travadas ([resumo de busca: OutlierKit / Morphic / qwe.edu.pl](https://outlierkit.com/resources/ai-tools-vertical-micro-drama-2026/)).
- O guia de lip sync da Runway aponta ângulos laterais, fala rápida e close-ups como os casos mais difíceis. Takes com várias falas estouram o lip sync e amplificam a deriva. Soluções: cortar mais apertado ou angular para longe da boca em falas longas, e usar modelo com diálogo nativo ([Morphic](https://morphic.com/resources/how-to/lip-sync-a-character)). O Seedance 2.0 faz lip sync no mesmo passe do vídeo; outros exigem ferramenta separada depois ([resumo de busca](https://morphic.com/resources/how-to/create-high-quality-microdramas)).
- Escrever falas pensando em lip sync e dublagem por IA ([ArtlangsTV](https://artlangstv.com/news-detail/how-to-write-natural-lip-sync-scripts-that-keep-ai-dubbing-tight-in-short-form-drama)).
- Montar uma tabela de perfil de voz por personagem e checar tom e ritmo entre episódios. Arquétipos recorrentes se beneficiam de contrações, vocabulário e ritmo próprios ([Arcloop](https://arcloop.ai/handbook/en-US/multi-character-voiceover-consistency)).
- No Wan 2.2, a fusão de rostos ao empilhar LoRAs se resolve com um pós-passe de LoRA por rosto via detecção facial ([DEV Community](https://dev.to/rajat_kumar_886f5760ae172/need-help-character-consistency-in-1-min-multi-scene-pipeline-qwen-image-edit-wan-22-i2v-1dj1)).
- Risco legal: o drama de IA "The Peach Blossom Hairpin" (Hongguo) foi acusado de usar rostos de pessoas reais sem consentimento ([TechXplore](https://techxplore.com/news/2026-04-ai-drama-accused.html)).
- Risco regulatório: campanha da NRTA e remoções em massa pela Hongguo ([SCMP](https://www.scmp.com/economy/china-economy/article/3376556/china-tells-platforms-rein-vulgar-and-repetitive-microdramas-algorithmic-addiction)). A Hongguo também elevou os padrões de produção para dramas de IA (resumo de busca).

### Inferences
- **Checklist anti-deriva:** (1) character sheet com frente, 3/4, perfil e corpo inteiro, mais uma LoRA ou referência por personagem; (2) âncoras visuais fixas no JSON da bíblia, injetadas automaticamente em cada image_prompt; (3) gerar keyframes primeiro (I2V em vez de T2V); (4) limitar personagens por plano; (5) usar um juiz LLM/visual para QA de continuidade; (6) orçar 3–5 takes por plano.
- **Áudio:** gerar a voz antes do vídeo (áudio-first) e usar falas de no máximo cerca de 12 palavras por plano, o que alinha com o problema dos takes multi-fala.
- **Publicação:** formato 9:16, legendas queimadas (muita gente assiste sem som), e episódios grátis até o paywall nas plataformas ou trechos no TikTok/Reels como funil. Isso é inferência; não encontrei fonte específica sobre o fluxo de publicação.

### Gaps
- Não achei tutoriais verificados de criadores do YouTube/TikTok com métricas reais, nem fontes sobre música e licenciamento, CapCut, DaVinci ou ElevenLabs no contexto de micro drama. O fetch bloqueado impediu ler guias completos.
