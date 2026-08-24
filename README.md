# Soulforge Realms releases

Repository pubblico binary-only delle release di Soulforge Realms.

Ogni release pubblicata contiene esclusivamente:

- il JAR del mod;
- `SHA256SUMS.txt`;
- note di rilascio e changelog;
- la matrice delle piattaforme supportate.

Gli artefatti verificati arrivano dal repository privato tramite una deploy key
con scrittura limitata a questo solo repository. Ogni directory
`releases/<tag>` viene validata da GitHub Actions prima di creare o aggiornare
la corrispondente GitHub Release. L’handoff è immutabile: lo stesso tag può
essere ripetuto solo quando i sei file coincidono byte per byte.

## Compatibilità

La serie 2.0 richiede Minecraft 26.2, NeoForge 26.2.0.57 e Java 25.

**È obbligatorio creare un mondo nuovo.** I mondi Soulforge Realms 1.x e i
mondi creati con un’altra alpha 2.0 non sono supportati e vengono rifiutati
intenzionalmente.

Il codice sorgente è conservato in un repository privato e non viene
distribuito da questo repository.

Licenza: All Rights Reserved.
