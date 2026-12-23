# Mes-faux-sosies-avec-agnes-ai — copie de Mahamat

## À quoi correspond ce code
Deux versions HTML de **Copie Parfaite**, sans README d'origine. Objectif : reproduire une image cible (visage/portrait ou œuvre d'art) le plus fidèlement possible par descriptions texte successives. Première ronde : l'IA produit **8 descriptions candidates** de l'image, génère 8 images, l'utilisateur désigne la plus ressemblante (« gagnante »), puis les rondes suivantes régénèrent 8 variantes à partir de la description gagnante, avec feedback libre, jusqu'à exporter le **prompt final**. Historique des rondes et diagnostic de la réponse brute du modèle sont affichés. Une clé Replicate optionnelle (DreamSim) est prévue dans une version pour mesurer la ressemblance.

On s'en sert ainsi : 1) ouvrir le HTML ; 2) coller ses clés Agnes ; 3) charger l'image à copier, choisir mode et format ; 4) lancer la ronde 1, choisir la gagnante, itérer ; 5) copier/exporter le prompt final.

Clés API : Agnes (`https://apihub.agnes-ai.com/v1`, vision + images), Replicate en option dans une version. Limites visibles : convergence lente et manuelle, ressemblance jugée à l'œil, chaque ronde coûte 8 images.

Utilité pour Mahamat : pas un produit en soi, mais la boucle « générer plusieurs candidats → choisir → affiner la description » est une bonne méthode pour obtenir un prompt fidèle à un produit ou un logo de commerce avant production en masse. À garder comme technique, pas comme brique prioritaire.
## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/Mes-faux-sosies-avec-agnes-ai
- Lien source : https://github.com/laurentvoanhofficiel-jpg/Mes-faux-sosies-avec-agnes-ai
- Copie prévue : https://github.com/mahamattahir37200-spec/Mes-faux-sosies-avec-agnes-ai
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Vidéos et visuels pour vitrine ia commerces de tours et contenu manettes sans visage.
