# Architecture cible — version 0.1

## Objectif

Exposer une API commune pour des modèles de langage, en répartissant les requêtes vers plusieurs nœuds d'inférence exploités par des hébergeurs indépendants.

## Composants envisagés

- **Passerelle API** : authentification, compatibilité OpenAI, streaming, quotas, limites de débit et journalisation minimale.
- **Registre des nœuds** : capacités déclarées, modèles disponibles, état de santé, version logicielle, région et politiques locales.
- **Planificateur** : sélection d'un nœud selon le modèle, la capacité, la latence, les règles de résidence et la charge.
- **Nœud d'inférence** : moteur tel que vLLM, llama.cpp ou SGLang, selon le matériel et le modèle.
- **Observabilité** : métriques agrégées sans contenu des prompts, suivi des coûts énergétiques et financiers.
- **Portail membre** : création de compte, clés API, quotas, historique de consommation agrégé et documentation.

## Principes d'interopérabilité

- API compatible OpenAI comme interface initiale.
- Prise en charge du streaming et des appels d'outils après validation de compatibilité.
- Intégration ciblée avec OpenCode.
- Formats et protocoles documentés ; possibilité de remplacer chaque composant.

## Sécurité et confidentialité

- TLS partout ; secrets hors dépôt.
- Aucun prompt dans les journaux applicatifs par défaut.
- Pas d'entraînement sur les prompts par défaut.
- Politique de rétention publiée et configurable.
- Isolation des nœuds, authentification mutuelle et contrôle des mises à jour.
- Analyse des dépendances, SBOM, signatures et procédure de réponse aux incidents.
- Possibilité pour un hébergeur de refuser un modèle ou une catégorie de requête.
- Les données envoyées à un nœud sont traitées selon la politique de cet hébergeur : cette frontière doit être visible pour l'utilisateur.

## Questions à résoudre avant le pilote

1. Faut-il router une conversation entière vers le même nœud pour préserver le cache et le contexte ?
2. Comment gérer les modèles avec licences différentes et restrictions d'usage ?
3. Comment mesurer et répartir le coût électrique, le matériel, le réseau et la maintenance ?
4. Comment traiter les nœuds intermittents et les contributions GPU domestiques ?
5. Quel mécanisme de quotas protège la capacité sans pénaliser les petits collectifs ?
6. Quel modèle de menace et quel audit sont nécessaires avant une ouverture publique ?

## Hors périmètre du premier prototype

- Entraînement distribué de modèles.
- Génération d'images, audio ou vidéo.
- Garantie de disponibilité 24/7.
- Promesse de performances équivalentes aux grands services commerciaux.
- Hébergement de données sensibles sans audit et cadre contractuel.
