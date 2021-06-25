

----

## Criar varredura de células de 1km

Os centroides ou mesmo células originais podem ter seu quadrante redefinido por verificação geométrica. Tendo em mãos uma boa amostra disso, podemos então testar a equação que faz o valor normalizado de cada coordenada _xy_ resultar no valor de índice _ij_ da nova "grade de quadrantes". Uma vez homologada, a função `grade_new_quadrante()`  será fundamental para a seleção de quadrantes.
Uma array 

```sql
DROP  TABLE grade_new_cell1km_test1;
CREATE TABLE grade_new_cell1km_test1 AS  -- amostragem de 0.01 a 5% conforme CPU gerar em ~1 minuto
  SELECT grd_new.gid,
         gx, gy,
         grd_ibge.geom          
  FROM (
    SELECT lpad(ibge_prefix::text,2,'0') quad_ibge_orig, 
          geom, gx, gy
    FROM grade_ibge_1kmcells  TABLESAMPLE BERNOULLI(5)
  ) grd_ibge
  INNER JOIN grade_new_quadrantes_full grd_new
    ON grd_new.geom && grd_ibge.geom AND ST_Contains(grd_new.geom, grd_ibge.geom) 
;

CREATE or replace FUNCTION grade_new_quadrante(p_x real, p_y real) RETURNS text AS $f$
     SELECT  y::text||x::text
     FROM (
       SELECT floor( 23.299 * (p_y - 7320000.0::real)/11928000.0::real )::int as y,
              floor( 15.341 * (p_x - 2734000.0::real)/7854000.0::real )::int as x
     ) quantized
$f$ language SQL IMMUTABLE;
COMMENT ON FUNCTION strchar_interlace(text,text)
 IS 'Normaliza coordenadas Albers e calcula ID do quadrante.'
;

-- TESTA A FUNCAO:
SELECT hash=gid AS chk_equal, 
       substring(hash,1,1)=substring(gid,1,1) as first_equal, 
       COUNT(*) n
FROM (
  SELECT gid, ggeohash_ibge_test2(gx,gy) as hash
  FROM grade_new_cell1km_test1
) t
GROUP BY 1,2
ORDER BY 1,2
;
--- 
-- select newprefix=ibge_prefix as is_equalprefix, 100*count(*)/8860553.0 n from grade_ibge_1kmcenters group by 1; -- 88.77%
```
A última consulta nos permite afirmar que ~90% das células de 1km permaneceram no mesmo quadrante.

Organizando as células de 1km em conjuntos dos novos quadrantes:
```sql
CREATE TABLE grade_new_quadrantes AS
  SELECT newprefix, pop,
         CASE WHEN ST_Area(geom)=250000000000 THEN true ELSE false END is_complete,
         geom
  FROM (
     SELECT OSMcodes_br.cover_id(gx,gy) newprefix,
         SUM(pop) as pop, 
         ST_simplify( ST_UNION(geom), 0.1) as geom
     FROM grade_ibge_1kmcells
     GROUP BY 1 order by 1
  ) t
;
```

## Redefinição dos quadrantes
Cada uma das antigas células IBGE precisam agora indicar a qual novo-quadrante pertencem.

* Algoritmo ingênuo: varrer todos os pontos (cx,cy) de `grade_ibge_1kmcenters` e conferir a qual novo quadrante pertence.
* Algoritmo ideal: a cada ponto obter diretamente pela fórmula de quantização o quadrante correspodente. 

Os quadrantes 00 e 89 nos fornecem as extremidades da grade:  x_min=2734000; x_max=7854000; y_min=7320000; y_max=11928000.

## Quadrantes 

```sql
CREATE TABLE grade_ibge_quadrantes_full AS
 SELECT (4+j)::text || (5+i)::text as gid,
        5550000 + 500000*i AS cx, -- X do quadrante 25
        9600000 + 500000*j AS cy, -- Y do quadrante 25
        ibge_grid_cell( 5550000 + 500000*i, 9600000 + 500000*j, 500000/2) AS geom 
 FROM generate_series(-5, 4) sx(i), generate_series(-4, 5) sy(j)
;
-- a menor coordenada em '00' é (2800000,7350000) portanto este é o valor para normalizar e quantizar as células.

CREATE TABLE grade_new_quadrantes_full AS
 SELECT (2+j)::text || (5+i)::text as gid,
        cx, cy,
        ibge_grid_cell( cx, cy, 512000/2) AS geom
 FROM (
    SELECT *,
           5550000 + 512000*i AS cx,   -- X do quadrante 25
           8600000 + 512000*j AS cy    -- Y do quadrante 25
    FROM generate_series(-5, 4) sx(i), generate_series(-2, 6) sy(j)
) t
;
-- a menor coordenada em '00' é (?,?); É o valor para normalizar e quantizar as células.

/*
CREATE TABLE grade_new_quadrantes_full45 AS
 SELECT (4+j)::text || (5+i)::text as gid,
        5550000 + 512000*i AS cx, 
        9600000 + 512000*j AS cy,
        ibge_grid_cell( 5550000 + 512000*i, 9600000 + 512000*j, 512000/2) AS geom 
 FROM generate_series(-5, 4) sx(i), generate_series(-4, 5) sy(j)
;
*/
-----
CREATE TABLE grade_ibge_quadcenters AS 
  SELECT ibge_prefix,
         COUNT(*) n_cells1km,
         COUNT(CASE WHEN pop>0 THEN 1 ELSE NULL END) n_populated,
         SUM(pop) as pop, 
         ST_centroid( ST_Collect(geom) ) geom
  FROM grade_ibge_1kmcenters
  GROUP BY 1 order by 1
;
CREATE TABLE grade_ibge_quadcenters AS 
  SELECT ibge_prefix,
         COUNT(*) n_cells1km,
         COUNT(CASE WHEN pop>0 THEN 1 ELSE NULL END) n_populated,
         SUM(pop) as pop, 
         ST_centroid( ST_Collect(geom) ) geom
  FROM grade_ibge_1kmcells
  GROUP BY 1 order by 1
;

CREATE TABLE grade_ibge_quadrantes AS
  SELECT ibge_prefix, pop,
         CASE WHEN ST_Area(geom)=250000000000 THEN true ELSE false END is_complete,
         geom
  FROM (
     SELECT ibge_prefix,
         SUM(pop) as pop, 
         ST_simplify( ST_UNION(geom), 0.1) as geom
     FROM grade_ibge_1kmcells
     GROUP BY 1 order by 1
  ) t
;

SELECT volat_file_write(
          '/tmp/quadrantes.geojson',
          jsonb_build_object('type','FeatureCollection', 'features', a)::text
       )
FROM (
  SELECT jsonb_agg( ST_AsGeoJSON(t, 'geom', 7, true)::jsonb ) a
  FROM (SELECT ibge_prefix as quadrante, pop, ST_Transform(geom,4326) geom FROM grade_ibge_quadrantes) t
) t2;

```