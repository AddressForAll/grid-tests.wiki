A seguir algumas opções de "ponto de partida" ou de "trabalho com módulo específico".

## Reprodução da carga original

Para conferir/validar processos, reproduzindo o processo de carga da Grade IBGE original, basta usar o makefile.

## Usando a grade compacta zipada

Baixar a cópia (de apenas 24M) de http://git.AddressForAll.org/grid-tests/raw/main/data/grade_ibge1km_pop2010.zip

Como o COPY foi ralizado com `SELECT gx,gy, pop, pop_fem_perc, is_urban::int as is_urban`, para recuperar podemos usar
```sql
CREATE TABLE grade_ibge_1kmcenters (
  gx int,
  gy int,
  pop int NOT NULL,
  pop_fem_perc smallint NOT NULL CHECK(pop_fem_perc BETWEEN 0 AND 100),
  is_urban smallint NOT NULL,
  UNIQUE(gx,gy)
);
-- supondo que unzip realizado em /tmp/ teremos:
COPY grade_ibge_1kmcenters FROM '/tmp/grade_ibge1km_pop2010.csv' CSV HEADER;  
```
