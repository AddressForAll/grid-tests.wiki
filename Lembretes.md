

----

## Criar varredura de células de 1km
Inicialmente para reproduzir a original, depois para unir 4 a 4 para ir construindo os níveis agregados.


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