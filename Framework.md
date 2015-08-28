# Framework
## Scene
Håller koll på alla objekt i en viss scen i spelet, och sköter updatering och ritning av dem.

##### addObject(GameObject object)
Lägger till ett objekt i scenen, och ger objektet en referens till sin scen.

##### removeObject(GameObject object)
Tar bort ett objekt från scenen, och kallar onDestroy() på det.

##### onCreate()
Kallas när scenen skapas.

#### onPause()
Kallas när spelet bytar scen från denna till en annan.

##### onResume()
Kallas när spelet bytar scen till denna.

##### update()
Updaterar alla objekt.

##### draw()
Ritar alla objekt.


## GameObject
En instans av ett objekt i spelet.

##### getScene() 
Returnerar scenen detta objekt existerar i.

##### update()
Kallas varje gång scenen uppdateras.

##### draw() 
Kallas varje gång scenen ritas.
Ritar objektets animation automatiskt, med dess position, storlek och rotation.