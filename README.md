# VR Gaze Agent

**Interactions naturelles par le regard avec un agent virtuel en réalité virtuelle**

Projet d'études pratiques, 3e année d'informatique à l'INSA Rennes (2025-2026, semestres 5 et 6), supervisé par Katja Zibrek.

> Ce dépôt sert de vitrine et présente le projet à travers la soutenance finale. Le projet Unreal Engine lui-même n'est pas publié.

**[Voir les slides de la soutenance (PDF)](soutenance.pdf)**

**[Voir la démo du prototype](https://youtu.be/vwSNiX_6F8w)**

[![Démo du prototype](https://img.youtube.com/vi/vwSNiX_6F8w/maxresdefault.jpg)](https://youtu.be/vwSNiX_6F8w)

## Le projet

Un humain virtuel (MetaHuman) avec lequel on converse à voix haute en VR, et dont **le regard exprime une personnalité**. L'agent suit le regard de l'utilisateur grâce à l'eye-tracking du casque, et adapte ses mouvements d'yeux et de tête selon un trait de personnalité, extraverti ou introverti.

**Au semestre 5 (de septembre à décembre 2025), un agent conversationnel en VR.** On pouvait déjà parler au personnage à voix haute, avec reconnaissance vocale, réponse générée par un LLM et synthèse vocale, mais son regard restait aléatoire.

**Au semestre 6 (de janvier à mai 2026), un regard qui transmet une personnalité.** Nous voulions
- transmettre des émotions et des traits de personnalité par le comportement non verbal ;
- converser de façon crédible, avec synchronisation labiale (lip sync) ;
- faire réagir l'agent au regard réel de l'utilisateur.

## Fonctionnement

| Brique | Rôle |
|---|---|
| **Eye-tracking** | Le casque HTC Vive mesure où regarde l'utilisateur, ce qui permet à l'agent de soutenir ou d'éviter son regard |
| **Personality Gaze (yeux)** | Rotation et interpolation des yeux du MetaHuman, paramétrées selon le profil extraverti ou introverti |
| **Personality Gaze (tête)** | Mouvements de tête cohérents avec le regard et la personnalité |
| **Émotions** | Expressions faciales pilotées par les Animation Blueprints |
| **Conversation** | La voix est transcrite et envoyée à un LLM, puis la réponse est lue à voix haute. D'abord avec l'API OpenAI, ensuite avec le plugin ConvAI pour avoir le lip sync et des animations de conversation |

Les comportements de regard s'appuient sur des travaux de recherche en perception, notamment sur la façon dont le regard d'un personnage virtuel influence la personnalité perçue (Ruhland, Zibrek et McDonnell, 2015), et sur le modèle des traits de personnalité de Lewis Goldberg (Big Five).

## Choix techniques

**API OpenAI ou plugin ConvAI ?** Nous avons comparé les deux approches pour la conversation.

| | API OpenAI | Plugin ConvAI |
|---|---|---|
| Lip sync | Non | Oui |
| Animations de conversation | Non | Oui, quelques-unes |
| Latence entre question et réponse | Faible | Élevée |
| Coût | Gratuit | Gratuit (avec limites) |

Nous avons pris ConvAI pour le lip sync et les animations, sans lesquels le personnage ne paraissait pas crédible. En échange, il répond plus lentement.

## Difficultés rencontrées

- L'offre gratuite de ConvAI se limite à 100 requêtes par mois, et certaines fonctions gratuites ont changé en cours de projet.
- Environ la moitié des animations fournies par ConvAI étaient corrompues et inutilisables.
- La calibration de l'eye-tracking du HTC Vive a été difficile à stabiliser.
- Unreal Engine et les MetaHumans demandent une machine puissante et produisent des fichiers volumineux.

## Stack

`Unreal Engine 5.7` `Blueprints` `MetaHuman` `HTC Vive (eye-tracking)` `SteamVR` `API OpenAI` `ConvAI`

## Équipe

Nous étions cinq, répartis en deux sous-groupes. L'un s'occupait de l'intégration et du réglage de ConvAI, l'autre des émotions et des interactions avec le MetaHuman.

Amadou B., Tom B., Maël J., Thomas L. et **Alexandre R.**

**Ma contribution**

- Au semestre 5, j'ai étudié la littérature scientifique sur le regard humain en conversation, pour comprendre comment et pourquoi nous bougeons les yeux. J'ai ensuite développé le comportement de regard du personnage, avec des mouvements d'yeux naturels mais encore aléatoires à ce stade.
- Au semestre 6, j'ai intégré le plugin ConvAI pour rendre la conversation plus fluide, avec le lip sync et les animations de parole. J'ai aussi développé le comportement de regard « extraverti ».


## Références

1. K. Ruhland, K. Zibrek, R. McDonnell. *Perception of personality through eye gaze of realistic and cartoon models.* ACM Symposium on Applied Perception, 2015.
2. I. Goudé, A. Bruckert, A. H. Olivier, L. Hoyet. *Real-time multi-map saliency-driven gaze behavior for non-conversational characters.* IEEE TVCG, 2023.
3. M. Chollet, M. Ochs, C. Pelachaud. *A methodology for the automatic extraction and generation of non-verbal signals sequences conveying interpersonal attitudes.* IEEE Transactions on Affective Computing, 2017.
4. B. Biancardi, C. Wang, M. Mancini, C. Pelachaud. *A computational model for managing impressions of an embodied conversational agent in real-time.* ACII, 2019.
5. B. David-John, C. Peacock, T. R. Jonker. *Towards gaze-based prediction of the intent to interact in virtual reality.* ETRA, 2021.
6. S. Sonlu, B. Bendiksen, F. Durupinar, U. Güdükbay. *The effects of embodiment and personality expression on learning in LLM-based educational agents.* arXiv:2407.10993, 2024.
