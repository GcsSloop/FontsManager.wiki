# 初始化(Initialize)

**在使用之前进行初始化，你可以使用以下4种方法中任何一种进行初始化操作。**

**Initialization the fontsmanager before use, you can use any of the following four methods to initialize the FontManager.**

``` java
// NO.1
FontsManager.init(typeface);                     // use typeface

// NO.2
FontsManager.initFormAssets(context, fontPath);  // use context and path（file in Assets）

// NO.3
FontsManager.initFormFile(fontFile);             // use font file in sdcard

// NO.4
FontsManager.initFormFile(fontFilePath);         // use font filePath in sdcard
```