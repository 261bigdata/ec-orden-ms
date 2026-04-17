## Convencion de puertos

Base por microservicio:

- `db interna/base`: `90N0`
- `app interna`: `90N1`
- `db dev`: `19N0`
- `app dev`: `19N1`
- `db prod`: `29N0`
- `app prod`: `29N1`

Para `ec-orden-ms` se usa `N=2`, por lo que queda:

- `db interna/base`: `9020`
- `app interna`: `9021`
- `db dev`: `19020`
- `app dev`: `19021`
- `db prod`: `29020`
- `app prod`: `29021`

## Convencion de proyecto

```text
Group Id:     com.upeu
Artifact Id:  ec-orden-ms
Package Name: com.upeu.ec.ordenms
```
