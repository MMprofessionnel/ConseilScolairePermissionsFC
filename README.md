```mermaid
    flowchart TD
    A([Début])

    B["Définir les groupes par défaut<br/>
    • TCH-ECO-DIRECTION-EDUCATION<br/>
    • TCH-ARCH-CONSCO-HC-RESTREINT-TMP"]

    C{Niveau de sensibilité<br/>= « Huis clos » ?}
    D{Niveau de sensibilité<br/>= « Public » ?}

    E{Tag contient :<br/>
    Comité de l’apprentissage parallèle dirigé<br/>
    pour élèves dispensés de fréquentation scolaire ?}

    F["Ajouter le groupe<br/>
    TCH-ECO-AGENTE-SUPERVISION-RESPONSABLE-DOSSIER"]

    G{Tag contient :<br/>
    Comité responsable des audiences de renvoi<br/>
    et d’appel à une suspension d’élèves ?}

    H["Ajouter le groupe<br/>
    TCH-ECO-AGENTE-SUPERVISION-RESPONSABLE-DOSSIER-2"]

    I{Tag contient :<br/>
    Comité d’évaluation du rendement de la direction de l’éducation<br/>
    OU Comité exécutif ?}

    J[Aucune action supplémentaire]

    K["Ajouter le groupe<br/>
    TCH-ARCH-CONSCO-HC-TMP"]

    Z([Fin])

    A --> B
    B --> C

    C -- Oui --> E
    C -- Non --> D
    D --> E

    E -- Oui --> F
    E -- Non --> G

    G -- Oui --> H
    G -- Non --> I

    I -- Oui --> J
    I -- Non --> K

    F --> Z
    H --> Z
    J --> Z
    K --> Z
```
