Installation : 

# Étape 1 : Forker le dépôt officiel

    Rends-toi sur le dépôt officiel Home Assistant :
        [github.com/home-assistant/core](https://github.com/home-assistant/core)
    Clique sur le bouton Fork pour créer ton propre dépôt dérivé sur ton compte GitHub.

Ton nouveau dépôt sera accessible via :

git@github.com:XBoschPro/core.git

# Étape 2 : Configurer Git localement avec SSH (si non déjà effectué)

Clone ton fork en local via SSH :

git clone git@github.com:XBoschPro/core.git home-assistant-core

Configure le dépôt officiel en tant que source (upstream) pour faciliter les mises à jour :

cd home-assistant-core
git remote add upstream git@github.com:home-assistant/core.git


# Workflow complet recommandé pour tes développements :
✅ Créer une branche dédiée pour chaque fonctionnalité

Pour chaque fonctionnalité, crée une branche distincte :

git checkout -b nouvelle_fonctionnalité

    Exemple :

git checkout -b integration_hems_energy_meter

✅ Réaliser et sauvegarder tes développements :

Travaille sur ta fonctionnalité, puis une fois satisfait :

git add .
git commit -m "Ajout fonctionnalité XYZ"
git push -u origin nouvelle_fonctionnalité

Explications :

    git add . : prépare tous les fichiers modifiés.
    git commit : valide les modifications.
    git push -u origin ... : envoie ta branche vers GitHub et définit la branche distante par défaut.



#Synchroniser régulièrement avec Home Assistant officiel

Pour garder ta branche dev synchronisée avec les évolutions officielles :

    Mets à jour ta branche de référence (dev) avec le dépôt officiel :

git checkout dev
git fetch upstream
git rebase upstream/dev
git push origin dev

⚠️ Gestion des conflits potentiels :

Si Git signale un conflit pendant le rebase, voici les étapes claires à suivre :

    Ouvre VS Code qui t’indiquera précisément où se situent les conflits.
    Résous manuellement les conflits (VS Code facilite cela visuellement).
    Une fois les conflits résolus :

git add fichier_resolu.yaml
git rebase --continue

Puis pousse les modifications après résolution :

git push --force-with-lease origin dev


# Intégrer les mises à jour officielles à tes branches fonctionnelles

Pour appliquer les mises à jour officielles à tes branches existantes (ex. nouvelle_fonctionnalité) :

git checkout nouvelle_fonctionnalité
git rebase dev
git push --force-with-lease origin nouvelle_fonctionnalité

Cette commande garantit que ta branche reste proprement alignée avec les nouveautés Home Assistant tout en gardant ton historique personnel propre.



#Workflow résumé clair et rapide :

    dev : toujours synchronisée avec l’officiel.
    Branches personnelles : développements spécifiques.
    Workflow simple :
        git checkout -b fonctionnalité
        git commit -m "..."
        git push origin fonctionnalité
        Mettre régulièrement à jour :

git checkout dev
git fetch upstream
git rebase upstream/dev
git push origin dev

git checkout fonctionnalité
git rebase dev
git push --force-with-lease origin fonctionnalité

