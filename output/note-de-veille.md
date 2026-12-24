# Note de veille du radar d'innovation IA (arrêté au 2026-12-24)

| Rubrique | Valeur |
|---|---|
| Émetteur | Cellule veille et prospective, direction technique |
| Destinataires | CODIR, Direction technique, Product managers |
| Version du protocole | 1.0.0 |
| Méthode de qualification | heuristique |
| Corpus | 3127 signaux récents, 12515 signaux de référence |
| Classification | Diffusion restreinte (interne) |

## 1. Synthèse exécutive

- **Model Context Protocol** (Agir, 0–6 mois) : Décider (KIQ-2.2) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quels standards d'interopérabilité entre agents s'imposent (MCP, A2A, etc.) ?
- **Computer use** (Agir, 0–6 mois) : Décider (KIQ-2.1) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?
- **RAG** (Agir, 0–6 mois) : Décider (KIQ-3.1) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quelle trajectoire du coût d'inférence par million de tokens à 18 mois ?

## 2. Mouvements depuis le radar précédent

- Entrées nouvelles : Skills Kit, Code Cursor Codex, Agent Skills, Mixture of Experts
- Rapprochements du centre : aucun
- Éloignements : aucun

## 3. Tableau du radar

| Sujet | Quadrant | Anneau | TRL | Type | Impact | Confiance | Indice | Mouvement |
|---|---|---|---|---|---|---|---|---|
| Model Context Protocol | Agents & Applications | Agir | 7 | incrémentale | 5/5 | 3/5 | 0.396 | stable |
| Computer use | Agents & Applications | Agir | 7 | incrémentale | 4/5 | 4/5 | 0.350 | stable |
| RAG | Infrastructure & Outillage | Agir | 7 | incrémentale | 4/5 | 3/5 | 0.262 | stable |
| Mixture of Experts | Modèles & Techniques | Agir | 7 | incrémentale | 4/5 | 3/5 | 0.243 | nouveau |
| Prompt injection | Confiance & Régulation | Agir | 7 | incrémentale | 3/5 | 3/5 | 0.243 | stable |
| Interpretability | Confiance & Régulation | Agir | 7 | incrémentale | 2/5 | 3/5 | 0.231 | stable |
| Production Agent | Agents & Applications | Préparer | 5 | radicale | 5/5 | 3/5 | 0.510 | stable |
| Video Agent | Agents & Applications | Préparer | 5 | radicale | 5/5 | 3/5 | 0.492 | stable |
| Agent Skills | Agents & Applications | Préparer | 5 | incrémentale | 5/5 | 3/5 | 0.457 | nouveau |
| Agent-to-Agent (A2A) | Agents & Applications | Préparer | 5 | incrémentale | 4/5 | 3/5 | 0.399 | stable |
| Speculative decoding | Infrastructure & Outillage | Préparer | 5 | incrémentale | 4/5 | 3/5 | 0.304 | stable |
| On-device AI | Infrastructure & Outillage | Préparer | 5 | incrémentale | 3/5 | 3/5 | 0.258 | stable |
| Skills Kit | Agents & Applications | Explorer | 4 | radicale | 5/5 | 2/5 | 0.463 | nouveau |
| Kit Claude Code | Agents & Applications | Explorer | 4 | radicale | 5/5 | 2/5 | 0.463 | stable |
| Code Cursor Codex | Agents & Applications | Explorer | 4 | radicale | 5/5 | 2/5 | 0.458 | nouveau |

Lecture des colonnes :

