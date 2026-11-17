# ADR-006 — Frigo partagé : état dans un paramètre d'URL, sans serveur

**Date** : 2026-11-17
**Statut** : Accepté
**Décideur** : Vincent Clair
**Sujets liés** : ADR-001 (site statique Hugo / Cloudflare Pages, conservé tel quel)
**Palier d'outillage** : 1 — natif plateforme (`URLSearchParams`, `history.replaceState`, `sessionStorage`, `navigator.share`). Aucune dépendance ajoutée.
**Déclencheur d'irréversibilité** : dès qu'un lien d'invitation est envoyé, son format devient un contrat public hors de notre contrôle (messageries, favoris, notes). Changer le format ou l'ordre du registre de bits après coup casserait tous les liens déjà partagés (ils décoderaient un autre frigo), ou impose de maintenir deux décodeurs indéfiniment. Le coût de sortie dépasse une journée dès le premier lien en circulation.

## Contexte

Le filtre frigo vit dans `localStorage` (README, `fridge.js`). On veut permettre d'inviter quelqu'un à consulter son frigo, sans backend, sans compte, sans synchronisation. Un invité consulte, ne modifie jamais le frigo sans avertissement, et peut soit revenir à l'état partagé, soit repartir de zéro en devenant hôte.

Contrainte découverte à la lecture du code : la liste `FRIDGE` est **générée et triée par Hugo** à partir du frontmatter des recettes. Ajouter un ingrédient décale donc les positions de tous les suivants. Un index ne peut donc pas s'appuyer sur `FRIDGE` tel quel. On veut pourtant un lien court.

## Décision

1. **Le lien est l'état.** L'invitation est `https://kanpai0.co/?f=1.Ab3xYz` : un marqueur de version (`1`), un point, puis un **masque de bits** encodé en base64url (~6 caractères pour ~26 ingrédients, sans caractère à échapper dans une query string). Le paramètre de requête est préféré au hash parce qu'il est visible côté serveur : les ouvertures d'invitation restent mesurables sans JS, à condition que les analytics Cloudflare exposent la query string (à vérifier sur le plan du domaine). Une balise `<link rel="canonical">` sur l'accueil évite que les liens `/?f=…` postés publiquement soient indexés comme doublons.
2. **Registre de bits append-only.** Une liste `FRIDGE_BITS` dans `fridge.js` donne à chaque slug sa position de bit, indépendamment de l'ordre de `FRIDGE`. Règles : on **ajoute en fin**, on ne réordonne ni ne supprime jamais (un ingrédient retiré du site garde son entrée). Deux garde-fous mécaniques : un test unitaire fige le préfixe actuel de la liste (un réordonnancement casse le build), et `check-content` exige que chaque slug de `FRIDGE` figure dans `FRIDGE_BITS`. Ajouter un ingrédient devient une 4ᵉ étape de l'invariant frigo.
3. **Bit inconnu ignoré, jamais bloquant.** Un bit hors du registre, ou d'un ingrédient qui n'est plus dans `FRIDGE`, est ignoré. Le décodage ne lève pas d'erreur.
4. **Marqueur de version dans le lien.** Un futur format (`2`) cohabite avec `1`, sans ambiguïté.
5. **Mode invité en lecture seule.** Si un paramètre `f` valide est présent, le frigo affiché est celui du lien. Rien n'est écrit dans `localStorage`. L'état invité est mémorisé en `sessionStorage` pour survivre à la navigation entre pages, et s'efface avec l'onglet. Un nouveau lien remplace l'état invité courant (la page se recharge, `init()` repart de zéro).
6. **Sortie du mode invité** : « Quitter » retire le paramètre (`history.replaceState`) et vide le `sessionStorage` et rend le frigo personnel de l'invité, intact. « Le garder pour moi » copie le frigo partagé dans `localStorage` en **remplaçant** le frigo existant, après confirmation. Retrouver l'état partagé initial = recharger le lien, aucun bouton dédié.
7. **Anonyme.** Aucun nom d'hôte dans le lien ni dans le bandeau.

## Alternatives écartées

| Alternative | Raison du rejet |
|---|---|
| Slugs dans le lien (`1.rhum.citron-vert…`) | Stable sans registre, mais ~200 caractères au pire : le lien est lourd à partager. Gardé comme repli si le registre devient une charge |
| Bitmask indexé sur l'ordre de `FRIDGE` | Instable : l'ordre change à chaque ajout, les liens déjà partagés décoderaient un autre frigo |
| Registre dans un fichier Hugo `data/` | Nouvelle config `dataDir` et seconde source de vérité, plus difficile à tester en Node pur |
| Bit assigné à la main sur chaque icône (`data-bit`) | Dispersé sur plusieurs fichiers, doublons faciles |
| Code court par slug (2 lettres) | Lien environ 3× plus long qu'un masque, registre nécessaire quand même |
| P2P WebRTC (Yjs, Trystero, PeerJS) | Synchro live mais exige un signaling tiers et la présence simultanée des deux appareils ; dépendance paquet et mode de panne nouveau, disproportionnés pour 24 recettes |
| Cloudflare Worker + KV / Durable Object | Seule vraie synchro asynchrone, mais rompt le « statique uniquement » d'ADR-001 et introduit un état serveur à opérer. Rouvrir si la synchro live devient un besoin avéré |
| Fragment d'URL (`/#f=…`) | Jamais envoyé au serveur : aucune mesure possible sans JS. Ouvrir un second lien dans un onglet déjà sur l'accueil ne recharge pas la page, il faut écouter `hashchange`. Seul avantage, aucune canonical à ajouter |
| Conserver le paramètre seul comme état (sans `sessionStorage`) | Perdu dès qu'on navigue vers une autre page puis qu'on revient à l'accueil |
| Écrire le frigo partagé dans `localStorage` à l'arrivée | Écrase le frigo de l'invité sans qu'il l'ait demandé |

## Conséquences

- Aucune infrastructure, aucune donnée personnelle collectée ; le lien se partage par n'importe quel canal (`navigator.share` sur mobile, copie sinon).
- Le partage est un **instantané** : pour mettre à jour, l'hôte renvoie un nouveau lien. Pas de synchro automatique, assumé.
- Le format `1` et l'ordre de `FRIDGE_BITS` sont désormais figés ; tests unitaires : aller-retour encode/decode, préfixe du registre épinglé, bit inconnu, paramètre malformé, paramètre vide.
- Ajout d'une balise canonical sur l'accueil (gain SEO indépendant de cette feature).
- Coût : une étape de plus à chaque ajout d'ingrédient (ajouter le slug en fin de `FRIDGE_BITS`), signalée par `check-content` si oubliée.
- Tout changement de format passe par une version `2`, avec `1` toujours décodable.

Source : specs/2026-11-09-1105-shared-fridge/plan.md
