# ResourceReader
Läser speldata från filer i assets-mappen.  

### Formatet
Exempel:  

```
object: {
aString: value;
anInt: 100;
someFloat: 123.33; 
aList: val1, val2;
aBool: true;
}
```

Varje variabel är separerad av semikolon, namn och värde av vanligt kolon.  Inga citat eller liknande bör inkluderas.  Notera att listor endast kan vara är strings (om du inte parsar dem själv), och element separeras av komma.  Notera att whitespace inte spelar någon roll.  

Flera objekt kan finnas i samma fil, men tänk på att läsningen blir annorlunda då.

### Att läsa
Du får använda en resourceReader för varje objekt.  
Om det bara finns ett objekt i din fil kan du alltså använda en resourceReader:
```Java
ResourceReader r = new ResourceReader("someDataFolder/file.gd"); // where the root folder is /Assets
String s = r.getString("aString");
String[] list = r.getList("aList");
float f = r.getFloat("someFloat");
```
Om det finns flera objekt använder du ResourceReader.readObjectList(), som returnerar ett array av ResourceReaders.  
Exempel:
```Java
ArrayList<TileType> out = new ArrayList<TileType>();
for (ResourceReader r : ResourceReader.readObjectList(Gdx.files.internal("tiletypes.gd"))) {
	out.add(new TileType(r));
}
return out;
```