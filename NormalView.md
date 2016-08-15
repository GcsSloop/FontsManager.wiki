# 静态视图(StaticView)

静态视图指加载完成后不会随意的添加或删除子View的视图，对于这类视图可以在初始化时进行字体替换。

Static view is not add or remove ChildView after loading, for such views can be font substitution at initialization time.

``` java
FontsManager.changeFonts(view);

FontsManager.changeFonts(viewGroup);
```