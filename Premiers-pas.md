# Premiers pas

## Créer un fichier

Crée un fichier bonjour.nova avec ce programme :

```python
nom = input("Ton prénom : ")
print(f"Bonjour {nom} !")
```

Dans PowerShell ou CMD, place-toi dans le dossier du fichier puis lance :

```powershell
nova bonjour.nova
```

Pour vérifier la syntaxe sans exécuter le programme :

```powershell
nova check bonjour.nova
```

## Exemples inclus

La commande `nova examples` liste les exemples. `nova examples python_style` lance un exemple avec indentation; `nova examples navigation` montre les chemins et dossiers.

## Mode interactif

Lance `nova` ou `nova shell`. Dans le shell Nova, les commandes commencent par deux-points : `:help`, `:pwd`, `:ls`, `:cd dossier`, `:up` et `:q`.

La navigation de Nova ne change que le dossier de son propre processus. Pour changer le dossier de PowerShell ou CMD, quitte Nova puis utilise leur commande `cd`.