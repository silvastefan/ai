# Qwen 4 (Alibaba) — situação em dezembro de 2026

> Nota metodológica: nesta sessão o WebFetch estava bloqueado pela rede (hosts como thestandard.com.hk, wikipedia.org e cellcog.ai não resolveram). Todas as informações abaixo vêm de **trechos de resultados de busca** (WebSearch), não da leitura integral das páginas. As páginas oficiais (qwen.ai/blog?id=qwen4-max, blog da Alibaba Cloud, huggingface.co/blog/qwen4) apareceram nos resultados, mas não foram lidas por completo. Os números (benchmarks, preços, datas) devem ser tratados como "reportados" e conferidos na fonte primária antes de publicação. O usuário escreveu "Qween 4"; o nome correto é **Qwen 4 / Qwen4**.

## 1. O Qwen 4 foi lançado? Quando, quais variantes e quais modalidades?

### Takeaway
Sim, o Qwen 4 existe e foi lançado parcialmente: o **Qwen4-Max** (proprietário, só via API/nuvem) saiu em 16/11/2026, depois de uma prévia aberta em 11/11/2026, e o **Qwen4-35B-A3B** (open weights, Apache 2.0) saiu em 3–4/12/2026. Ambos são MoE, recebem texto, imagem e vídeo como entrada, geram texto e têm contexto de cerca de 1M de tokens. Qwen4-Plus, Qwen4-Flash e um Qwen4-27B ainda não têm data anunciada.

