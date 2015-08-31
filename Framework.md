# Framework
## Game
##### setScene(Scene scene)
Sätter nuvarande scenen och kallar på respektive onPause() och onResume().

## Scene
Håller koll på alla objekt i en viss scen i spelet, och sköter updatering och ritning av dem.

##### getCamera()
Returnerar kameran som används när objekt ritas.

##### getUiCamera()
Returnerar kameran som används när UI ritas.

##### addObject(GameObject object)
Lägger till ett objekt i scenen, och ger objektet en referens till sin scen.

##### removeObject(GameObject object)
Tar bort ett objekt från scenen, och kallar onDestroy() på det.

##### onCreate()
Kallas när scenen skapas.

##### onPause()
Kallas när spelet bytar scen från denna till en annan.

##### onResume()
Kallas när spelet bytar scen till denna.

##### update()
Updaterar alla objekt.

##### draw()
Ritar alla objekt.

##### drawUi()
Kallas efter alla objekt har ritas, och kallar på samma metod i alla objekt.

## GameObject
En instans av ett objekt i spelet.

##### getScene() 
Returnerar scenen detta objekt existerar i.

##### onAdd(Scene scene)
Kallas när objektet läggs till i en scen.

##### onRemove()
Kallas när objektet tas bort från en scen.

##### update()
Kallas varje gång scenen uppdateras.

##### setDepth()
Sätter detta objekts djup och sorterar listan i scenen.

##### draw() 
Kallas varje gång scenen ritas.
Ritar objektets animation automatiskt, med dess position, storlek och rotation.

##### drawUi() 
Kallas när scenen ritar UI.