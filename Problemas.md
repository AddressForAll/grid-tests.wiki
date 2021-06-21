

## Encaixe dos centroids

Ver https://github.com/AddressForAll/grid-tests/blob/main/src/BR_IBGE/step4_buildNewIBGE.sql#L19

Para diâmetro de 500m o resultado foi 

![](https://github.com/AddressForAll/grid-tests/raw/main/assets/grid-IBGE-rebuild_byBuf500.png)
 
Foi necessario usar diâmetro inferior, 495m, resultando em: 

![](https://github.com/AddressForAll/grid-tests/raw/main/assets/grid-IBGE-rebuild_byBuf495.png)

![](https://github.com/AddressForAll/grid-tests/raw/main/assets/grid-IBGE-rebuild_byBuf495-zoomOut.png)

Portanto pode estar ocorrendo um problema de projeção: correção métrica e rotação são necessárias.
Outra forma de obter o ajuste seria manualmente, usando função artezanal no lugar de `ST_Envelope()`.
