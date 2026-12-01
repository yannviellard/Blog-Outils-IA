---
title: "Déployer un harnais marketing essentiel"
type: guide
description: "Installer un socle pour un agent marketing, puis choisir les skills, connecteurs et automatisations adaptés aux canaux et aux outils de l’entreprise."
date: 2026-11-24
modified: 2026-12-01
tags:
  - metier/marketing-ventes
  - theme/seo
  - theme/mcp
  - theme/automatisation
---

# Déployer un harnais marketing essentiel

Le socle tient dans un dépôt GitHub dédié au marketing, quelques skills et un contexte partagé sur l’entreprise. On peut commencer avec ses documents et un export de données. Les connecteurs MCP, l’ASO, l’automatisation et le CRM sont des options à choisir selon les canaux actifs, les outils déjà en place et le travail à confier à l’agent. Voir aussi [[Harnais d'agent]] et [[Architecture multi-repos et harnais Claude Code]].

## 1. Préparer le dépôt marketing

Utiliser [[Claude Code]] ou [[OpenAI Codex|Codex]]. Dans `AGENTS.md`, décrire le rôle de l’agent, les sources de référence, les indicateurs et les actions soumises à validation. Si l’équipe utilise aussi Claude Code, importer ces règles dans `CLAUDE.md` avec `@AGENTS.md`. Réserver le dépôt du blog à ses articles et préparer cette configuration dans le dépôt marketing.

| À versionner                   | Contenu                                                                                                                                                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.agents/product-marketing.md` | Positionnement, audiences prioritaires, offres, objections, voix de marque et concurrents. Le créer avec la skill `product-marketing` et pointer vers les documents produit et marque déjà tenus à jour.                                    |
| `measurement.md`               | Définition des conversions utiles à l’entreprise, comme une demande de devis, une première commande ou un abonnement payé. Pour chaque indicateur, préciser la source et la période, ainsi que la fenêtre d’attribution si elle s’applique. |
| `campaigns/` et `reports/`     | Briefs, brouillons, identifiants de campagnes, résultats agrégés et décisions prises après chaque test.                                                                                                                                     |

Les clés se configurent dans les connexions des outils ou dans le gestionnaire de secrets. Toute publication, tout envoi à une audience et toute modification de budget passent par une validation humaine.

## 2. Installer le socle de skills

Prendre [[Marketing Skills from Corey Haines]] comme bibliothèque principale. Depuis la racine du dépôt marketing, installer les cinq skills ci-dessous pour étudier son marché, formaliser le positionnement, établir un plan, rédiger et définir les indicateurs. Retirer le client inutilisé de la commande. La révision Git fixe la version partagée par l’équipe. [Dépôt Corey Haines à la révision utilisée](https://github.com/coreyhaines31/marketingskills/tree/8fd2fcade2fd6629026e9dfe6d133b55b36968b9) · [Référence du CLI Skills](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

```bash
npx skills add coreyhaines31/marketingskills@8fd2fcade2fd6629026e9dfe6d133b55b36968b9 \
  --agent claude-code codex \
  --skill product-marketing marketing-plan customer-research copywriting analytics
```

### Choisir les skills par canal

Reprendre la commande avec les noms qui correspondent au travail prévu.

| Si l’entreprise…                                         | Skills à ajouter                                                       |
| -------------------------------------------------------- | ---------------------------------------------------------------------- |
| Travaille le référencement ou la conversion de son site  | `seo-audit`, `cro` et, pour un programme éditorial, `content-strategy` |
| Publie sur les réseaux sociaux                           | `social`                                                               |
| Publie une application sur l’App Store ou Google Play    | `aso`                                                                  |
| Lance des campagnes payantes                             | `ads`, `ad-creative`, `conversion-tracking`                            |
| Déploie des séquences d’e-mails ou un parcours d’accueil | `emails`, `onboarding`                                                 |

### Agent Reach pour la veille régulière

Si la veille sociale ou concurrentielle devient régulière, installer [[Agent Reach]] sur le poste qui la réalise. L’utiliser pour lire des sources publiques, repérer les questions récurrentes et relever les messages des concurrents. Le projet documente les canaux disponibles et ceux qui demandent une session dédiée. Démarrer par le web et YouTube, puis activer uniquement les canaux utilisés. Vérifier les accès avec `agent-reach doctor`. [Installation officielle Agent Reach](https://github.com/Panniantong/Agent-Reach/blob/v1.6.1/docs/install.md) · [Canaux et accès](https://github.com/Panniantong/Agent-Reach/blob/v1.6.1/docs/README_en.md)

```bash
uv tool install https://github.com/Panniantong/Agent-Reach/releases/download/v1.6.1/agent-reach.zip
agent-reach setup
agent-reach doctor
```

## 3. Choisir les sources et les MCP utiles

Commencer avec les tableaux de bord et les exports de l’entreprise. Pour une analyse ponctuelle, fournir à l’agent un export sur la période étudiée. Ajouter un [[Model Context Protocol|MCP]] lorsqu’il existe pour l’outil utilisé et que l’accès direct fait gagner du temps sur une analyse récurrente. Choisir des droits de consultation et limiter l’accès aux comptes ou projets concernés.

Les [[#6. Étendre le harnais avec les outils de l’entreprise|modules par outil]] détaillent la connexion et le premier test côté analytics, CRM, publicité, messagerie et e-commerce.

| Besoin                                           | Sources ou connecteurs possibles                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Premier résultat à vérifier                                                                                        |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Comprendre l’usage d’un produit**              | Utiliser l’outil déjà instrumenté, par exemple Amplitude ou PostHog. Leur MCP officiel est une option pour les analyses récurrentes. Choisir l’endpoint adapté à la région du projet, par exemple `https://mcp.eu.amplitude.com/mcp` chez Amplitude EU. [MCP Amplitude](https://amplitude.com/docs/amplitude-ai/amplitude-mcp) · [MCP PostHog](https://posthog.com/docs/model-context-protocol)                                                                                                                                                                                   | Conversion vers l’action clé et rétention sur une cohorte définie.                                                 |
| **Suivre le référencement ou l’acquisition web** | Pour un site présent dans Google, utiliser Search Console via export ou API. Si GA4 est déjà instrumenté, son MCP peut faciliter le suivi récurrent. [API Search Console](https://developers.google.com/webmaster-tools/v1/api_reference_index) · [MCP GA4](https://developers.google.com/analytics/devguides/MCP)                                                                                                                                                                                                                                                                | Requêtes, impressions et clics dans Search Console. Sources de trafic et conversions dans l’outil d’analytics web. |
| **Optimiser la fiche d’une app mobile**          | Utiliser App Store Connect pour une app iOS ou Play Console pour une app Android. Commencer par les rapports du store. Pour iOS, Product Page Optimization permet de tester des variantes de visuels. [Rapports Apple](https://developer.apple.com/help/app-store-connect-analytics/overview/analytics-reports-api/) · [Tests de fiche Apple](https://developer.apple.com/help/app-store-connect/create-product-page-optimization-tests/overview-of-product-page-optimization/) · [Rapports Play Console](https://support.google.com/googleplay/android-developer/answer/9859173) | Vérifier la performance de la fiche et les métriques propres au store, par pays ou région si le rapport le permet. |
| **Suivre des campagnes Google Ads**              | Utiliser les rapports de la régie ou son MCP officiel en mode lecture seule pour les analyses récurrentes. [MCP Google Ads](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server)                                                                                                                                                                                                                                                                                                                                                                       | Dépenses et conversions déclarées par campagne sur la même période.                                                |
| **Suivre des campagnes Meta Ads**                | Utiliser les rapports de la régie ou son MCP officiel. Avec sa propre app Meta, demander `ads_mcp_management` et `ads_read` pour le reporting. [Permissions du MCP Meta](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started)                                                                                                                                                                                                                                                                                  | Dépenses et conversions déclarées par campagne, avec la fenêtre d’attribution.                                     |

En publicité, relever les conversions déclarées par les régies et les ventes ou abonnements confirmés par le système de paiement. Un coût par vente attribuée à une campagne suppose une attribution exploitable. Deux régies peuvent revendiquer la même conversion. [Attribution publicitaire Apple](https://developer.apple.com/app-store/ad-attribution/)

## 4. Automatiser un parcours si le volume le justifie

Partir d’un cas répétitif, par exemple une relance après une inscription incomplète. Si l’outil d’envoi ou le CRM existant gère déjà le déclencheur et la relance, utiliser son automatisation. Si le parcours doit relier plusieurs systèmes, utiliser l’orchestrateur déjà maîtrisé par l’équipe, par exemple [[n8n]] ou Zapier. Quel que soit l’outil, relire l’état du contact et ses préférences avant l’envoi, puis enregistrer l’étape traitée pour éviter les doublons. [Déclencheur planifié n8n](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/) · [Guide Zapier](https://help.zapier.com/hc/en-us/articles/22234847450893-Zap-workflows-quick-start-guide)

- **E-mail ou SMS.** Utiliser le prestataire en place. Brevo est un exemple si l’entreprise cherche un fournisseur pour les deux canaux. Avec n8n, le nœud intégré gère l’e-mail et l’API couvre aussi le SMS. [Nœud Brevo](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.brevo/) · [API Brevo](https://developers.brevo.com/docs/getting-started)
- **Push natif.** Si une app mobile utilise ce canal, Firebase Cloud Messaging et OneSignal sont deux exemples de services d’envoi. [Firebase Cloud Messaging](https://firebase.google.com/products/cloud-messaging) · [API Push OneSignal](https://documentation.onesignal.com/reference/push-notification)
- **CRM ou plateforme d’engagement.** Utiliser les contacts et segments existants. Évaluer un outil dédié quand l’équipe a besoin de centraliser ses contacts ou de gérer plusieurs parcours sans solliciter un développeur. Customer.io est un exemple pour des parcours déclenchés par les événements d’un produit. [Documentation Customer.io](https://docs.customer.io/)

Si l’équipe utilise n8n et veut confier à l’agent la préparation de workflows, le [[n8n MCP officiel et skills|MCP n8n]] peut servir à créer et tester un brouillon.

## 5. Valider le harnais sur un premier cas réel

1. Choisir un objectif sur un canal actif, par exemple convertir davantage de visites en demandes de devis sur une page d’acquisition.
2. Donner à l’agent le contexte marketing, la page et un export existant. Demander un diagnostic, deux pistes de modification et les données qui les appuient.
3. Vérifier à la main un chiffre de référence. Choisir une piste à tester et consigner la période, l’indicateur, le résultat et la décision.

La même démarche s’applique à la conversion d’une fiche App Store si l’entreprise publie une app. Ajouter ensuite [[Claude SEO]] si le site exige des audits techniques réguliers ou [[Firecrawl]] si la veille demande d’extraire de nombreuses pages. Pour une vue d’ensemble des outils, voir [[outils/marketing-et-seo/index|Marketing et SEO]].

## 6. Étendre le harnais avec les outils de l’entreprise

Choisir un module qui répond à une question récurrente de l’équipe. Dans `measurement.md`, noter le compte ou projet, le rapport de référence et les filtres à reproduire. Le premier test consiste à retrouver, depuis l’agent, un chiffre déjà vérifié dans l’outil ou dans son export.

### Amplitude ou PostHog pour l’usage du produit

Si le produit est déjà instrumenté dans Amplitude, connecter son MCP officiel par OAuth en choisissant la région du projet. Utiliser `https://mcp.eu.amplitude.com/mcp` pour les données hébergées en Europe ou `https://mcp.amplitude.com/mcp` pour la région US. Avec un rôle de lecture sur le projet, demander à l’agent d’identifier les événements existants et de relire un entonnoir enregistré. Si l’équipe utilise PostHog, reprendre ce même test avec son MCP officiel et un rapport PostHog existant. [Connexion Amplitude](https://amplitude.com/docs/amplitude-ai/amplitude-mcp) · [Outils MCP Amplitude](https://www.amplitude.com/docs/amplitude-ai/amplitude-mcp/tools) · [MCP PostHog](https://posthog.com/docs/model-context-protocol)

> Compare la conversion de l’inscription à l’activation par canal sur les quatre dernières semaines complètes. Utilise les événements du rapport de référence et indique la taille de chaque cohorte, la fenêtre et les filtres.

Vérifier le nombre d’inscrits et le taux d’un canal dans le rapport d’origine. Chez Amplitude, une requête qui part d’un tableau de bord peut reprendre les réglages par défaut du graphique. Donner les filtres explicitement. [Vérifier les requêtes Amplitude](https://amplitude.com/docs/amplitude-ai/amplitude-mcp#chart-query-issues)

### HubSpot pour les contacts et les opportunités

Partir d’une vue d’opportunités que l’équipe commerciale reconnaît. Pour connecter directement l’agent, le MCP distant officiel utilise `https://mcp.hubspot.com/`. Dans **Development → MCP Connectors**, créer un connecteur avec l’URL de redirection du client, puis autoriser le compte via OAuth. Utiliser un compte aux droits de consultation adaptés. Vérifier le compte et les objets accessibles avec `get_user_details`. Un export de la vue suffit pour une analyse ponctuelle. [MCP HubSpot](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server) · [Exporter une vue HubSpot](https://knowledge.hubspot.com/import-and-export/export-records)

> Dans ce pipeline, résume les opportunités gagnées le mois dernier, par source d’acquisition si elle est renseignée. Donne le nombre, le montant dans la devise du rapport et la part dont la source est inconnue.

Comparer le nombre d’opportunités gagnées à la vue HubSpot avec le même pipeline, le même statut et la même période de clôture. Si l’équipe veut ensuite synchroniser un formulaire ou enrichir des fiches de façon répétable, elle peut utiliser le nœud HubSpot de n8n. Tester la mise à jour sur un contact de test et vérifier quelle propriété sert à le retrouver. [Nœud HubSpot dans n8n](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.hubspot/)

### Search Console et GA4 pour l’acquisition web

Partir d’un export Search Console par page ou requête. Si l’analyse devient régulière, utiliser l’API Search Analytics avec le périmètre OAuth `webmasters.readonly`. Si GA4 suit déjà le site, son MCP officiel en lecture permet de consulter les rapports et les événements clés de la propriété. [API Search Console](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) · [Périmètres OAuth Search Console](https://developers.google.com/webmaster-tools/v1/how-tos/authorizing) · [MCP GA4](https://developers.google.com/analytics/devguides/MCP)

> Repère les pages qui ont gagné des impressions Google et perdu des clics la semaine dernière. Pour ces pages, rapporte séparément les sessions et demandes de devis suivies dans GA4.

Recalculer le résultat d’une page dans chaque outil avec les mêmes dates et filtres. Les clics de Search Console et les sessions GA4 décrivent deux étapes du parcours. Documenter la source de chaque chiffre dans le rapport.

### Google Ads et Meta Ads pour les campagnes payantes

Commencer avec la régie sur laquelle l’entreprise dépense. Dans Google Ads MCP, garder les catégories de lecture `customers`, `search` et `metadata`. Dans Meta Ads MCP, avec sa propre app Meta, demander `ads_mcp_management` et `ads_read` pour le reporting. Pour un bilan ponctuel, un export par campagne de la régie suffit. [Mode lecture seule Google Ads](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) · [Permissions Meta Ads](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started)

> Pour chaque campagne de la semaine dernière, relève la dépense et les conversions déclarées. Précise le compte, la devise, le fuseau horaire et la fenêtre d’attribution. Signale les données manquantes avant de recommander un test.

Reprendre une campagne dans l’interface de sa régie et vérifier son coût par conversion. Si l’équipe compare les deux régies, conserver les conversions déclarées par plateforme et rapprocher les ventes confirmées uniquement quand une attribution exploitable le permet.

### Brevo ou Customer.io pour les campagnes et les relances

Avec Brevo, sélectionner le module MCP `campaign_analytics` pour consulter les résultats des campagnes. Avec Customer.io, choisir le serveur de la région du compte et limiter le premier usage aux appels de consultation `cio_read_api`. Si le besoin consiste à envoyer des messages au déclenchement d’un événement, conserver le parcours dans l’outil d’envoi ou dans l’orchestrateur de l’équipe. [Modules MCP Brevo](https://developers.brevo.com/docs/mcp-protocol#available-servers) · [MCP Customer.io](https://docs.customer.io/ai/mcp/get-started/)

> Pour cette campagne ou ce parcours, relève les messages envoyés, les clics et les désabonnements quand ces chiffres sont disponibles. Précise la période et le dénominateur de chaque taux.

Vérifier un envoi dans le tableau de bord. Pour une automatisation, faire aussi le test avec un destinataire interne éligible et un contact de test désabonné, puis relancer le scénario pour vérifier qu’il évite un doublon.

### Shopify pour les ventes d’une boutique

Commencer avec un rapport Shopify Analytics ou un export des commandes limité aux colonnes utiles. Si le rapport doit s’actualiser automatiquement, utiliser l’API GraphQL Admin avec le droit `read_orders`. Shopify prévoit un accès distinct pour l’historique de commandes plus ancien. [Exporter les commandes](https://help.shopify.com/en/manual/fulfillment/managing-orders/exporting-orders) · [Définition des métriques Shopify Analytics](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/analytics-fields) · [Droits de l’API Shopify](https://shopify.dev/docs/apps/build/authentication-authorization/manage-access-scopes)

> Fais le bilan de cette promotion sur la période choisie. Compte les commandes distinctes portant le code, indique le montant des remises et précise comment les remboursements entrent dans le résultat.

Vérifier le nombre de commandes dans Shopify. Le code de remise renseigne sur son utilisation. Pour attribuer une commande à une campagne, utiliser la source d’acquisition disponible et documenter les cas où elle reste inconnue.