### Cited Findings
**Qwen4-Max (flagship fechado)**
- Lançado em 16/11/2026; especificações relatadas: MoE de 2,4 trilhões de parâmetros com 71B ativos, contexto de 1M — [MarkTechPost, 16/11/2026](https://www.marktechpost.com/2026/11/16/alibaba-qwen4-max-release/)
- Anúncio oficial: "Qwen4-Max: Your New Teammate Has Arrived" — [Blog Qwen](https://qwen.ai/blog?id=qwen4-max); [Blog Alibaba Cloud: "One Flagship for Complex Work, at a Price That Scales"](https://www.alibabacloud.com/blog/qwen4-max-one-flagship-for-complex-work-at-a-price-that-scales_603806) (vistos só nos resultados de busca)
- Prévia limitada abriu em 11/11/2026, com acesso por duas semanas — [TechJournal](https://techjournal.org/qwen4-max-preview-launches); uma fonte diz que a prévia foi encerrada em 25/11 — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-release-date-what-is-known-how-to-prepare-2026)
- Entrada: texto, imagem e vídeo; saída: texto. Uma fonte cita vídeo de até 2 h / 2 GB e imagens de até 16 MP — [AccessAllGPT](https://www.accessallgpt.com/research/qwen4-max-launch-million-token-vision-api-pricing); [Novita AI](https://blogs.novita.ai/qwen4-max-on-novita-ai-launch-pricing/)
- Contexto: 1.000.000 de tokens nominais (a Novita exibe 977K). **Saída máxima em conflito:** a ficha da Alibaba fala em 262.144 tokens (raciocínio + resposta somados); a MarkTechPost fala em 393K; a Novita, em 384K — [Novita AI](https://blogs.novita.ai/qwen4-max-on-novita-ai-launch-pricing/); [MarkTechPost](https://www.marktechpost.com/2026/11/16/alibaba-qwen4-max-release/)
- Uma fonte cita ainda 328B de parâmetros de "N-gram Embedding" — [Shattered.io](https://shattered.io/alibaba-qwen4-max-2-4-trillion-parameters-60-percent-lower-task-cost/)
- Foco em agentes: execução de tarefas longas, uso de ferramentas profissionais, demonstração de agente rodando 48 h seguidas, raciocínio configurável — [Blog Alibaba Cloud](https://www.alibabacloud.com/blog/qwen4-max-one-flagship-for-complex-work-at-a-price-that-scales_603806); [Shattered.io](https://shattered.io/alibaba-qwen4-max-2-4-trillion-parameters-60-percent-lower-task-cost/)
- Apenas hospedado (QwenCloud API, Token Plan, Qwen Studio, QwenWork, Qoder); sem pesos abertos — [AI-TLDR](https://ai-tldr.dev/models/qwen4-max/); [MarkTechPost](https://www.marktechpost.com/2026/11/16/alibaba-qwen4-max-release/)

**Qwen4-35B-A3B (primeiro modelo aberto do Qwen 4)**
- Post da Hugging Face "Welcome Qwen 4: Cutting-edge intelligence on-device", publicado em 04/12/2026 — [Hugging Face Blog](https://huggingface.co/blog/qwen4); [Voicevox (data no URL)](https://voicevox.ai/news/welcome-qwen-4-cutting-edge-intelligence-on-device-2026-12-04)
- **Data em conflito:** anúncio em 04/12/2026 segundo uma fonte; publicado no Hugging Face em 03/12 segundo outra — [Tech Research Online](https://techresearchonline.com/news/qwen4-open-weight-model/); [Superpower Daily](https://superpowerdaily.com/posts/alibaba-releases-open-qwen4-model-with-million-token-context-and-local-builds)
- MoE com cerca de 35B parâmetros totais e cerca de 3B ativos (uma análise diz 3,8B ativos, mais cerca de 20,5B em embeddings n-gram por camada, o que dá cerca de 56B no total) — [DEV Community](https://dev.to/zealot2002/qwen4-is-on-device-with-a-1m-token-window-the-official-architecture-still-draws-a-narrower-line-51fp)
- Nativamente multimodal: entrada de texto, imagem e vídeo (vídeo amostrado a 2 fps), saída de texto, contexto de 1M de tokens — [MediaRelease](https://mediarelease.co/us/mr03499-welcome-qwen-4-cutting-edge-intelligence-on-device-03122026.html); [i6eal.de](https://i6eal.de/en/newsroom/qwen4-on-device-intelligence-hugging-face/); [AI Weekly](https://aiweekly.co/alerts/alibaba-releases-qwen4-35b-a3b-multimodal-moe-for-on-device)
- Checkpoints em BF16, FP8, GGUF e oMLX; cada checkpoint traz um drafter MTP (Multi-Token Prediction) de 1 camada — [i6eal.de](https://i6eal.de/en/newsroom/qwen4-on-device-intelligence-hugging-face/); [resultados agregados, ver Hugging Face Blog](https://huggingface.co/blog/qwen4)
- O rótulo "on-device" é contestado: as receitas de referência miram uma única H200 para o checkpoint BF16 — [DEV Community](https://dev.to/zealot2002/qwen4-is-on-device-with-a-1m-token-window-the-official-architecture-still-draws-a-narrower-line-51fp)

**Ainda não lançados**
- Qwen4-Plus, Qwen4-Flash e Qwen4-27B não têm data — [StealthModels](https://stealthmodels.com/qwen-4); [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-release-date-what-is-known-how-to-prepare-2026)

**Contexto: gerações anteriores em 2026 (a linha do tempo explica por que "Qwen 4" demorou)**
- Qwen3.5: 16/02/2026, flagship aberto Qwen3.5-397B-A17B, com os modelos médios 27B, 35B-A3B e 122B-A10B em 24/02/2026; todos os pesos abertos sob Apache 2.0 — [Alibaba Group](https://www.alibabagroup.com/document-1960233590314762240); [VentureBeat](https://venturebeat.com/technology/alibabas-new-open-source-qwen3-5-medium-models-offer-sonnet-4-5-performance); [Simon Willison](https://simonwillison.net/2026/Feb/17/qwen35/)
- Qwen3.6-Plus: 02/04/2026; Qwen3.6-35B-A3B aberto em 16/04 e Qwen3.6-27B em 22/04 — [Alibaba Cloud press](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen3-6-plus-to-accelerate-agentic); [Digital Applied](https://www.digitalapplied.com/blog/qwen-closed-flagship-pivot-open-weight-retreat-2026)
- Qwen3.7-Max (20/05/2026) e Qwen3.7-Plus (01/06/2026), ambos proprietários — [Releasebot](https://releasebot.io/updates/qwen)
- Qwen3.8: prévia na WAIC em 19/07/2026; Qwen3.8-Max em 02/08; pesos abertos do Qwen3.8-2.4T-A95B em 12/08 e do Qwen3.8-27B em 14/08; Qwen3.8-Flash-Next (multimodal MoE, "prévia da arquitetura do Qwen4") em 28/08; Qwen3.8-LiveTranslate em 18/09 — [GitHub QwenLM/Qwen3.8](https://github.com/QwenLM/Qwen3.8); [The New Stack](https://thenewstack.io/qwen38-flash-previews-qwen4/)
- Análise de julho de 2026 aponta um "pivô" da Alibaba para flagships fechados, com recuo nos pesos abertos — [Digital Applied](https://www.digitalapplied.com/blog/qwen-closed-flagship-pivot-open-weight-retreat-2026)

### Inferences
- O padrão da Alibaba se repete no Qwen 4: o flagship ("Max") fica fechado e pago por API, enquanto modelos menores e médios saem abertos depois. É plausível que o 27B e outros modelos abertos venham nas próximas semanas, mas **isso é especulação**: não há data oficial.
- "Qwen 4" no uso corrente pode se referir tanto ao Qwen4-Max quanto ao Qwen4-35B-A3B; o relatório deve distinguir os dois.

### Gaps
- Não consegui ler a ficha técnica oficial no Hugging Face (Qwen/Qwen4-35B-A3B) nem o post da qwen.ai na íntegra; datas exatas e contagem de parâmetros ativos (3B vs 3,8B) seguem incertas.
- Não encontrei confirmação de entrada ou saída de áudio (versão "Omni") no Qwen 4; até agora só aparecem texto, imagem e vídeo como entrada.

## 2. Benchmarks e comparação com concorrentes (GPT, Claude, Gemini, DeepSeek)

### Takeaway
O Qwen4-Max é forte em tarefas de agente e em parte dos testes de código, e muito barato por tarefa, mas fica atrás dos melhores modelos fechados nos índices gerais. Ele aparece em 9º no Artificial Analysis Intelligence Index, com 43 pontos, contra 65 do Claude Fable 5.2 e 60 do Gemini 4 Carbon. O Qwen4-35B-A3B é competitivo para o seu tamanho.

### Cited Findings
- Artificial Analysis Intelligence Index: Qwen4-Max (xhigh) com 43, em 9º lugar, atrás de Claude Fable 5.2 (65), Gemini 4 Carbon (60), Claude Opus 5.5 (59), GPT-6 Astra (57) e GPT-6.1 Sol (55) — [Trending Topics](https://www.trendingtopics.eu/qwen4-max-alibaba-ranking-en/); [VentureBeat](https://venturebeat.com/technology/alibabas-qwen4-max-cuts-ai-task-costs-but-benchmarks-show-an-uneven-challenge-to-frontier-rivals)
- Outras fontes dão posições diferentes (38º de 81) — [Invide Labs](https://blog.invidelabs.com/qwen4-max-benchmarks-pricing/); [LLM-Stats](https://llm-stats.com/blog/research/qwen4-max-launch)
- Custo por tarefa no índice: US$ 3,27; descrito como "muito verborrágico" (127M de tokens de saída na avaliação, contra mediana de 78,6M) — [VentureBeat](https://venturebeat.com/technology/alibabas-qwen4-max-cuts-ai-task-costs-but-benchmarks-show-an-uneven-challenge-to-frontier-rivals); [LLM-Stats](https://llm-stats.com/blog/research/qwen4-max-launch)
- Agentes: Agents' Last Exam v1.1 com 46,7 (Opus 5.5: 43,4; GPT-6.1 Sol: 42,6); APEX-Agents com 72,1 (Opus 5.5: 73,5; GPT-6.1 Sol: 60,0) — [VentureBeat](https://venturebeat.com/technology/alibabas-qwen4-max-cuts-ai-task-costs-but-benchmarks-show-an-uneven-challenge-to-frontier-rivals); [DataCamp](https://www.datacamp.com/blog/qwen4-max)
- Código: DeepSWE v1.1 com 75,7 (Opus 5.5: 74,2; GPT-6.1 Sol: 75,2); Terminal-Bench 4.0 com 48,5 (Opus 5.5: 59,6; Kimi K3.1: 67,2); ProgramBench com 31,5 (Opus 5.5: 65,0); 6º na arena de web-dev (1.750) — mesmas fontes acima
- DeepSeek: no Vals Index, Qwen4-Max com 63,20% vs DeepSeek V4.1 Flash com 61,26%; no Vibe Code Bench, 86,66% vs 87,73% do DeepSeek V4.1 Flash e 93,77% do Claude Fable 5.2 — [Wokey](https://wokey.ai/models/qwen4-max); [A2Agent](https://a2agent.me/blog/qwen4-max-benchmarks-pricing)
- Alegação da própria Alibaba (teste Work360): custo médio por tarefa caiu de US$ 4,43 (Qwen3.8-Max) para US$ 1,67 (Qwen4-Max), 62% a menos — [LLM-Stats](https://llm-stats.com/blog/research/qwen4-max-launch); [Shattered.io](https://shattered.io/alibaba-qwen4-max-2-4-trillion-parameters-60-percent-lower-task-cost/)
- Qwen4-35B-A3B (números atribuídos à ficha oficial por terceiros): DeepSWE v1.1 com 61,8 (Qwen3.8-Flash-Next: 58,7; Qwen3.8-27B: 42,2); GPQA com 86,9 (Flash-Next: 91,7); Terminal-Bench 4.1 com 21,2 (Flash-Next: 24,2); FrontierCode-AA 2.0 com 16,1 (Flash-Next: 27,1) — [AppDeveloper Magazine](https://appdevelopermagazine.com/qwen-releases-qwen4-35b-a3b/); [Helmcode](https://helmcode.com/posts/qwen4-35b-a3b)
- Teste independente de quantização (ISTA-DASLab): base BF16 com AIME25 = 95,33 e GPQA-Diamond = 88,72; o quant IQ3_XXS mantém cerca de 100% da média — [ISTA-DASLab GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

### Inferences
- Para um usuário final, o Qwen4-Max é uma opção de "quase fronteira" a preço bem menor que os modelos de topo da Anthropic, OpenAI e Google; não é o melhor modelo absoluto.

### Gaps
- Não encontrei posição atual do Qwen 4 no LMArena (Text Arena) nem benchmarks de escrita criativa (por exemplo, EQ-Bench Creative Writing) para o Qwen 4.
- Vários benchmarks citados vêm do gráfico de lançamento da própria Alibaba e de agregadores, que às vezes divergem nos nomes dos modelos e nas versões dos testes.

## 3. Licenciamento e termos de uso comercial

### Takeaway
O Qwen4-35B-A3B é Apache 2.0, com uso comercial permitido. O Qwen4-Max é proprietário: só há acesso por API e pelos produtos da Alibaba, sem pesos públicos.

### Cited Findings
- Qwen4-35B-A3B sob Apache 2.0, disponível no Hugging Face e no ModelScope — [Digg](https://digg.com/tech/5f1qq8u6); [Tech Research Online](https://techresearchonline.com/news/qwen4-open-weight-model/)
- Qwen4-Max: hospedado, sem pesos abertos, sem self-hosting — [MarkTechPost](https://www.marktechpost.com/2026/11/16/alibaba-qwen4-max-release/)
- Precedente: os modelos abertos do Qwen3.5 e o Qwen3.6-27B também saíram sob Apache 2.0 — [VentureBeat](https://venturebeat.com/technology/alibabas-new-open-source-qwen3-5-medium-models-offer-sonnet-4-5-performance); [Digital Applied](https://www.digitalapplied.com/blog/qwen-closed-flagship-pivot-open-weight-retreat-2026)
- Um site afirma que o app Qwen AI é "somente para uso não comercial" (fonte secundária, não verificada) — [Whizi](https://whizi.io/resources/qwen-ai/)

### Gaps
- Não li os Termos de Serviço do Qwen Chat nem do QwenCloud; os direitos sobre conteúdo gerado (roteiros) precisam de verificação direta.

## 4. Como acessar: Qwen Chat, API e execução local (Ollama, vLLM, hardware)

### Takeaway
O Qwen4-Max está disponível por API (QwenCloud/Model Studio, OpenRouter, Novita) e pelos produtos da Alibaba. Não está confirmado se ele já aparece gratuitamente no Qwen Chat. O Qwen4-35B-A3B roda localmente (Ollama `qwen4:35b-a3b`, llama.cpp, vLLM, SGLang, MLX), de forma realista em GPU de 48 GB ou em Mac com 48–64 GB de memória unificada; com quants menores, roda também em 24 GB.

### Cited Findings
- Canais do Qwen4-Max: QwenCloud API, Token Plan, Qwen Studio, QwenWork, Qoder — [AI-TLDR](https://ai-tldr.dev/models/qwen4-max/); também no OpenRouter — [OpenRouter](https://openrouter.ai/qwen/qwen4-max) e na Novita — [Novita AI](https://blogs.novita.ai/qwen4-max-on-novita-ai-launch-pricing/)
- **Qwen Chat (chat.qwen.ai), fontes em conflito:** uma diz que o modelo padrão ainda era o Qwen3.7-Plus e que o Qwen4-Max não estava no seletor sem login no dia do lançamento; outras dizem que ele foi gratuito no Qwen Chat durante a prévia — [Projedefteri](https://projedefteri.com/en/blog/qwen-4-max-price-benchmarks/); [Offloop](https://offloop.org/learn/qwen-4-max-preview-test); [NextBrowser](https://nextbrowser.com/blog/qwen4-max-preview/)
- Suporte desde o primeiro dia ao Qwen4-35B-A3B: transformers, llama.cpp, vLLM, SGLang, MLX, HF Inference Providers e Endpoints — [i6eal.de](https://i6eal.de/en/newsroom/qwen4-on-device-intelligence-hugging-face/)
- Ollama: requer versão 0.40.21 ou superior; `ollama run qwen4:35b-a3b`; o download em 4 bits tem cerca de 36–37 GB; recomenda-se GPU de 48 GB ou Mac de 64 GB. Um relato mostra cerca de 21–22 GB de VRAM numa RTX 4090 com ajustes, e outro, 24 GB de memória unificada no runner MLX — [VDF.ai](https://vdf.ai/blog/qwen-4/); [Flavio Copes](https://flaviocopes.com/qwen4-35b-a3b/); [Eesel](https://www.eesel.ai/blog/qwen-4-35b-a3b)
- Contexto padrão do Ollama: 4k com menos de 24 GiB de VRAM e 32k entre 24 e 48 GiB; para contexto longo, sugere-se `OLLAMA_CONTEXT_LENGTH=64000` — [Apidog](https://apidog.com/blog/run-qwen-4-35b-a3b-locally/)
- Em GPUs de 16–24 GB: GGUF da Unsloth UD-IQ4_XS (cerca de 20,5 GB) com offload de experts — [Atomic Chat](https://atomic.chat/blog/guides/how-to-run-qwen-4-35b-locally)
- Velocidade: 512 tok/s numa RTX 5090 (relato); +22% com o drafter MTP num Apple M5 — [WindowsForum](https://windowsforum.com/news/qwen4-35b-a3b-hits-512-tokens-s-on-rtx-5090-benchmarks-and-windows-setup.455341/); [Hugging Face Blog](https://huggingface.co/blog/qwen4)

### Inferences
- Usar o contexto de 1M localmente é inviável em hardware de consumidor por causa do KV cache; na prática, o contexto longo é viável pela API.

### Gaps
- Status atual do Qwen4-Max no Qwen Chat não confirmado por fonte oficial.

## 5. Preço por milhão de tokens

### Takeaway
Qwen4-Max na API da Alibaba (região Singapura): US$ 1,50 por milhão de tokens de entrada e US$ 4,50 de saída (entrada em cache a US$ 0,075). Isso é cerca de 25% mais barato que o Qwen3.8-Max (US$ 2,00 / US$ 6,00).

### Cited Findings
- US$ 1,50 de entrada / US$ 4,50 de saída por 1M de tokens; entrada em cache a US$ 0,075 — [LLM-Stats](https://llm-stats.com/blog/research/qwen4-max-launch); [Mean CEO](https://mean.ceo/tpost/qwen4-max); [FreakyJolly](https://freakyjolly.com/qwen4-max-guide/)
- Regiões Beijing/Global e Novita: US$ 1,413 / US$ 4,24 — [Novita AI](https://blogs.novita.ai/qwen4-max-on-novita-ai-launch-pricing/); [Invide Labs](https://blog.invidelabs.com/qwen4-max-benchmarks-pricing/)
- OpenRouter: US$ 1,425 / US$ 4,275 — [OpenRouter](https://openrouter.ai/qwen/qwen4-max)
- Cota gratuita: 1M de tokens para contas novas (região Singapura), válida por cerca de 90 dias — [Projedefteri](https://projedefteri.com/en/blog/qwen-4-max-price-benchmarks/)
- Qwen3.8-Max custava US$ 2,00 / US$ 6,00 — [LLM-Stats](https://llm-stats.com/blog/research/qwen4-max-launch)
- Qwen4-35B-A3B: gratuito para baixar e rodar (Apache 2.0) — [Digg](https://digg.com/tech/5f1qq8u6)

### Gaps
- Não acessei a página oficial de preços do Model Studio; não sei se há preços escalonados por faixa de contexto (comum em modelos Qwen anteriores) nem o preço do Qwen4-35B-A3B via API.

## 6. Pontos fortes para escrita criativa e roteiro em português, contexto longo e qualidade multilíngue

### Takeaway
Não encontrei afirmações oficiais da Alibaba sobre escrita criativa ou português específicas do Qwen 4. O ponto forte comprovado para roteiro é o contexto de 1M de tokens, que comporta séries inteiras, bíblias de personagens e episódios anteriores. Há indícios de que o Qwen4-35B-A3B ainda "vaza" chinês ou inglês em textos longos não ingleses, a ponto de a comunidade publicar correções.

### Cited Findings
- Contexto de 1M de tokens tanto no Max quanto no 35B-A3B — [MarkTechPost](https://www.marktechpost.com/2026/11/16/alibaba-qwen4-max-release/); [MediaRelease](https://mediarelease.co/us/mr03499-welcome-qwen-4-cutting-edge-intelligence-on-device-03122026.html)
- A comunidade publicou uma LoRA para o Qwen4-35B-A3B que corrige "vazamento" de chinês simplificado, mistura de escritas e palavras aleatórias em inglês em mais de 60 idiomas, português incluído — [LPFchan LoRA](https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA)
- Um fine-tune comunitário relata 0% de caracteres CJK em 13 idiomas (português incluído) após a correção, mas cerca de 6,6% de palavras soltas em inglês em prompts longos — [nokeepai Unbound](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound)
- Referência oficial anterior: o Qwen3 declarava suporte a mais de 100 idiomas e dialetos e força em escrita criativa e role-play — [Qwen3-4B model card](https://huggingface.co/Qwen/Qwen3-4B); [Qwen3 Technical Report](https://arxiv.org/pdf/2505.09388)
- Pesquisa acadêmica em português ainda faz fine-tuning sobre o Qwen3 para obter melhores resultados — [Bode Reasoning, PROPOR 2026](https://aclanthology.org/2026.propor-1.95.pdf); [Tucano 2](https://arxiv.org/pdf/2603.03543)
- O Qwen4-Max é descrito como "muito verborrágico", o que pode ser bom ou ruim para rascunhos de roteiro — [LLM-Stats](https://llm-stats.com/blog/research/qwen4-max-launch)

### Inferences
- A existência de correções comunitárias sugere que o modelo aberto pode misturar idiomas em português longo; o Max provavelmente é mais robusto, mas não há dados.
- Para micro dramas (episódios curtos e seriados), o contexto de 1M permite manter a continuidade de muitos episódios num só prompt. A qualidade da prosa e dos diálogos em PT-BR deve ser testada diretamente contra Claude, GPT e Gemini.

### Gaps
- Sem benchmarks de escrita criativa (EQ-Bench, Creative Writing v3, LMArena Creative Writing) ou de português (por exemplo, Open PT LLM Leaderboard) para o Qwen 4.
- Sem avaliações independentes de roteiro ou diálogo em PT-BR com o Qwen 4.
