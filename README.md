# BGI wallpapers

Les images de ce dépôt public sont accessibles à tous. Les applications BGI consultent `catalog.json` au démarrage puis toutes les cinq minutes et au retour en ligne. GitHub peut mettre jusqu'à cinq minutes à diffuser les modifications.

## Ajouter un fond d'écran

1. Ajouter une image PNG, JPG, JPEG ou WebP à la racine de la branche `main`. Utiliser un nom composé uniquement de lettres minuscules, chiffres, tirets et points, par exemple `montagne-2027.jpg`.
2. Ajouter une entrée dans le tableau `wallpapers` de `catalog.json` :

```json
{
  "version": 1,
  "wallpapers": [
	{
	  "id": "montagne",
	  "file": "montagne-2027.jpg",
	  "names": {"fr": "Montagne", "en": "Mountain", "es": "Montaña"}
	}
  ]
}
```

L'identifiant est unique et immuable, composé de lettres minuscules, chiffres et tirets (1 à 64 caractères). Les trois noms sont obligatoires. Ne pas utiliser `original`, `bing`, `custom`, `plage`, `printemps`, `ete`, `automne`, `hiver` ou `starry` comme identifiant. Le catalogue accepte au maximum 100 entrées. Ne changez pas un identifiant après publication : il est mémorisé par les applications. Pour modifier une image, publiez un nouveau nom de fichier et mettez à jour `file`, afin d'éviter une ancienne version en cache. Les choix historiques restent disponibles indépendamment du catalogue.

En cas de catalogue indisponible ou invalide, les applications signalent l'erreur et conservent le dernier catalogue valide en cache. Une connexion est nécessaire pour les images qui ne sont pas déjà en cache.
