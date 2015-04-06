Avant de perdre du temps à résoudre des problèmes d'incompatibilité, il est essentiel de savoir quelle version d'EBICS est utilisée par le serveur.

C'est l'objectif des requêtes `HEV` telles que définies par le standard.

Il s'agit d'une simple requête `POST` de type XML contenant avec le contenu suivant : 

    <ebicsHEVRequest xmlns="http://www.ebics.org/H000">
        <HostID>XXX</HostID>
    </ebicsHEVRequest>

où XXX doit être remplacé par le `HostID` de l'hôte.