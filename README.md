# BGI wallpapers

Ce dépôt et ses images sont publics. Les deux endpoints statiques sont :

- [`formats.json`](https://raw.githubusercontent.com/patricedardoize/bgi-wallpapers/main/formats.json) : liste des identifiants de formats et de leurs dimensions (`width`, `height`) en pixels.
- [`catalog.json`](https://raw.githubusercontent.com/patricedardoize/bgi-wallpapers/main/catalog.json) : liste des fonds ; les clés de `variants` et `darkVariants` sont les identifiants de `formats.json` et les valeurs les chemins des images correspondantes.

Les applications consultent les deux fichiers au démarrage, toutes les cinq minutes et au retour en ligne. GitHub peut mettre jusqu'à cinq minutes à diffuser les modifications.

## Ajouter un fond d'écran

1. Publier sur `main` trois images au format PNG, JPG, JPEG ou WebP : une miniature 320 × 180 dans `images/thumbnail`, une Full HD 1 920 × 1 080 dans `images/fullhd` et une 4K 3 840 × 2 160 dans `images/4k`. Les sources historiques sont conservées dans `images/original`. Utiliser uniquement des lettres minuscules, chiffres, tirets et points dans les noms. Fournir également les trois tailles pour toute variante sombre.
2. Ajouter une entrée dans `catalog.json`, en conservant les autres entrées :

```json
{
  "id": "montagne",
  "file": "images/fullhd/montagne-fullhd.jpg",
  "variants": {
	"thumbnail": "images/thumbnail/montagne-thumbnail.jpg",
	"fullhd": "images/fullhd/montagne-fullhd.jpg",
	"4k": "images/4k/montagne-4k.jpg"
  },
  "names": {"fr": "Montagne", "en": "Mountain", "es": "Montaña"}
}
```

Chaque fichier doit respecter les dimensions de son identifiant dans `formats.json`, y compris les variantes sombres. Les identifiants `thumbnail`, `fullhd` et `4k` sont obligatoires pour les applications actuelles ; leurs dimensions doivent rester cohérentes avec tous les fichiers correspondants. Les noms et les chemins restent inchangés pour les anciens clients.

L'identifiant est unique et immuable : 1 à 64 lettres minuscules, chiffres ou tirets, commençant et finissant par une lettre ou un chiffre. Les identifiants `bing`, `custom` et ceux commençant par `remote-` sont réservés. Les trois noms sont obligatoires et limités à 100 caractères. Au maximum 100 entrées sont autorisées.

Pour une image différente en mode sombre, ajouter `darkFile` et `darkVariants` avec les mêmes trois clés que `variants`. Les chemins doivent utiliser les dossiers indiqués ci-dessus et ne doivent pas contenir `..`. `file` et `darkFile` restent obligatoires ; pour un nouveau fond, ils peuvent désigner les fichiers Full HD. Les applications antérieures à la prise en charge des sous-dossiers doivent être mises à jour. Pour modifier une image, publier de nouveaux noms de fichier et mettre à jour le catalogue pour éviter une ancienne version en cache. Ne pas changer un identifiant après publication : il est mémorisé par les applications.

Les applications récentes utilisent la miniature dans Apparence, Full HD jusqu'à 1 920 × 1 080 pixels physiques et 4K au-delà ; elles reconsidèrent le choix au déplacement ou redimensionnement de la fenêtre. Les images historiques ont été agrandies depuis des sources 1 672 × 941 : leurs fichiers 4K n'apportent pas de détail natif supplémentaire. Bing et les images personnalisées ne sont pas concernés.

Retirer une entrée retire le choix au prochain rafraîchissement ; si elle était sélectionnée, le premier choix restant est sélectionné. Si le catalogue ou la liste des formats est indisponible ou invalide, les applications signalent l'erreur et conservent leur dernier état valide en cache. Sans catalogue en cache, seuls Bing et les images personnalisées sont proposés. Une connexion reste nécessaire pour les images absentes du cache WebView2.
