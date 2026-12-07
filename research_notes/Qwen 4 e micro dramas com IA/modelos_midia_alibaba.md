# Modelos de mídia generativa da Alibaba (Wan / Qwen / Tongyi) para micro dramas com IA, situação em dezembro de 2026

> Nota de método: pesquisa feita em 07/12/2026 só com buscas na web. A rede desta sessão bloqueou a leitura direta das páginas (WebFetch) de alibabacloud.com, help.aliyun.com, morphic.com, datanorth.ai e iimagined.ai, então os dados abaixo vêm de trechos de resultados de busca (resumos de páginas oficiais e de terceiros). Antes de orçar, confira os números na documentação oficial. Muitas fontes são blogs ou revendedores com conteúdo de marketing, e isso está sinalizado onde importa.

## 1. Versões mais recentes do Wan: duração, resolução, 9:16, áudio nativo, lip-sync, multi-shot

### Takeaway
O topo da linha em dez/2026 é o **Wan3.0** (lançado em 24/08/2026). É fechado, só via API. Gera até 30 s, em 480p/720p/1080p, com áudio nativo e lip-sync multilíngue, prompts multi-shot tipo storyboard e suporte a 9:16. Antes dele vieram o Wan2.7 (15 s, 1080p, primeiro/último frame, edição por instrução, referência de sujeito e voz) e o Wan2.6 (15 s, 1080p, multi-shot com áudio). Os pesos abertos param no Wan 2.2.

