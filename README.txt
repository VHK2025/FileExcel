

Aller dans le repertoire de travail
    cd C:\temp\FileExcel
Ouvrir le fichier FileExcel

gitHub
    Créer un dépôt "FileExcel"

    … ou créez un nouveau référentiel sur la ligne de commande
    echo "# FileExcel" >> README.md
    git init
    git add README.md
    git commit -m "first commit"
    git branch -M main
    git remote add origin git@github.com:VHK2025/FileExcel.git
    git push -u origin main

    … ou pousser un dépôt existant à partir de la ligne de commande
    git remote add origin git@github.com:VHK2025/FileExcel.git
    git branch -M main
    git push -u origin main

Supprimer un fichier du dépôt
    Cas 1 : Tu veux supprimer le fichier du dépôt ET du dossier local
        git rm README.txt
        git commit -m "Supprime README.txt"
        git push

    Cas 2 : Tu veux le supprimer du dépôt, mais le garder localement

    👉 Exemple : tu veux garder get_around_delay_analysis.xlsx sur ton PC, mais ne plus qu’il soit suivi par Git.

        git rm --cached get_around_delay_analysis.xlsx
        git commit -m "Retire get_around_delay_analysis.xlsx du suivi Git"
        git push


# 1) Récupère les commits distants et rejoue les tiens par-dessus
git pull --rebase origin main

# 2) S’il y a un conflit (probable sur README.txt) :
#    - ouvre le fichier, garde la bonne version, supprime les marqueurs <<<<<<< ======= >>>>>>>
#    - puis :
git add README.txt
git rebase --continue

# 3) Envoie après rebase
git push
