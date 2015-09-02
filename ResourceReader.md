# ResourceReader
Läser speldata från filer i assets-mappen. Datan ska se ut som följande:  

### Formatet
Exempel:  

```
aString: value
anInt: 100 
someFloat: 123.33 
aList: val1, val2
aBool: true
```

Varje variabel är separerad av newline.  Inga citat eller liknande bör inkluderas.  Notera att listor endast kan vara av strings, och element separeras av komma.  

### Att läsa
```Java
ResourceReader r = new ResourceReader("someDataFolder/file.sd"); // where the root folder is /Assets
String s = r.getString("aString");
String[] list = r.getList("aList");
float f = r.getFloat("someFloat");
```