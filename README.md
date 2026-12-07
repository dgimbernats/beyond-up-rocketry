# Beyond UP rocketry: datos de los cohetes

Repositorio del equipo para rkt. Aquí viven los datos; el código de rkt está en otro repositorio.

- `checks.toml`: umbrales por defecto del equipo.
- `competitions/`: reglas de cada competencia, compartidas por todos los cohetes.
- `rockets/<id>/`: un cohete por carpeta (`rocket.toml`, `flights/`, `motors/`, `cad/`, `data/`).

Para agregar un cohete: `rkt new rocket <id> --from-ork <archivo.ork>` (cuando exista),
o copia la estructura de `rockets/major-tom/`.
