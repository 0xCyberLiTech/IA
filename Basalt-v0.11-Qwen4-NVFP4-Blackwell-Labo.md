<!-- MASTER-HEADER-START -->
<div align="center">

<a href="https://0xcyberlitech.com/">
  <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/headers/header-ia.svg" alt="0xCyberLiTech // IA" width="100%" />
</a>

<p align="center">
  <a href="https://0xcyberlitech.com/"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-portal.svg" alt="Portail 0xCyberLiTech.com" width="24%" /></a>
  <a href="https://0xcyberlitech.com/soc-rd.html"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-soc-rd.svg" alt="Livre Blanc SOC Cockpit" width="24%" /></a>
  <a href="https://0xcyberlitech.com/jarvis-rd.html"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-jarvis-rd.svg" alt="Livre Blanc JARVIS IA" width="24%" /></a>
  <a href="https://github.com/0xCyberLiTech?tab=repositories"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-github.svg" alt="Catalogue des 24 Dépôts" width="24%" /></a>
</p>
<p align="center">
  <a href="README.md"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-back-readme.svg" alt="Retour au sommaire du dépôt" width="340" /></a>
</p>

<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/divider-hud.svg" alt="" width="100%" />
</div>
<!-- MASTER-HEADER-END -->

<!-- DEBIAN-TRUTH-START -->
> [!IMPORTANT]
> <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-shield.svg" width="18" height="18" align="absmiddle" alt="" /> ** Matrice Officielle Debian — `Debian 12 (Bookworm)` · `Debian 13 (Trixie)` · `Debian 14 (Forky)`**
> - **Sources Officielles Debian.org (`python3-defaults`) :** `Bookworm (12)` : **`3.11.2-1`** &nbsp;·&nbsp; `Trixie (13 — Stable)` : **`3.13.5-1`** &nbsp;·&nbsp; `Forky (14 — Next-Gen)` : **`3.14.7-3`**
> - **Références Officielles :** [Paquet Debian Trixie (`python3`)](https://packages.debian.org/trixie/python3) &nbsp;·&nbsp; [Paquet Debian Forky (`python3`)](https://packages.debian.org/forky/python3) &nbsp;·&nbsp; [Documentation Officielle Debian](https://wiki.debian.org/Python)
> - **Note d'Ingénierie (Divergence 13 vs 14) :** Depuis Debian 12/13 (Trixie) et renforcé sous Debian 14 (Forky), la norme **PEP 668** bloque `pip install` en global pour protéger APT : utilisez systématiquement `python3 -m venv` ou `pipx`.

<details>
<summary><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-doc.svg" width="18" height="18" align="absmiddle" alt="" /> <b>Afficher les Encarts Ligne de Commande : Debian 13 (Trixie — Stable) vs Debian 14 (Forky — Next-Gen)</b></summary>

#### <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-ok.svg" width="42" height="16" align="absmiddle" alt="[OK]" /> Profil Production Stable — Commandes pour `Debian 13 (Trixie)`
```bash
# Debian 13 (Trixie — Python 3.13 & PEP 668) : Environnement virtuel obligatoire pour pip
sudo apt update && sudo apt install -y python3-venv python3-pip pipx
python3 -m venv .venv && source .venv/bin/activate
```

#### <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-rd.svg" width="46" height="16" align="absmiddle" alt="[R&D]" /> Profil Anticipation Next-Gen — Commandes pour `Debian 14 (Forky)`
```bash
# Debian 14 (Forky — Python 3.13/3.14) : Isolation stricte PEP 668 & outils CLI via pipx
pipx install huggingface-hub
python3 -m venv --upgrade-deps .venv
```

</details>
<!-- DEBIAN-TRUTH-END -->

<!-- CIEL-PEDAGOGY-START -->
<details>
<summary><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-puzzle.svg" width="18" height="18" align="absmiddle" alt="" /> <b>Synthèse d'Architecture, Standards Officiels &amp; Diagnostic (Niveau 1 : Fondamentaux · Niveau 2 : Repères · Niveau 3 : Diagnostic)</b></summary>

- **Niveau 1 — Fondamentaux &amp; Principe d'Architecture :** L'architecture d'**Intelligence Artificielle Souveraine (LLM Local, RAG Vectoriel & Pipeline Vocal)** permet d'orchestrer des modèles de langage (`Qwen 3.5`, `Llama`, `Mistral` via `Ollama`) et une recherche documentaire vectorielle privée (`SQLite-vec` / `Qdrant`) intégralement sur serveur local (*On-Premise*), garantissant la confidentialité absolue des données.
- **Niveau 2 — Repères Officiels (Ports IANA, Fichiers Debian &amp; Commandes de Validation) :** **Ports & Composants standards :** `TCP 11434` (API Ollama `qwen3.5:9b` / `qwen3-embedding:4b`) · Extension native `SQLite-vec` (`vec0` L2/Cosine) · `TCP 6333` (Qdrant) &nbsp;|&nbsp; **Validation & Télémétrie :** `nvidia-smi`, `ollama ps`, `curl -s http://127.0.0.1:11434/api/tags`.
- **Niveau 3 — Diagnostic d'Incidents &amp; Ingénierie Avancée :** **Diagnostic & Architecture :** Contrairement au *Fine-Tuning* qui fige des connaissances dans les poids du modèle, l'architecture **RAG (*Retrieval-Augmented Generation*)** indexe la documentation technique sous forme de vecteurs (*Embeddings*) et injecte dynamiquement les extraits exacts dans le contexte du LLM avec une `temperature` basse (`0.1`), éliminant les hallucinations.
- **Sources de Vérité Officielles Éditeurs &amp; Standards :** [Documentation Officielle Ollama](https://github.com/ollama/ollama) &nbsp;·&nbsp; [Documentation Officielle SQLite-vec](https://alexgarcia.xyz/sqlite-vec/) &nbsp;·&nbsp; [Documentation Llama.cpp / GGML](https://github.com/ggml-org/llama.cpp)
- **Livres Blancs &amp; 67 Podcasts Audio R&amp;D :** [Portail 0xCyberLiTech](https://0xcyberlitech.com/) &nbsp;·&nbsp; [Livre Blanc SOC Cockpit v5.5](https://0xcyberlitech.com/soc-rd.html) &nbsp;·&nbsp; [Livre Blanc JARVIS Mark-VII](https://0xcyberlitech.com/jarvis-rd.html) &nbsp;·&nbsp; [Blueprint Logiciel &amp; Matériel RTX 5080](https://0xcyberlitech.com/blueprint-jarvis.html)

</details>
<!-- CIEL-PEDAGOGY-END -->


# <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-shield.svg" width="20" height="20" align="absmiddle" alt="" /> Basalt v0.11.0 NVFP4 & Qwen 4 35B MoE sur RTX 5080 (Labo 0xCyberLiTech)

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 01 // Synthese Vague 9 : Bascule Production Blackwell & Contribution Officielle
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

Ce dossier technique reprend les mesures reproductibles de la **Vague 9** publiee sur [0xcyberlitech.com — Labo Qwen 4 MoE & Basalt v0.11.0](https://0xcyberlitech.com/labo-qwen4-moe.html#labo-v9-basalt).
Notre banc de production local sur **NVIDIA RTX 5080 (16 Go GDDR7, 360 W, PCIe 5.0 x16)**, **AMD Ryzen 9 9950X3D (16 coeurs)** et **64 Go DDR5 (65,0 Go/s)** utilise le moteur open-source **[Basalt v0.11.0 (jesdga95/basalt)](https://github.com/jesdga95/basalt)** avec le pack officiel `Qwen4-35B-A3B-NVFP4.basalt`.

Notre soumission communautaire officielle signee **0xCyberLiTech** a ete validee et fusionnee dans le depot amont :
- **Pull Request officielle fusionnee :** [jesdga95/basalt#4991](https://github.com/jesdga95/basalt/pull/4991)
- **Tableau communautaire officiel :** [basaltllm.com/community](https://basaltllm.com/community/)
- **Dossier complet & captures HD sur la vitrine :** [0xcyberlitech.com/labo-qwen4-moe.html#labo-v9-basalt](https://0xcyberlitech.com/labo-qwen4-moe.html#labo-v9-basalt)

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 02 // Resultats Officiels basalt-bench community-1 (Build 14a54d7236)
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

| Metrique Officielle (froid) | Score Mesure | Detail Materiel & Protocole |
| :--- | :--- | :--- |
| Prefill 16K | 12 662,1 tok/s (1,3 s) | RTX 5080 PCIe 5.0 x16 · H2D 37,9 Go/s |
| Prefill 64K | 17 195,9 tok/s (3,9 s) | Contexte 66 661 tok · KV int8 |
| Decodage Global (pondere) | 595,3 tok/s | 9 404 tokens en 15,8 s |
| Decodage Conversation | 334,4 tok/s | Acceptation MTP 56,3 % · draft len 2,8 |
| Decodage Structure / JSON | 823,3 tok/s | Acceptation MTP 94,1 % · draft len 6,9 |
| Decodage Prose | 292,6 tok/s | Acceptation MTP 50,4 % · draft len 2,2 |

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 03 // Comparatif Progression Labo (Vague 1 a Vague 9)
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

| Palier Labo | Moteur & Quantification | Debit Mesure | Marge VRAM Libre |
| :--- | :--- | :--- | :--- |
| Etalon initial | Gemma 4 26B MoE | 54,4 tok/s | 3,98 Go |
| Vague 1-3 | llama-server b13171 · Qwen 4 UD-IQ4_XS | 95,1 tok/s | 3,56 Go |
| Vague 8 | llama-server b13712 CUDA 13.5 · UD-Q3_K_XL | 125-139,4 tok/s | 2,44 Go |
| Vague 9 Prod | Basalt v0.11.0 · Qwen4-35B-A3B-NVFP4 · KV int8 | 270-350 tok/s (PP 19 358) | ~4,5 Go |
| Vague 9 Officiel | basalt-bench --community (PR #4991) | 595,3 tok/s (struct 823,3) | Mesure a froid |

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 04 // Configuration Production Durcie (Option D Anonymisee)
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

<!-- CODE-WINDOW-START -->
> [!CAUTION]
> <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-code-red.svg" width="100%" alt="TERMINAL // BLOC DE CODE" />
>
> ```json
> {
>   "version": 2,
>   "models": [
>     {
>       "alias": "qwen4-35b-a3b",
>       "model": "models/Qwen4-35B-A3B-NVFP4.basalt",
>       "gpu": "0",
>       "max-context": 24576,
>       "kv": "int8",
>       "max-running": 2,
>       "kv-pool": "full",
>       "drafter": "mtp",
>       "spec": 8,
>       "ple-io": "ram",
>       "vision": "dynamic"
>     }
>   ],
>   "engine": {
>     "vram-reserve-mib": 3584,
>     "ram-reserve-mib": 4096,
>     "resident-experts": true,
>     "grammar": true,
>     "script-filter": "auto",
>     "answer-room": "auto"
>   },
>   "server": {
>     "host": "127.0.0.1",
>     "port": 8080,
>     "web-host": "127.0.0.1",
>     "web-port": 8081,
>     "image-remote-only": true,
>     "health-loading": "503"
>   }
> }
> ```
<!-- CODE-WINDOW-END -->

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 05 // Retours Terrain Windows 11 & Durcissements OPSEC pour Basalt
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

1. **Isolation API vs Console Web :** la separation `port: 8080` (API OpenAI uniquement) et `web-port: 8081` (console locale) garantit un retour `HTTP 404` sur `/api/monitor` et `/api/config/*` cote API.
2. **Protection Vision & Qualite :** `image-remote-only: true` bloque toute lecture de chemin local sur un flux distant ; `script-filter: auto` elimine les derives de caracteres CJK/cyrilliques sans surcout mesurable.
3. **Gestion VRAM Windows WDDM :** `vram-reserve-mib: 3584` laisse environ 4,5 Go de VRAM libre pour le bureau Windows et WebGL (142,5 FPS), tandis que `POST /pause` (`{"unload": true}`) et `POST /wake` liberent 100 % de la VRAM puis rechargent en 8,1 s (`/sleep` reste Linux uniquement).
4. **Contre-Mesures Documentees :** `drafter: mtp` reste nettement superieur a `dflash2` en mode `max-running: 2` ; l'envoi explicite de `reasoning_effort: "none"` evite les reponses vides sur les requetes vocales courtes.

<!-- MASTER-FOOTER-START -->
<div align="center">
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/divider-hud.svg" alt="" width="100%" />

<a href="https://0xcyberlitech.com/">
  <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/footer-master.svg" alt="0xCyberLiTech — Architecture Cyberdéfense, Ingénierie Déterministe & IA Souveraine" width="100%" />
</a>

<p align="center"><a href="https://0xcyberlitech.com/"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/badge-antigravity.svg" alt="Architecturé par Marc & Antigravity (Google DeepMind)" width="520" /></a></p>

<sub><b>Architecturé &amp; Forgé par Marc &amp; Antigravity (Google DeepMind)</b> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/"><b>0xcyberlitech.com</b></a> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/soc-rd.html">Architecture SOC Cockpit v5.5</a> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/jarvis-rd.html">Architecture JARVIS Mark-VII</a> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/blueprint-jarvis.html">Blueprint Matériel RTX 5080</a></sub>

</div>
<!-- MASTER-FOOTER-END -->
