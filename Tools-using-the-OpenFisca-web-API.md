## End-user applications

| Name | Aim | Endpoint | API connection | Source |
|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------|---------------------------|----------------------------------------------------|
| [Pa-Comp](https://pa-comp.firebaseapp.com) | Estimation de l'incidence d'un divorce ou d'une séparation sur le budget d'un couple par le calcul des pensions alimentaires. | `calculate` | ? | [`scenaristeur/Pa-Comp`](https://github.com/scenaristeur/Pa-Comp) |
| [Mes Aides](https://mes-aides.gouv.fr) | Simulateur de prestation sociales à destination des particuliers et des personnes qui les accompagnent. | `calculate` | Transformed on the server | [`sgmap/mes-aides-api`](https://github.com/sgmap/mes-aides-api) |
| PNDS | Portail National des Droits Sociaux. | `calculate` | Copy of `mes-aides-api`? | _Private source_ |
| [Simulateur de coût d'embauche](https://embauche.beta.gouv.fr) | Estimer le prix d'une embauche en France | `formula` | Direct | [`sgmap/cout-embauche`](https://github.com/sgmap/cout-embauche/) |

## Developer tools

- [Pa-Comp OpenFisca requests visualiser](https://pa-comp.firebaseapp.com/bower_components/openfisca-pension/outils/).