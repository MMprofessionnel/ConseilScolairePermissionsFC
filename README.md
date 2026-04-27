```mermaid
    flowchart TD
    A([Début])

    B["Toujours appliqué<br/>
    • Direction de l'éducation<br/>(Groupe TCH-ARCH-CONSCO-HC-RESTREINT)"]

    L{Niveau de sensibilité<br/>= « Huis clos restreint» ?}

    C{Niveau de sensibilité<br/>= « Huis clos » ?}
    D{Niveau de sensibilité<br/>= « Public » ?}

    E{Tags contient}

    F["Ajouter le Daphne Wallbridge<br/>(Groupe TCH-ECO-AGENTE-SUPERVISION-RESPONSABLE-DOSSIER)"]

    H["Ajouter Angèle Rivard<br/>(Groupe TCH-ECO-AGENTE-SUPERVISION-RESPONSABLE-DOSSIER-2)"]

    J[Aucune action supplémentaire]

    K["Ajouter Richard, Michelle, Mario, Karine, Angèle, Daphne et Lynn<br/>(Groupe TCH-ARCH-CONSCO-HC)"]

    Z([Fin])

    A --> B
    B --> L
    L -- Non --> C
    L -- Oui --> Z

    C -- Oui --> E
    C -- Non --> D
    D --> E

    E -- Comité de l’apprentissage parallèle dirigé pour élèves dispensés de fréquentation scolaire --> F

    E -- Comité responsable des audiences de renvoi et d’appel à une suspension d’élèves ? --> H

    E -- Comité d’évaluation du rendement de la direction de l’éducation
    OU
    Comité exécutif ? --> J
    E -- Autre --> K

    F --> Z
    H --> Z
    J --> Z
    K --> Z
```
