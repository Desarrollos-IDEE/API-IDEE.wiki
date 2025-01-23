De manera inicial, partimos de un [ejemplo de estructura de los plugin](https://github.com/gdtel-cnig-develop/ejemplo-plugin) que dispone ya de los ficheros que se describen en esta guía y que simplifica en gran medida el trabajo del programador

**Fachada e implementación**  

En el desarrollo son importantes los conceptos de **fachada** e **implementación**. Uno de los objetivos del API es independizar en medida de lo posible los desarrollos funcionales de las librerías de mapas en la que se apoyan (open layers, leaflet, etc.), de modo que adaptar un desarrollo a una nueva librería de mapas implique rehacer la menor parte posible.

El API presenta una fachada común a todas las implementaciones con la que el desarrollador podrá realizar la mayoría de acciones. Bajo esta fachada están las distintas implementaciones que realizan las acciones concretas con las librerías en las que se basan.

Por tanto, a la hora de desarrollar un plugin es muy importante llevar a cabo todas las operaciones independientes de la librería de mapas base a la fachada del mismo, y dejar en la implementación las acciones que sí están ligadas a la librería base.  

**Referencias**  

Por último destacar que, como complemento a esta guía, el desarrollador siempre tendrá de referencia el código fuente de los plugins ya desarrollados: ../wiki/Plugins