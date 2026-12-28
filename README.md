# Jurinitial · plugin de recherche juridique

Chercher, lire et vérifier des décisions dans les bases de Jurinitial. Le plugin n’utilise aucun connecteur tiers : toutes les réponses viennent du fonds Jurinitial.

## Ce qu’il contient

| Composant | Rôle |
|---|---|
| Compétence `guide` | Choisir la base, bien formuler, comprendre les alertes et les limites |
| Compétence `demarrer` | Vérifier la connexion et annoncer les bases et leur période |
| Compétence `recherche` | Trouver des décisions par référence ou par mots de la matière |
| Compétence `verifier` | Contrôler une citation : présence, zone de la décision, alertes d’attribution |
| Compétence `textes` | Retrouver un texte (code, loi, convention collective, texte européen, doctrine fiscale, circulaire) à la bonne version |
| Compétence `contradictoire` | Chercher ce qui soutient une thèse, la contredit ou y fait exception |
| Agent `verificateur` | Relire des citations sans connaître la thèse défendue |

Le plugin est facultatif : le connecteur Jurinitial fonctionne sans lui. Dans une conversation ordinaire de Claude, l’agent n’est pas chargé (seulement dans Cowork et Claude Code), les compétences le sont.

Rien ne se lance tout seul : ces consignes servent quand vous posez une question. Certaines décrivent des bases qui ne sont pas encore ouvertes. Pour connaître celles du jour, demander « démarre Jurinitial ».

## Confidentialité

Utiliser des termes abstraits et des références publiques. Ne transmettre aucune donnée confidentielle de dossier. Le client IA reçoit les recherches et les résultats. Les requêtes transitent par Cloudflare puis le serveur de Jurinitial. Le journal enregistre le titulaire, l’outil, la date et la durée, pas le texte des recherches. Durées et prestataires : https://jurinitial.initial.legal/confidentialite. Garder son mot de passe secret.

## Installation

Le connecteur suffit pour chercher. Ce plugin est facultatif : il apprend à Claude à bien s’en servir.

1. **Le connecteur d’abord.** Dans Claude, ouvrir « Plug-ins », « Ajouter », « Ajouter un connecteur personnalisé ». Nom : Jurinitial. Adresse : https://jurinitial.initial.legal/mcp. Garder la connexion OAuth, puis choisir « Créer un compte » ou se connecter. La formule gratuite n’accepte qu’un connecteur de ce type. Avec Team ou Enterprise, un propriétaire de l’organisation l’ajoute d’abord, puis chacun se connecte.
2. **Le plugin ensuite.** Au même endroit (« Plug-ins », « Ajouter »), choisir « Ajouter une marketplace » et coller https://github.com/initial-legal/jurinitial-plugin. Laisser « Synchroniser automatiquement » activé, cliquer sur « Synchro », puis sur « Ajouter » dans la page du plugin Jurinitial.
3. **Les mises à jour.** Avec « Synchroniser automatiquement » activé, les nouvelles versions arrivent seules, sans fichier à importer.
4. Dans une nouvelle conversation, activer Jurinitial (bouton « + », « Connecteurs »), puis demander « démarre Jurinitial » ou « comment utiliser Jurinitial ? ».

Si Claude est en anglais : « Plugins », « Add », « Add marketplace », réglage « Sync automatically ».

**Plugin déjà importé par fichier ?** Il ne se met pas à jour seul. Le retirer, puis suivre l’étape 2.

**Team ou Enterprise.** Un propriétaire de l’organisation peut avoir bloqué l’ajout d’une marketplace. Il peut alors importer lui-même le fichier du plugin (« Importer un plug-in »), à demander par la page d’aide, https://jurinitial.initial.legal/aide, et à renouveler à chaque version.

**Claude Code.** `/plugin install jurinitial --marketplace initial-legal/jurinitial-plugin`

Ce plugin est fait pour Claude. Il n’a pas été essayé dans ChatGPT.

## Licence

MIT, pour les textes de ce plugin seulement. Le nom et le logo Jurinitial ne sont pas couverts par la licence MIT : tous droits réservés. Le service Jurinitial a ses propres conditions : https://jurinitial.initial.legal/conditions.
