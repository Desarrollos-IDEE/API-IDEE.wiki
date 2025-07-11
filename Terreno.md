La fuente de datos "_terrain_" proporcionan información sobre las elevaciones y características del terreno.

1.- En el constructor del mapa:

``` javascript 
const mapjs = new IDEE.map({
  container:'map',
});
Nota: simplemente con crear en mapa ya se dispone de una capa terreno añadida por defecto.
``` 

2.- Mediante los métodos addTerrain/addLayers:
``` javascript 
const terrain = new M.layer.Terrain({
  url: 'https://qm-mdt.idee.es/1.0.0/terrain',
  name: 'MDT_Terrain',
  legend: ‘Terreno’
});
map.addLayers(terrain)
Nota: no es posible añadir más de una capa terreno a la vez, por lo que se debe eliminar la capa terreno que se añade por defecto antes de añadir otra.
``` 



