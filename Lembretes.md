

----

## Quadrantes 

```sql
DROP TABLE grade_ibge_quadrantes_full;
CREATE TABLE grade_ibge_quadrantes_full AS
 SELECT (4+j)::text || (5+i)::text as gid, 
        ibge_grid_cell(5550000+500000*i,9600000+500000*j,500000/2)
 FROM generate_series(-5, 4) t1(i), generate_series(-4, 5) t2(j)
;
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
  SELECT ibge_prefix,
         SUM(pop) as pop, 
         ST_simplify( ST_UNION(geom), 0.1) as geom
  FROM grade_ibge_1kmcells
  GROUP BY 1 order by 1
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