- **Quadrant** : axe de surveillance (KIT) auquel le sujet se rattache.
- **Anneau** : horizon de décision (Agir 0–6 mois, Préparer 6–18 mois, Explorer 18–36 mois, Surveiller > 36 mois), et non note de qualité.
- **TRL** : maturité technologique de 1 à 9 (ISO 16290), estimée d'après les types de sources.
- **Type** : incrémentale (améliore l'existant), radicale (approche nouvelle), rupture (modifie le marché).
- **Impact** : écho chez les praticiens, mesuré par l'engagement (étoiles, points).
- **Confiance** : solidité du constat, croissante avec la diversité des types de sources.
- **Indice** : indice de rupture entre 0 et 1, qui sert à trier les sujets d'un même radar.
- **Mouvement** : évolution de l'anneau depuis le radar précédent.

## 4. Fiches d'analyse

### Model Context Protocol

*Agents & Applications, Agir (0–6 mois), TRL 7*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 140 documents récents contre 396 sur la période de référence : sujet en forte accélération (G² = 12.2, significatif). Présent dans : recherche, code ouvert, communauté ; maturité estimée TRL 7. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Décider (KIQ-2.2) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quels standards d'interopérabilité entre agents s'imposent (MCP, A2A, etc.) ?

**KIQ adressées.** KIQ-2.2 : Quels standards d'interopérabilité entre agents s'imposent (MCP, A2A, etc.) ?

**Preuves.**
- <https://github.com/Bndrwe/bob>
- <https://github.com/Sudhendra/pretrain-index>
- <https://github.com/huizhi-ai/AI-IAM>
- <https://github.com/xsser/agx>
- <https://github.com/thom-heinrich/piratecontextprotocol>

### Computer use

*Agents & Applications, Agir (0–6 mois), TRL 7*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 29 documents récents contre 81 sur la période de référence : sujet en progression (G² = 2.6, non significatif). Présent dans : recherche, code ouvert, communauté, presse ; maturité estimée TRL 7. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Décider (KIQ-2.1) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**KIQ adressées.** KIQ-2.1 : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**Preuves.**
- <https://github.com/PycKamil/skyfall>
- <https://github.com/TianyuCodings/NanoSkydive>
- <https://github.com/deployteampixel93/scrapybara>
- <https://github.com/web-casa/divemakeup>
- <https://github.com/Mars-CRM-Agent/OpenSkydive>

### RAG

*Infrastructure & Outillage, Agir (0–6 mois), TRL 7*

**Analyse.** Axe KIT-3 « Infrastructure, inférence, coûts et outillage MLOps/LLMOps ». 60 documents récents contre 208 sur la période de référence : sujet en progression (G² = 0.9, non significatif). Présent dans : recherche, code ouvert ; maturité estimée TRL 7. Enjeu pour l'organisation : Baisse du coût d'inférence et hébergement souverain : marge des offres IA et réponse aux exigences clients.

**Action recommandée.** Décider (KIQ-3.1) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quelle trajectoire du coût d'inférence par million de tokens à 18 mois ?

**KIQ adressées.** KIQ-3.1 : Quelle trajectoire du coût d'inférence par million de tokens à 18 mois ?

**Preuves.**
- <https://github.com/yaojingang/AIChat>
- <https://github.com/henryk149/langchain-ai-sdk-kit>
- <https://github.com/brooks-fedor61/letta-memgpt>
- <https://github.com/paul-wallac3470/dspy>
- <https://github.com/OksanaSolutions35/xinference>

### Mixture of Experts

*Modèles & Techniques, Agir (0–6 mois), TRL 7*

**Analyse.** Axe KIT-1 « Modèles de fondation et architectures d'apprentissage ». 57 documents récents contre 206 sur la période de référence : sujet en progression (G² = 0.5, non significatif). Présent dans : recherche, code ouvert ; maturité estimée TRL 7. Enjeu pour l'organisation : Qualité et coût des modèles intégrés à nos offres ; dépendance aux fournisseurs de modèles.

**Action recommandée.** Décider (KIQ-1.1) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quelle architecture est en passe de remplacer le Transformer dense sur nos cas d'usage ?

**KIQ adressées.** KIQ-1.1 : Quelle architecture est en passe de remplacer le Transformer dense sur nos cas d'usage ?

**Preuves.**
- <https://github.com/erfanzar/inferrax>
- <https://github.com/0xSero/obliterate-model>
- <https://github.com/RitOnchain/llm-inference-engineering>
- <https://github.com/aktor-lab/weight-xray>
- <https://github.com/off-grid-ai/qwen4-phone>

### Prompt injection

*Confiance & Régulation, Agir (0–6 mois), TRL 7*

**Analyse.** Axe KIT-4 « Sécurité, fiabilité, conformité réglementaire et éthique de l'IA ». 45 documents récents contre 177 sur la période de référence : sujet en progression (G² = 0.0, non significatif). Présent dans : recherche, code ouvert, communauté ; maturité estimée TRL 7. Enjeu pour l'organisation : Conformité (AI Act, RGPD) et sécurité de nos produits IA : condition d'accès aux marchés santé et public.

**Action recommandée.** Décider (KIQ-4.2) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quelles nouvelles classes d'attaques menacent nos systèmes à base de LLM ?

**KIQ adressées.** KIQ-4.2 : Quelles nouvelles classes d'attaques menacent nos systèmes à base de LLM ?

**Preuves.**
- <https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/>
- <https://github.com/valvo2999/claude-jailbreak>
- <https://github.com/Carm1ne6/jailbreak-every-ai>
- <https://github.com/valvo2999/chatgpt-jailbreak>
- <https://github.com/12123124/0prompt>

### Interpretability

*Confiance & Régulation, Agir (0–6 mois), TRL 7*

**Analyse.** Axe KIT-4 « Sécurité, fiabilité, conformité réglementaire et éthique de l'IA ». 38 documents récents contre 134 sur la période de référence : sujet en progression (G² = 0.5, non significatif). Présent dans : recherche, code ouvert, presse ; maturité estimée TRL 7. Enjeu pour l'organisation : Conformité (AI Act, RGPD) et sécurité de nos produits IA : condition d'accès aux marchés santé et public.

**Action recommandée.** Décider (KIQ-4.1) : instruire au prochain comité radar une décision d'investissement ou d'industrialisation, avec chiffrage du gain attendu et désignation d'un responsable. Question à éclairer : Quelles obligations de l'AI Act s'appliquent à nos produits et à quelle échéance ?

**KIQ adressées.** KIQ-4.1 : Quelles obligations de l'AI Act s'appliquent à nos produits et à quelle échéance ?

**Preuves.**
- <https://github.com/ProtectorDevastate/gated-deltanet-llm-engine>
- <http://arxiv.org/abs/2612.39630v1>
- <http://arxiv.org/abs/2612.39268v1>
- <http://arxiv.org/abs/2612.36745v1>
- <http://arxiv.org/abs/2612.36712v1>

### Production Agent

*Agents & Applications, Préparer (6–18 mois), TRL 5*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 16 documents récents contre 0 sur la période de référence : sujet en forte accélération (G² = 51.6, significatif). Présent dans : recherche, code ouvert ; maturité estimée TRL 5. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Expérimenter (KIQ-2.1) : lancer une preuve de concept limitée (4 à 6 semaines) sur un cas d'usage interne, avec un critère de succès mesurable. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**KIQ adressées.** KIQ-2.1 : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**Preuves.**
- <https://github.com/teresamelendez/kling-ai-video-luma-dream-machine-kit>
- <https://github.com/dovegable/security-audit-docx-kit>
- <https://github.com/embersocket/docs-ai-kit>
- <https://github.com/EstebanHartman68/solana-security-kit>
- <https://github.com/checksumsilverline3788/ai-agent-dart-kit>

### Video Agent

*Agents & Applications, Préparer (6–18 mois), TRL 5*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 5 documents récents contre 0 sur la période de référence : sujet en forte accélération (G² = 16.1, significatif). Présent dans : recherche, code ouvert ; maturité estimée TRL 5. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Expérimenter (KIQ-2.1) : lancer une preuve de concept limitée (4 à 6 semaines) sur un cas d'usage interne, avec un critère de succès mesurable. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**KIQ adressées.** KIQ-2.1 : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**Preuves.**
- <https://github.com/Mario1462/sdxl-lora-training-controlnet-pose-video-kit>
- <https://github.com/jarvis2142/ai-image-generation-ai-avatar-video-kit>
- <https://github.com/KennyHosseini35/prisma-architecture-ai-video-kit>
- <http://arxiv.org/abs/2612.28881v2>
- <http://arxiv.org/abs/2612.28881v1>

### Agent Skills

*Agents & Applications, Préparer (6–18 mois), TRL 5*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 40 documents récents contre 45 sur la période de référence : sujet en forte accélération (G² = 31.5, significatif). Présent dans : recherche, code ouvert, communauté ; maturité estimée TRL 5. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Expérimenter (KIQ-2.1) : lancer une preuve de concept limitée (4 à 6 semaines) sur un cas d'usage interne, avec un critère de succès mesurable. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**KIQ adressées.** KIQ-2.1 : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**Preuves.**
- <https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/>
- <https://github.com/lockfileverdigris15783/electron-windows-kit>
- <https://github.com/vendoredverdigris/solidity-foundry-kit>
- <https://github.com/rupert863/security-auth-kit>
- <https://github.com/teresamelendez/kling-ai-video-luma-dream-machine-kit>

### Agent-to-Agent (A2A)

*Agents & Applications, Préparer (6–18 mois), TRL 5*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 12 documents récents contre 13 sur la période de référence : sujet en progression (G² = 9.8, non significatif). Présent dans : recherche, code ouvert ; maturité estimée TRL 5. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Expérimenter (KIQ-2.2) : lancer une preuve de concept limitée (4 à 6 semaines) sur un cas d'usage interne, avec un critère de succès mesurable. Question à éclairer : Quels standards d'interopérabilité entre agents s'imposent (MCP, A2A, etc.) ?

**KIQ adressées.** KIQ-2.2 : Quels standards d'interopérabilité entre agents s'imposent (MCP, A2A, etc.) ?

**Preuves.**
- <https://github.com/thom-heinrich/piratecontextprotocol>
- <https://github.com/masonzhou848/agno-agents>
- <https://github.com/dongsheikh27/google-adk>
- <https://github.com/naled1d07/metagpt>
- <https://github.com/Cli-red/autogen>

### Speculative decoding

*Infrastructure & Outillage, Préparer (6–18 mois), TRL 5*

**Analyse.** Axe KIT-3 « Infrastructure, inférence, coûts et outillage MLOps/LLMOps ». 32 documents récents contre 99 sur la période de référence : sujet en progression (G² = 1.6, non significatif). Présent dans : recherche, code ouvert ; maturité estimée TRL 5. Enjeu pour l'organisation : Baisse du coût d'inférence et hébergement souverain : marge des offres IA et réponse aux exigences clients.

**Action recommandée.** Expérimenter (KIQ-3.1) : lancer une preuve de concept limitée (4 à 6 semaines) sur un cas d'usage interne, avec un critère de succès mesurable. Question à éclairer : Quelle trajectoire du coût d'inférence par million de tokens à 18 mois ?

**KIQ adressées.** KIQ-3.1 : Quelle trajectoire du coût d'inférence par million de tokens à 18 mois ?

**Preuves.**
- <https://github.com/0xSero/obliterate-model>
- <https://github.com/RitOnchain/llm-inference-engineering>
- <http://arxiv.org/abs/2612.39676v1>
- <http://arxiv.org/abs/2612.39169v1>
- <http://arxiv.org/abs/2612.38485v1>

### On-device AI

*Infrastructure & Outillage, Préparer (6–18 mois), TRL 5*

**Analyse.** Axe KIT-3 « Infrastructure, inférence, coûts et outillage MLOps/LLMOps ». 33 documents récents contre 113 sur la période de référence : sujet en progression (G² = 0.6, non significatif). Présent dans : recherche, code ouvert, communauté ; maturité estimée TRL 5. Enjeu pour l'organisation : Baisse du coût d'inférence et hébergement souverain : marge des offres IA et réponse aux exigences clients.

**Action recommandée.** Expérimenter (KIQ-3.2) : lancer une preuve de concept limitée (4 à 6 semaines) sur un cas d'usage interne, avec un critère de succès mesurable. Question à éclairer : Quelles technologies permettent une IA souveraine ou embarquée (on-device) ?

**KIQ adressées.** KIQ-3.2 : Quelles technologies permettent une IA souveraine ou embarquée (on-device) ?

**Preuves.**
- <https://github.com/henryk149/langchain-ai-sdk-kit>
- <https://github.com/off-grid-ai/qwen4-phone>
- <https://github.com/MockingbirdSqueeze/LLM-VRAM-Quant-Calculator>
- <https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard>
- <http://arxiv.org/abs/2612.38175v1>

### Skills Kit

*Agents & Applications, Explorer (18–36 mois), TRL 4*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 14 documents récents contre 0 sur la période de référence : sujet en forte accélération (G² = 45.1, significatif). Présent dans : code ouvert ; maturité estimée TRL 4. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Approfondir (KIQ-2.1) : rédiger une fiche d'analyse, identifier 2 ou 3 acteurs ou laboratoires de référence et renforcer la collecte sur ce sujet. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**KIQ adressées.** KIQ-2.1 : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**Preuves.**
- <https://github.com/teresamelendez/kling-ai-video-luma-dream-machine-kit>
- <https://github.com/dovegable/security-audit-docx-kit>
- <https://github.com/embersocket/docs-ai-kit>
- <https://github.com/EstebanHartman68/solana-security-kit>
- <https://github.com/checksumsilverline3788/ai-agent-dart-kit>

### Kit Claude Code

*Agents & Applications, Explorer (18–36 mois), TRL 4*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 14 documents récents contre 0 sur la période de référence : sujet en forte accélération (G² = 45.1, significatif). Présent dans : code ouvert ; maturité estimée TRL 4. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Approfondir (KIQ-2.1) : rédiger une fiche d'analyse, identifier 2 ou 3 acteurs ou laboratoires de référence et renforcer la collecte sur ce sujet. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**KIQ adressées.** KIQ-2.1 : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**Preuves.**
- <https://github.com/teresamelendez/kling-ai-video-luma-dream-machine-kit>
- <https://github.com/dovegable/security-audit-docx-kit>
- <https://github.com/embersocket/docs-ai-kit>
- <https://github.com/EstebanHartman68/solana-security-kit>
- <https://github.com/checksumsilverline3788/ai-agent-dart-kit>

### Code Cursor Codex

*Agents & Applications, Explorer (18–36 mois), TRL 4*

**Analyse.** Axe KIT-2 « Agents autonomes et automatisation des processus métier ». 22 documents récents contre 3 sur la période de référence : sujet en forte accélération (G² = 53.9, significatif). Présent dans : code ouvert ; maturité estimée TRL 4. Enjeu pour l'organisation : Nouvelles offres d'automatisation de bout en bout pour nos clients ; menace sur nos prestations à faible valeur ajoutée.

**Action recommandée.** Approfondir (KIQ-2.1) : rédiger une fiche d'analyse, identifier 2 ou 3 acteurs ou laboratoires de référence et renforcer la collecte sur ce sujet. Question à éclairer : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**KIQ adressées.** KIQ-2.1 : Quels processus métier deviennent automatisables de bout en bout par des agents ?

**Preuves.**
- <https://github.com/teresamelendez/kling-ai-video-luma-dream-machine-kit>
- <https://github.com/dovegable/security-audit-docx-kit>
- <https://github.com/embersocket/docs-ai-kit>
- <https://github.com/EstebanHartman68/solana-security-kit>
- <https://github.com/checksumsilverline3788/ai-agent-dart-kit>

## 5. Méthodologie et limites

- Fenêtre récente : 14 jours ; fenêtre de référence : 60 jours.
- Seuils : fréquence ≥ 5 documents, G² ≥ 10.83 (sujets découverts).
- Indice de rupture = Pertinence × Fiabilité × Σ(poids × indicateur) ; poids : momentum 0.35, diffusion 0.25, impact 0.2, nouveaute 0.2.
- Limites : biais de couverture des sources (anglophones, ouvertes) ; la qualification automatique est une proposition soumise à validation humaine ; l'engagement communautaire peut être manipulé.