### Cited Findings
**Wan3.0 (atual, ago/2026)**
- Beta público a partir de 6/08/2026 e lançamento oficial em 24/08/2026, um dia depois de a Alibaba fechar uma colocação de ações de ~US$10 bi — [Yahoo Finance/Reuters](https://finance.yahoo.com/news/alibaba-launches-wan3-0-ai-081504783.html); [Winbuzzer](https://winbuzzer.com/2026/08/25/alibaba-launches-wan3-0-for-30-second-ai-video-from-documents-xcxwbn/)
- Clipes de até 30 s, o dobro dos 15 s do antecessor Wan2.7-Video. Também converte documentos (até 50 páginas), planilhas, slides e páginas web em vídeo — [Yahoo Tech](https://tech.yahoo.com/ai/articles/alibaba-wan3-0-ai-video-174537190.html); [Wireread](https://wireread.com/news/alibaba-launches-wan3-0-video-model-with-30-second-clips)
- Aceita texto, imagens, vídeo e áudio num único prompt (resumo da DataNorth via busca) — [DataNorth](https://datanorth.ai/news/alibaba-launches-wan3-0-video-model)
- Resoluções 480p, 720p e 1080p, com áudio gerado no mesmo passo por padrão. Um site fala em 4K, mas a listagem da Morphic só tem três faixas de preço e nenhuma menção a 4K — [Morphic](https://morphic.com/resources/models/wan-3-0); [DataNorth](https://datanorth.ai/news/alibaba-launches-wan3-0-video-model)
- Proporções aceitas pela API: 16:9, 4:3, 1:1, 3:4, **9:16**, e 21:9 no text-to-video — [Atlas Cloud](https://www.atlascloud.ai/models/wan-3.0); [Segmind](https://blog.segmind.com/wan-3-guide-features-examples-and-what-developers-should-know/)
- Áudio e vídeo sincronizados nativamente (ambiente, efeitos sonoros, **lip-sync multilíngue**). A consistência de voz pode vir de um clipe de áudio de referência — [Cinemadrop](https://www.cinemadrop.com/blog/wan-3-0); [GoEnhance review](https://www.goenhance.ai/blog/wan-3-0-review)
- Multi-shot: prompts tipo storyboard com timestamps, cerca de 4–6 s por plano — [Kie.ai](https://kie.ai/blog/wan-3-0-release-30-second-multimodal-video-pricing-analysis); [Atlas Cloud](https://www.atlascloud.ai/blog/tips/wan-3.0-multimodal-reference)
- Existem variantes "Wan 3.0" e "Wan 3.0 Prime" — [Atlas Cloud](https://www.atlascloud.ai/models/wan-3.0)
- Disponível só pela API do Alibaba Model Studio (em preview), pelo site wan.video e pela Qwen Cloud API — [DataNorth (via busca)](https://datanorth.ai/news/alibaba-launches-wan3-0-video-model)

**Wan2.7 (1º semestre de 2026)**
- Saída nativa em 1080p e duração de 15 s. Traz geração por primeiro e último frame, entrada multi-imagem em grade 3×3 (9-grid), edição de vídeo por instrução em linguagem natural e referência combinada de sujeito + voz — [fal.ai Wan 2.7](https://fal.ai/wan-2.7); [Medium](https://medium.com/@social_18794/wan-2-7-new-features-api-access-upgrade-path-067cc4dc46ae); [Vidmuse](https://vidmuse.ai/blog/wan-2-7-features-release-guide)
- Wan2.7 R2V (reference-to-video) aceita até 5 sujeitos de referência (imagens ou vídeos) e preserva identidade, estilo e layout — [WaveSpeed](https://wavespeed.ai/models/alibaba/wan-2.7/reference-to-video); [Opper](https://opper.ai/alibaba/wan2-7-r2v)
- Wan2.7-Image(-Pro): segundo um blog, saiu em 1/04/2026 como gerador de imagens 4K com "Thinking Mode". O nome exato não foi confirmado em fonte oficial — [Vidmuse](https://vidmuse.ai/blog/wan-2-7-features-release-guide); [wan27.org](https://wan27.org/)

**Wan2.6 (dez/2025, informação mais antiga)**
- 720p e 1080p, durações de 5/10/15 s segundo a doc oficial (outras listagens falam em 2–15 s), com áudio, lip-sync e narrativa multi-shot — [Alibaba Cloud doc wan2.6-t2v](https://www.alibabacloud.com/help/en/model-studio/wan2-6-t2v); [Atlas Cloud](https://www.atlascloud.ai/blog/ai-updates/Wan-2-6-is-now-available-on-Atlas-Cloud-A-New-Standard-for-Long-Form-Multi-Shot-Video-Generation)
- R2V do Wan 2.6 limitado a ~10 s em um provedor. Há variante "flash" de i2v/r2v, mais barata — [ImagineArt](https://docs.imagine.art/ai-models/video/wan-2-6); [Alibaba Cloud wan2.6-i2v-flash](https://www.alibabacloud.com/help/en/model-studio/wan2-6-i2v-flash)
- Fontes divergem sobre o fps: 24 ou 30 fps, MP4 H.264 — [Gate.AI](https://gate.ai/blog/wan-2-6-t2v-alibaba-specs-pricing-api-use-cases); [aiapiplaybook](https://aiapiplaybook.com/blog/wan-2-6-api-alibaba-latest-video-model-guide/)

**Wan 2.2, aberto (jul–set/2025, informação mais antiga)**
- Modelos abertos: TI2V-5B, T2V-A14B, I2V-A14B, S2V-14B (áudio → vídeo) e Animate-14B — [CGFlowStudio](https://cgflowstudio.com/tutorials/wan-22-comfyui-workflow-guide/); [HF Wan2.2-Animate-14B](https://huggingface.co/wan-ai/wan2.2-animate-14b)
- Wan-S2V: geração de vídeo cinematográfico guiada por áudio. Segundo o paper, serve para vídeos longos e edição precisa de lip-sync — [arXiv 2508.18621](https://arxiv.org/html/2508.18621v1)
- Wan-Animate: anima um personagem replicando expressões e movimentos de um vídeo-guia, ou substitui o personagem no vídeo, com um LoRA de "relighting" para integrar a iluminação — [arXiv 2509.14055](https://arxiv.org/html/2509.14055v1)

### Inferences
- Para micro drama vertical, o Wan3.0 é o único modelo Alibaba que junta 9:16, diálogo com lip-sync, multi-shot e cenas de até 30 s numa só geração. Uma cena curta de micro drama (vários planos com fala) cabe em 1–2 gerações.
- O Wan 2.2 aberto não tem áudio nativo no T2V/I2V. Diálogo local exige pipeline separado: TTS → S2V ou Animate.

### Gaps
- Não consegui ler a doc oficial do Wan3.0 (bloqueio de rede): limites exatos por modo, fps e se a duração livre vai de 3 a 30 s.
- Data exata de lançamento do Wan2.7 e do Wan2.5 não confirmada em fonte oficial.
- Não achei menção confirmada a um "Wan 3.5" ou a algo posterior a ago/2026.

## 2. Técnicas de consistência de personagem

### Takeaway
As opções principais são: (a) reference-to-video nativo (Wan2.6/2.7 R2V com até 5 sujeitos; Wan 3.0 com até 10 imagens + 5 vídeos + 5 áudios de referência); (b) gerar planos-chave consistentes no Qwen-Image-Edit-2511 (multi-imagem, aberto) ou no Qwen-Image-2.0 e animar com I2V/primeiro-último frame; (c) LoRA de personagem no Wan 2.2/Qwen-Image local; (d) Wan-Animate para transferir atuação de um vídeo-guia.

### Cited Findings
- Wan 3.0 Reference: até 10 imagens, 5 vídeos e 5 clipes de áudio (20 ativos), mais 1 documento ou página web — [Atlas Cloud](https://www.atlascloud.ai/blog/tips/wan-3.0-multimodal-reference); [Layer.ai](https://layer.ai/models/alibaba-wan-3-0-reference). **Conflito:** um agregador diz que o Wan 3.0 aceita só frame inicial e final opcional, "sem imagens ou vídeo de referência" — [OneInfer](https://oneinfer.ai/models/alibaba/wan3.0-video/alternatives). Provavelmente o endpoint base e o endpoint "Reference" são separados.
- Wan2.7 R2V: até 5 sujeitos (personagem, objeto, cenário) a partir de imagens ou vídeos — [WaveSpeed](https://wavespeed.ai/models/alibaba/wan-2.7/reference-to-video); [aimlapi](https://aimlapi.com/models/alibaba-wan2-7-r2v)
- Wan2.7 permite referenciar sujeito e voz ao mesmo tempo — [Vidmuse](https://vidmuse.ai/blog/wan-2-7-features-release-guide)
- Qwen-Image-Edit-2511: melhora a consistência em fotos de grupo com várias pessoas, funde duas imagens de pessoas numa cena só, reduz o "image drift" e já embute LoRAs populares da comunidade no modelo base. Licença Apache 2.0 — [HF Qwen-Image-Edit-2511](https://huggingface.co/Qwen/Qwen-Image-Edit-2511); [The Decoder](https://the-decoder.com/qwen-updates-image-editing-model-with-better-character-consistency/); [Alibaba Cloud blog](https://www.alibabacloud.com/blog/qwen-image-edit-2511-improve-consistency_602762)
- O 2509 aceitava 1–3 imagens por concatenação. No 2511, a recomendação é dizer explicitamente de qual imagem vem cada elemento ("pessoa da imagem 1 à esquerda...") — [Replicate](https://replicate.com/qwen/qwen-image-edit-2511)
- Qwen-Image-2.0 (10/02/2026): modelo unificado de geração e edição, ~7B, 2K nativo, 4 passos de inferência após destilação. Só via API (Model Studio / Qwen Chat) e pesos não liberados até onde as fontes dizem — [The Decoder](https://the-decoder.com/alibabas-qwen-image-2-0-doubles-compression-and-cuts-generation-steps-from-40-to-4/); [Gigazine](https://gigazine.net/gsc_news/en/20260212-qwen-image-2/); [TMTPost](https://en.tmtpost.com/news/7874148)
- Um agregador cita um "Qwen Image 3.0" em 21/07/2026, sem confirmação — (resultado de busca não verificado; ver Gaps)
- Primeiro/último frame e grade 9-grid no Wan2.7 servem para fixar composição e personagem de um plano para o outro — [fal.ai](https://fal.ai/wan-2.7)
- Wan-Animate replica expressões e movimentos de um ator real sobre o personagem de referência — [arXiv 2509.14055](https://arxiv.org/html/2509.14055v1)

### Inferences
- Um pipeline prático de micro drama: folha de personagem no Qwen-Image-2.0 ou Edit-2511 → storyboard de keyframes consistentes (Edit-2511 com várias imagens) → Wan3.0 Reference ou Wan2.7 R2V para os planos com fala → Wan-Animate quando houver atuação de referência gravada.
- Rodando local (Wan 2.2), LoRA de personagem é a forma mais confiável de manter identidade, mas não encontrei guia oficial de treino de LoRA para o Wan na pesquisa.

### Gaps
- Sem dados quantitativos de consistência (identidade entre planos) do Wan3.0 em relação a Seedance/Kling.
- Não confirmei o tamanho máximo de entrada multi-imagem do Edit-2511 (se passa de 3 imagens).

## 3. Licenças, hardware local (VRAM) e ComfyUI

### Takeaway
Abertos sob Apache 2.0, com uso comercial permitido: Wan 2.1/2.2 (incluindo S2V e Animate), Qwen-Image/Qwen-Image-Edit (2509/2511) e Qwen3-TTS. Fechados, só API: Wan 2.5/2.6/2.7/3.0 e Qwen-Image-2.0. O Wan 2.2 5B roda com ~8 GB de VRAM com offloading no ComfyUI. Os 14B pedem 16–24 GB com fp8/GGUF e 80 GB sem quantização.

### Cited Findings
- A linha de pesos abertos do Wan para no 2.2. Até 1/10/2026, nenhum peso, código de inferência ou licença do Wan 3.0 tinha sido publicado — [iimagined.ai (via busca)](https://iimagined.ai/blog/wan-3-0-release-open-weights); [Cinemadrop](https://www.cinemadrop.com/blog/wan-3-0)
- Wan 2.2 TI2V-5B, T2V-A14B, I2V-A14B, S2V-14B e Animate-14B: Apache 2.0 — [CGFlowStudio](https://cgflowstudio.com/tutorials/wan-22-comfyui-workflow-guide/); [HF Animate README](https://huggingface.co/aiplexdeveloper/Wan2.2-Animate-14B/blob/main/README.md)
- Um guia cita um "Animate-2" aberto datado de 07/08/2026, sem verificação — [CGFlowStudio](https://cgflowstudio.com/tutorials/wan-22-comfyui-workflow-guide/)
- VRAM do 5B: ~8 GB com o offloading nativo do ComfyUI. O script oficial fala em 24 GB — [Thunder Compute](https://www.thundercompute.com/blog/wan-2-2-comfyui-ai-video-model); [LocalAIMaster](https://localaimaster.com/blog/wan-vram-requirements-by-gpu)
- VRAM do 14B: 16–24 GB com fp8/GGUF; ~24 GB a 640×640 em fp8; scripts oficiais sem quantização pedem 80 GB; GGUF com offload pesado chega a ~6 GB, mas fica lento — [RunPod](https://www.runpod.io/articles/guides/comfyui-wan-2-2); [LocalAIMaster 720p 24GB](https://localaimaster.com/blog/wan-video-generation-guide); [cloudgpu.app](https://cloudgpu.app/guides/which-gpu-for-wan-video-generation)
- Os 14B usam o VAE do Wan 2.1 e o 5B usa o VAE do 2.2 — [CGFlowStudio](https://cgflowstudio.com/tutorials/wan-22-comfyui-workflow-guide/)
- O ComfyUI tem tutorial oficial do Qwen-Image-Edit-2511, e há versões GGUF (Unsloth) — [Comfy docs](https://docs.comfy.org/tutorials/image/qwen/qwen-image-edit-2511); [HF Unsloth GGUF](https://huggingface.co/unsloth/Qwen-Image-Edit-2511-GGUF)
- Qwen3-TTS: Apache 2.0, modelos de 1.7B e 0.6B, pacote Python `qwen-tts`, WebUI e API DashScope — [GitHub QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS); [Qwen blog](https://qwen.ai/blog?id=qwen3tts-0115)
- Há nós comunitários de Qwen3-TTS voice clone para ComfyUI, inclusive com checkpoint dedicado ao PT-BR — [comfy.icu](https://comfy.icu/node/Lyonir_Qwen3TTSVoiceClone)

### Inferences
- Um estúdio pequeno com RTX 4090/5090 (24–32 GB) roda Wan 2.2 14B quantizado + Qwen-Image-Edit-2511 GGUF + Qwen3-TTS localmente, sem custo de API. A qualidade, porém, fica uma geração atrás do Wan3.0, sem áudio nativo e com clipes curtos (~5 s por padrão no 2.2).

### Gaps
- Não confirmei o requisito de VRAM do Qwen-Image-Edit-2511 (20B) em fp8/GGUF a partir de fonte oficial.
- Não verifiquei se a licença do modelo comunitário "Animate-2" é oficial.

## 4. Preços de API (Alibaba Model Studio e terceiros)

### Takeaway
Vídeo: Wan3.0 a ~US$0,05/0,10/0,20 por segundo (480p/720p/1080p) na Alibaba. Wan2.6/2.7 a ~US$0,10/s (720p) e US$0,15/s (1080p) na maioria dos revendedores, incluindo a fal.ai. TTS: qwen3-tts-flash a ~US$0,10 por 10 mil caracteres (Singapura). Um minuto de micro drama em 1080p no Wan3.0 sai por ~US$12, sem contar retakes.

### Cited Findings
- **Wan3.0, Alibaba Cloud:** US$0,05 / 0,10 / 0,20 por segundo em 480p / 720p / 1080p — [Kie.ai](https://kie.ai/blog/wan-3-0-release-30-second-multimodal-video-pricing-analysis); [Yahoo Tech](https://tech.yahoo.com/ai/articles/alibaba-wan3-0-ai-video-174537190.html)
- **Wan3.0, preço em CNY (beta):** ¥0,30 / 0,60 / 1,20 por segundo em 480p / 720p / 1080p, com aviso de que pode mudar — [GoEnhance](https://www.goenhance.ai/blog/wan-3-0-review)
- **Wan3.0 em terceiros:** Atlas Cloud a partir de US$0,04/s (standard) e US$0,061/s (Prime). Na Segmind é tarifa fixa por segundo conforme a resolução, sem cobrança extra por áudio ou referências — [Atlas Cloud](https://www.atlascloud.ai/models/wan-3.0); [Segmind](https://blog.segmind.com/wan-3-guide-features-examples-and-what-developers-should-know/)
- Wan3.0 custa ~US$12/min, contra US$7,80/min do MiniMax H3 — [OneInfer](https://oneinfer.ai/models/alibaba/wan3.0-video/alternatives)
- **Wan2.6-t2v, Alibaba oficial:** Pequim ¥0,6/s (720p) e ¥1/s (1080p). Singapura US$0,10/s (720p). Algumas regiões listam US$0,086/s em 720p. O i2v flash sai a US$0,05/s (720p) — [Alibaba Cloud wan2.6-t2v](https://www.alibabacloud.com/help/en/model-studio/wan2-6-t2v); [Alibaba Cloud wan2.6-i2v](https://www.alibabacloud.com/help/en/model-studio/wan2-6-i2v)
- **Wan 2.6 na fal.ai:** i2v e reference-to-video a US$0,10/s (720p) e US$0,15/s (1080p), cobrança por segundo, sem mínimo — [fal.ai i2v](https://fal.ai/models/wan/v2.6/image-to-video/playground); [fal.ai r2v](https://fal.ai/models/wan/v2.6/reference-to-video). DeepInfra: Wan2.6-I2V a US$0,15/s — [DeepInfra](https://deepinfra.com/Wan-AI/Wan2.6-I2V). Atlas Cloud: US$0,07/s — [Atlas Cloud](https://www.atlascloud.ai/blog/guides/wan-2-6-api-guide)
- **Wan 2.7 R2V:** fal US$0,10/s; Opper US$0,10/s (720p) e US$0,15/s (1080p); WaveSpeed US$1,00 (720p) e US$1,60 (1080p) por clipe de 5 s; AIMLAPI US$0,195/s; PoYo US$0,06/s e US$0,09/s. A fal pode cobrar a duração do vídeo de referência de entrada além da saída — [Verna](https://verna.one/models/wan-v2.7-reference-to-video); [Opper](https://opper.ai/alibaba/wan2-7-r2v); [WaveSpeed](https://wavespeed.ai/models/alibaba/wan-2.7/reference-to-video); [aimlapi](https://aimlapi.com/models/alibaba-wan2-7-r2v); [PoYo](https://poyo.ai/models/wan-2-7-video)
- **TTS:** qwen3-tts-flash a US$0,10 por 10 mil caracteres em Singapura (snapshot antigo: US$0,1147). O qwen3-tts-flash-realtime sai a US$0,13 (Singapura) e US$0,143 (Pequim) por 10 mil caracteres. Clonagem de voz (qwen3-tts-vc) custa ¥0,8 por 10 mil caracteres — [Alibaba Cloud qwen3-tts-flash](https://www.alibabacloud.com/help/en/model-studio/qwen3-tts-flash); [qwen3-tts-flash-realtime](https://www.alibabacloud.com/help/en/model-studio/qwen3-tts-flash-realtime); [qwen3-tts-vc](https://help.aliyun.com/en/model-studio/qwen3-tts-vc)

### Inferences
- Para um episódio de 90 s em 1080p no Wan3.0: ~US$18 por tentativa, e com taxa de retake de 3× vira ~US$54. Em 720p cai pela metade. O TTS é desprezível no custo total (um roteiro de 1.500 caracteres custa ~US$0,015).

### Gaps
- Preço oficial do Wan2.6-r2v, do Wan2.7 e do Wan2.2-Animate/S2V no Model Studio não encontrado. Preços do Qwen-Image-2.0 e do Qwen-Image-Edit por imagem também não.
- Preço do CosyVoice e da clonagem em USD não encontrado.
- Preços do Wan3.0 na Replicate e na fal não confirmados.

## 5. Voz: Qwen3-TTS / CosyVoice / Omni e qualidade em português brasileiro

### Takeaway
O Qwen3-TTS (aberto, jan/2026) suporta português entre 10 idiomas, clona voz com ~3 s de áudio, faz clonagem entre idiomas e "voice design". Os relatos de PT-BR são mistos: saída sintética perceptível, pior que a ElevenLabs, e às vezes com fonética espanhola se o idioma não for fixado explicitamente. Não existe teste formal de escuta em PT-BR.

### Cited Findings
- Qwen3-TTS: 10 idiomas (chinês, inglês, japonês, coreano, alemão, francês, russo, **português**, espanhol, italiano), voice design por descrição livre, clonagem e streaming (~97 ms de latência) — [GitHub QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS); [StableLearn](https://stable-learn.com/en/qwen3-tts-0115-opensource/)
- O modelo Base clona timbre com ~3 s de referência, suporta clonagem entre idiomas e embeddings de falante reutilizáveis — [Qwen blog](https://qwen.ai/blog?id=qwen3tts-0115); [DEV Community](https://dev.to/czmilo/qwen3-tts-the-complete-2026-guide-to-open-source-voice-cloning-and-ai-speech-generation-1in6)
- O Akita (blogueiro brasileiro) clonou uma voz brasileira: o resultado tem qualidade sintética perceptível, o sotaque brasileiro vaza quando a voz fala inglês, e o Qwen3 não superou a ElevenLabs v2 — [akitaonrails.com](https://akitaonrails.com/en/2026/04/09/how-elevenlabs-was-not-killed-by-qwen3-tts/)
- Issue aberta: um clone em PT-BR às vezes sai com fonética espanhola, porque o idioma é inferido do texto. Fixar o idioma como português resolve na maior parte dos casos — [GitHub mlx-serve #965](https://github.com/ddalcu/mlx-serve/issues/965)
- Um nó ComfyUI com checkpoint dedicado ao PT-BR exige a transcrição exata do áudio de referência para acertar o sotaque — [comfy.icu](https://comfy.icu/node/Lyonir_Qwen3TTSVoiceClone)
- Um review recomenda confirmar o sotaque regional e a grafia do português antes de ir para produção — [GlobalGPT](https://www.glbgpt.com/hub/qwen3-tts-review/)
- Qwen3.5-Omni (mar/2026): a imprensa fala em 36 idiomas de saída de fala e 50–55 vozes, mas a doc da Alibaba lista 29 idiomas de saída + 7 dialetos chineses. O Qwen3-Omni anterior tinha 10–11 idiomas de saída. Português não aparece confirmado na lista de saída de fala nos trechos encontrados — [eWeek](https://www.eweek.com/news/qwen3-5-omni-alibaba-multimodal-ai-launch/); [Alibaba Cloud Omni overview](https://help.aliyun.com/en/model-studio/omni/); [arXiv 2604.15804](https://arxiv.org/abs/2604.15804)
- Os modelos Livetranslate (speech-to-speech) incluem português — [Alibaba Cloud s2s](https://help.aliyun.com/en/model-studio/s2s-model)
- O Model Studio oferece várias gerações de Qwen TTS e de CosyVoice — [anilau review](https://webdev.anilau.com/en/publications/alibaba-qwen-model-studio-2026-en)
- Qwen-Audio-3.1-TTS-Next (Apsara, 22/09/2026): gera voz, efeitos, ambiência e trilha num passo só, cobrado por token. Fonte única, a Baidu Baike — [Baidu Baike](https://baike.baidu.com/en/item/Qwen-Audio-3.1-TTS-Next/6142607)
- O lip-sync do Wan3.0 é descrito como multilíngue — [Cinemadrop](https://www.cinemadrop.com/blog/wan-3-0). Um blog não oficial diz que o lip-sync do Wan2.2-S2V é menos preciso fora do inglês e que perde qualidade em planos de corpo inteiro — [wan27.org](https://wan27.org/blog/wan-2-2-s2v-explained)

### Inferences
- Para PT-BR com qualidade comercial, o Qwen3-TTS serve como opção barata ou local, desde que se fixe `language=Portuguese`, se forneça a transcrição da referência e se use referência em PT-BR nativo. Para os protagonistas, vale um teste A/B contra a ElevenLabs.
- A forma mais garantida de manter o lip-sync coerente em PT-BR é gerar o áudio antes (TTS) e passá-lo como referência de áudio no Wan3.0/2.7.

### Gaps
- Não há avaliação formal (MOS/WER) do Qwen3-TTS em PT-BR, nem do CosyVoice 3 em PT-BR.
- Não confirmei controle de emoção explícito por tags no Qwen3-TTS (o voice design por instrução sugere que existe, mas não verifiquei).
- Não há dados sobre a qualidade do lip-sync em PT-BR no Wan3.0.

## 6. Áudio/música, limitações e comparação com concorrentes

### Takeaway
Para música, a Alibaba publicou o Qwen-Music (jul/2026): canções completas com voz cantada e covers, e os autores dizem superar o Suno V5.5 em preservação de melodia. Também há um modelo unificado de voz, efeitos e trilha (Qwen-Audio-3.1-TTS-Next, fonte fraca). Nas comparações, o Wan3.0 é a opção barata para clipes longos. Veo 3.1 lidera em realismo, Kling 3.0 em movimento e diálogo multi-cena, e Seedance 2.0 em controle por referências. Reviews independentes do Wan3.0 ainda são poucos.

### Cited Findings
- Qwen-Music: tokenizer + LM + renderer. Os autores afirmam SOTA em 13 de 16 métricas e melhor preservação de melodia que Suno V5.5/V5 e MiniMax Cover. A v3 do paper é de set/2026 — [arXiv 2607.11699](https://arxiv.org/abs/2607.11699)
- Veo 3.1 é escolhido para fotorrealismo, áudio nativo, diálogo com lip-sync e 4K, mas tem clipes curtos (8 s em uma fonte, 15 s em outra) e menos controle por referência — [imaginetovideo](https://imaginetovideo.com/wan-3-0-alternative); [3daistudio](https://www.3daistudio.com/blog/best-ai-video-generator-2026)
- Kling 3.0 vence em física de movimento, som e histórias multi-cena, mas tem mudança de cor na pele sob luz mista — [clipia](https://clipia.ai/en/blog/seedance-2-vs-kling-3-vs-veo-3); [WaveSpeed blog](https://wavespeed.ai/blog/posts/seedance-2-0-vs-kling-3-0-sora-2-veo-3-1-video-generation-comparison-2026/)
- Seedance 2.0 aceita até 9 imagens, 3 vídeos e 3 áudios por geração. O Seedance 2.5 chega a 30 s — [kenerateai](https://kenerateai.com/blogs/seedance-vs-kling-vs-veo-vs-wan-vs-runway-2026)
- Wan3.0 aparece como líder em qualidade de text-to-video em um agregador, que também aponta custo por minuto maior que o MiniMax H3 — [OneInfer](https://oneinfer.ai/models/alibaba/wan3.0-video/alternatives)
- Limitações do Wan-Animate: o lip-sync depende da nitidez do clipe-fonte e de o rosto estar visível na referência. A RunComfy limita a 20 s (limite da plataforma) — [RunComfy](https://www.runcomfy.com/models/community/wan-2-2-animate)
- Limitações do Wan2.2-S2V: não é tempo real (leva minutos por clipe) e o lip-sync cai em planos abertos — [wan27.org](https://wan27.org/blog/wan-2-2-s2v-explained)
- O preço e o status do Wan3.0 ainda são de "beta/preview" e podem mudar — [GoEnhance](https://www.goenhance.ai/blog/wan-3-0-review); [DataNorth](https://datanorth.ai/news/alibaba-launches-wan3-0-video-model)
- Muitas páginas de comparação são de afiliados, com benchmarks não verificados — (observação sobre as fontes acima)

### Inferences
- Para micro drama, os pontos fortes do Wan3.0 são clipes de 30 s em 9:16 com diálogo e o custo baixo em 720p. Os riscos são o status preview, a falta de pesos abertos, a dúvida sobre o endpoint de referência e um lip-sync em PT-BR sem validação.
- O ecossistema aberto (Wan 2.2 + Qwen-Image-Edit-2511 + Qwen3-TTS + ComfyUI) é o único caminho 100% local e comercialmente livre entre os grandes fornecedores, mas exige montar o pipeline à mão.

### Gaps
- Não confirmei pesos ou API pública do Qwen-Music.
- Não há reviews independentes e rigorosos (testes A/B cegos) do Wan3.0 contra Seedance 2.0/2.5, Kling 3.0, Veo 3.1, Sora 2 ou Hailuo/MiniMax.
- Não há relatos específicos de problemas conhecidos do Wan3.0 (artefatos, censura de conteúdo, falhas de identidade).
