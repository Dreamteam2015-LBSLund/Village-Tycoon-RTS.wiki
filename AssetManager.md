# AssetManager
Håller koll på alla assets.

### load()
Laddar alla texturer. Allt ska ligga på ett spritesheet, i ```Assets/textures/spritesheet.png```, och texturernas namn och positioner ska ligga i ```data.t``` i samma mapp. Den filen ska se ut som följande:  
```
textureName: x, y, w, h
otherTexture: 100, 20, 10, 20
```
där x, y, w, h är ints som beskriver texturens position och storlek.

### get(String texture)
Returnerar en textureRegion med samma namn, som laddats ur filen i load, eller null om den inte finns.  
Exempel:  
```java
AssetManager.load();
TextureRegion r = AssetManager.get("otherTexture"); // = new TextureRegion(100, 20, 10, 20);