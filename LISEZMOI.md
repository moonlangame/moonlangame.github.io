# MoonLAN en ligne — mode d'emploi

## Contenu du dossier

- `index.html` : le jeu complet (télécommande, écran de la classe, tablettes, règles, codex).
- `textes/regles.md` et `textes/cgu.md` : les règles et les CGU, **modifiables à la volée**.
- `.nojekyll` : fichier vide qui demande à GitHub de servir les fichiers tels quels.
- `sons/` (à ajouter) : ton dossier de musiques et d'effets, tel que tu l'utilises déjà. Sans lui, le jeu joue ses sons de secours synthétisés.

## Mettre le site en ligne (GitHub Pages)

1. Nouveau dépôt **public**, par exemple `moonlan`.
2. Glisse-dépose le **contenu** de ce dossier (`index.html`, `.nojekyll`, `LISEZMOI.md`, `textes/` et ton `sons/`), puis **Commit changes**.
3. **Settings → Pages** : *Deploy from a branch*, branche `main`, dossier `/ (root)`, **Save**.
4. Une minute plus tard : `https://TON-PSEUDO.github.io/moonlan/`.

## Le relais

MoonLAN utilise **le même relais que Pi-ckles** (`wss://pi-ckles-github-io.onrender.com`), déjà réglé par défaut : rien à faire de plus, à condition d'avoir poussé la dernière version de `relais/server.js` (jusqu'à 100 connexions par salle).

## Modifier les règles ou les CGU

Modifie `textes/regles.md` ou `textes/cgu.md` directement sur GitHub (icône crayon), puis **Commit**. Le jeu relit ces fichiers à chaque ouverture de la page : pas besoin de toucher à `index.html`.

Syntaxe : `## Titre`, `- élément de liste`, `**gras**`, `*italique*`, `> note discrète`, `[texte](https://lien)`, ligne vide = nouveau paragraphe.

Si la page est ouverte en double-clic (sans serveur), c'est la version intégrée au jeu qui s'affiche.

## Mettre à jour le jeu

Remplace `index.html`, puis recharge la télécommande. Les tablettes détectent la nouvelle version et se rechargent seules ; si une tablette a une version différente, la télécommande le signale en orange.

## Le simulateur

`moonlan-simu.html` est un outil de réglage (équilibre, aperçu des fins). Il n'a pas besoin d'être en ligne.
