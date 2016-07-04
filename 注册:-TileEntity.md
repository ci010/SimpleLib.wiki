# @ModTileEntity
此注解能够注册TileEntity。等同于`GameRegistry.registerTileEntity(Class,String)`。

此注解的对象为继承了`TileEntity`的类，需要其拥有`public`无参的构造函数。

此注解有一个参数`name()`，用于注册时的名字。若保持默认值，名字将会从类名种推断。

## @ModTileEntity.Render
此注解是`@ModTileEntity`的附属注解，能够注册TileEntity的渲染类。

其目标对象为继承了`TileEntitySpecialRenderer`的类，此类同样需要有`public`无参的构造函数