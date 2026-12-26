# TS98 : Tailscale sous Windows 98

Fiche en français sur TS98, un prototype de client Tailscale pour
Windows 98, et sur l'accès à un vieux PC avec les moyens actuels.

> État au 26 décembre 2026. TS98 n'a pas été testé par l'auteur de ce dépôt.
> Ce dépôt ne contient pas TS98 et n'est pas affilié à Tailscale.

## Sommaire

- [Le projet](#le-projet)
- [Fonctions annoncées](#fonctions-annoncées)
- [Réalisation](#réalisation)
- [Disponibilité](#disponibilité)
- [Joindre un vieux PC dès maintenant](#joindre-un-vieux-pc-dès-maintenant)
- [Sécurité](#sécurité)
- [Précision sur l'article de Korben](#précision-sur-larticle-de-korben)
- [Sources](#sources)
- [Licence](#licence)

## Le projet

Andrew Cunningham, de Tailscale, a présenté TS98 lors de la
[Hack Week 2026][blog] de l'entreprise, début décembre. Il s'agit d'une
expérimentation, pas d'un produit annoncé.

## Fonctions annoncées

| Fonction | État selon le billet |
| --- | --- |
| Connexion au tailnet depuis une VM Windows 98 | Démontrée |
| Taildrop (transfert de fichiers) | Ajouté après la démonstration |
| Exit nodes, avec épinglage | Ajouté après la démonstration |
| Windows 2000 | Compatibilité préliminaire |

Le billet ne mentionne aucun essai sur du matériel d'époque.

## Réalisation

- Portage de Go vers Windows 98 avec des modèles locaux, dont Qwen.
- Pilote réseau virtuel construit avec des outils exécutés dans une machine
  virtuelle Windows 2000.
- Compétences (*skills*) dédiées au rétro-informatique pour les agents,
  tirées de sources primaires et de billets de blog.

## Disponibilité

Aucun lien de téléchargement n'est donné. Une publication sur le
[GitHub de l'auteur][github] est présentée comme possible.

Méfiez-vous des binaires « TS98 » proposés ailleurs : leur origine serait à
vérifier.

## Joindre un vieux PC dès maintenant

Un [routeur de sous-réseau][subnet] est une machine récente, allumée, sur le
même réseau local que le vieux PC. Elle relaie le trafic du tailnet.

1. Installez Tailscale sur la machine passerelle.
2. Sous Linux, activez le transfert IP comme indiqué dans la documentation.
3. Annoncez uniquement l'adresse du vieux PC (exemple à adapter) :

   ```bash
   sudo tailscale set --advertise-routes=192.168.1.50/32
   ```

4. Approuvez la route dans la console d'administration.
5. Limitez l'accès avec les règles du tailnet.

## Sécurité

- Windows 98 [ne reçoit plus de correctifs][microsoft] depuis 2006.
- Le trajet entre la passerelle et le vieux PC n'est pas chiffré par
  Tailscale.
- L'approbation d'une route ne restreint pas qui peut y accéder : ce sont les
  règles d'accès qui le font.
- N'exposez pas le vieux PC directement sur Internet.

## Précision sur l'article de Korben

Le résumé de [l'article][korben] indique que l'application a été portée en
Go. Le billet de Tailscale dit que c'est **Go lui-même** qui a été porté vers
Windows 98.

## Sources

- [Billet Tailscale sur la Hack Week 2026][blog]
- [Article de Korben][korben]
- [Documentation des routeurs de sous-réseau][subnet]
- [Fin du support de Windows 98 (Microsoft)][microsoft]

## Licence

Texte de ce dépôt sous licence [CC BY 4.0](LICENSE), par valorisa. Les
contenus des sources citées restent à leurs auteurs.

[blog]: https://tailscale.com/blog/hack-week-2026
[korben]: https://korben.info/tailscale-windows-98-hack-week.html
[github]: https://github.com/thomsirveaux01
[subnet]: https://tailscale.com/docs/features/subnet-routers
[microsoft]: https://www.microsoft.com/en-us/msrc/blog/2006/06/windows-98-98se-and-me-information-about-support-lifecycle-and-ms06-015
