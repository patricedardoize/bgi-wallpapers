# BGI wallpapers

Ce dépôt et ses images sont publics. `catalog.json` est l'unique catalogue des fonds statiques des applications BGI. Les applications le consultent au démarrage, toutes les cinq minutes et au retour en ligne. GitHub peut mettre jusqu'à cinq minutes à diffuser les modifications.

## Ajouter un fond d'écran

1. Ajouter une image PNG, JPG, JPEG ou WebP à la racine de la branche `main`. Le nom utilise uniquement des lettres minuscules, chiffres, tirets et points, par exemple `montagne-2027.jpg`.
2. Ajouter une entrée dans le tableau `wallpapers` de `catalog.json`, en conservant les autres entrées :

```json
{
  "id": "montagne",
  "file": "montagne-2027.jpg",
  "names": {"fr": "Montagne", "en": "Mountain", "es": "Montaña"}
}
```

L'identifiant est unique et immuable : 1 à 64 lettres minuscules, chiffres ou tirets, commençant et finissant par une lettre ou un chiffre. Les identifiants `bing`, `custom` et ceux commençant par `remote-` sont réservés. Les trois noms sont obligatoires et limités à 100 caractères. Au maximum 100 entrées sont autorisées.

`file` est l'image du thème clair, également utilisée en sombre si aucune variante n'est fournie. Pour une image différente en mode sombre, ajouter `"darkFile": "montagne-nuit-2027.jpg"`. Les fichiers sont à la racine et les noms ne doivent contenir ni chemin ni `..`. Pour modifier une image, publier un nouveau nom de fichier et mettre à jour le catalogue pour éviter une ancienne version en cache. Ne pas changer un identifiant après publication : il est mémorisé par les applications.

Les huit images historiques forment sept entrées : `original` utilise `original-light.png` et `original-dark.png`. Les autres fichiers correspondent chacun à une entrée. Retirer une entrée retire le choix au prochain rafraîchissement ; si elle était sélectionnée, le premier choix restant est sélectionné.

Si le catalogue est indisponible ou invalide, les applications signalent l'erreur et conservent leur dernier catalogue valide en cache. Sans catalogue en cache, seuls Bing et les images personnalisées sont proposés. Une connexion reste nécessaire pour les images absentes du cache WebView2.
