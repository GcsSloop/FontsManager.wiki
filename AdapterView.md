# 适配器视图(AdapterView)

常用的适配器视图有Spinner，ListView 和 GridView，他们都直接或者间接继承自AdapterView，当然也包括新星RecyclerView，它虽然没有继承自AdapterView，但原理也是一样的。

对于这一类View，由于子View会增加或删除，所以需要在子View添加之时进行字体的替换，一般在Adapter或者ViewHolder中。



