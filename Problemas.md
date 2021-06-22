

## Encaixe dos centroides

Durante o desenvolvimento do script [step4](https://github.com/AddressForAll/grid-tests/blob/main/src/BR_IBGE/step4_buildNewIBGE.sql)
tentamos mais de uma alternativa para a construção da geometria, para conferir o comportamento da progeção. A função ótima gera cada uma das coordenadas e garante o "encaixe perfeito".

```sql
CREATE FUNCTION ibge_grid_cell( cx int, cy int, d int DEFAULT 500) RETURNS geometry AS $f$
    SELECT ST_GeomFromText( format(
     'POLYGON((%s %s,%s %s,%s %s,%s %s,%s %s))',
          cx-d,cy-d, cx-d,cy+d, cx+d,cy+d, cx+d,cy-d, cx-d,cy-d
     ), 952019) AS geom
$f$ LANGUAGE SQL IMMUTABLE;
```

A função PostGIS nativa `ST_Envelope` supostamente geraria o mesmo resultado com base nos mesmos parâmetros, 
```sql
CREATE FUNCTION ibge_grid_envelope( cx int, cy int, d int DEFAULT 500) RETURNS geometry AS $f$
  SELECT ST_Envelope( ST_Transform(  ST_Buffer(ST_SetSRID(ST_MakePoint(cx,cy),952019),d),  4326 ) )
$f$ LANGUAGE SQL IMMUTABLE;
```
Mas algumas distorções ocorreram.  Para o raio de 500m o resultado foi

![](https://github.com/AddressForAll/grid-tests/raw/main/assets/grid-IBGE-rebuild_byBuf500.png)
 
Foi necessario usar raio inferior, 495m, resultando em:

![](https://github.com/AddressForAll/grid-tests/raw/main/assets/grid-IBGE-rebuild_byBuf495.png)

![](https://github.com/AddressForAll/grid-tests/raw/main/assets/grid-IBGE-rebuild_byBuf495-zoomOut.png)

E testando em outros quadrantes a distorção se mostrou sensível também à latitude (abaixo). **Conclusão**: a grade é sensível a arredondamentos e aproximações, sempre que possível tentar reproduzir com exatidão.


