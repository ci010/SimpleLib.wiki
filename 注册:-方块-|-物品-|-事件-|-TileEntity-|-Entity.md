## @ModComponent
这个注解能够将方块和物品自动注册。等同于`GameRegistry.registerBlock(Block,String)`和`GameRegistry.registerItem(Block,String)`。

他的应用对象是继承了`Block`或`Item`的类，和@ComponentStruct的类，并且需求此类拥有一个`public`无参数的构造函数。

他只有一个参数 `name()`，决定此方块/物品的注册名字。
此参数是可选的，若保持其默认值，我们将根据类名推断其注册名，类名的大驼峰命名方式将会转换为下划线命名方式，
同时Block/Item等关键字将被自动过滤。例如`BlockTestContainer` -> `test_container`。

例如：

    @ModComponent
    public class TestBlock extends Block{...}
    
    @ModComponent
    public class TestItem extends Item{...}

## @ModHandler
此注解能够注册基于Forge的事件处理器，等同于`EventBus.register(Object)`。

该注解的应用对象为任意包含`@SubscribeEvent`方法的类。默认情况下要求此类有`public`无参的构造函数，对于特殊情况，可以使用`@Instance`来分配注册实例对象。

他有一个参数`Type[] value()`。此参数将决定这个EventHander实例会被注册到哪个EventBus里。其默认值为`Forge, FML`，既是将本EventHandler注册到MinecraftForge.EVENT_BUS和FMLCommonHandler.bus()中。在新版本中FML和Forge的EventBus已经合并了，因此并不需要太在意选择哪个参数。

`Type`是一个枚举，其值可为`FML`,`Forge`,`Terrain`和`OreGen`。其中`Terrain`代表`MinecraftForge.TERRAIN_GEN_BUS`，`OreGen`代表`MinecraftForge.ORE_GEN_BUS`。

例如：

    @ModHandler
    public class Handler{
        @SubscribeEvent
        public void onAttackPlayerCap(AttachCapabilitiesEvent.Entity event){...}
    }

## @ModTileEntity
此注解能够注册TileEntity。等同于`GameRegistry.registerTileEntity(Class,String)`。

此注解的对象是继承了`TileEntity`的类，需要其拥有`public`无参的构造函数。

此注解有一个参数`name()`，用于注册时的名字。若保持默认值，名字将会从类名种推断。

例如：

    @ModTileEntity
    public class TestTileEntity extends TileEntity 
    {
        public TestTileEntity(){...}
    }

### @ModTileEntity.Render
此注解是`@ModTileEntity`的附属注解，能够注册TileEntity的渲染类。

此注解的目标对象是一个已经`@ModTileEntity`的类。

此注解有一个参数`value()`，其值是继承`TileEntitySpecialRenderer`的类，这个类同样需要有`public`无参的构造函数。

例如：

    @ModTileEntity
    @ModTileEntity.Render(TestTileEntity.Render.class)
    public class TestTileEntity extends TileEntity 
    {
        public TestTileEntity(){...}
    
        public static class Render extends TileEntitySpecialRenderer<TestTileEntity>{...}
    }

## @ModEntity
此注解用于注册`Entity`。等同于`EntityRegistry.registerModEntity(Class,String,int,Object,int,int,boolean)`。

此注解的目标对象时继承了`Entity`的类，目标类不需要有无参构造函数，由于Minecraft的机制，需要有一个`public`并且参数为`World`的构造函数。

此注解的参数有：
* `name`：代表`Entity`的注册名称，默认情况下根据类名推断。
* `id`：代表`Entity`在这个Mod类中的id，默认情况下自动叠加。
* `trackingRange`：代表`Entity`的追踪范围，默认值为32，详情见Forge对其的说明。
* `updateFrequency`：代表`Entity`追踪的更新频率，默认值为3，详情见Forge对其的说明。
* `sendsVelocityUpdates`：代表是否追踪`Entity`的速度信息，默认值为true，详情见Forge对其的说明。

例如：

    @ModEntity
    public class TestEntity extends Entity{...}

### @ModEntity.RenderFactory
此注解是`@ModEntity`的附属注解，能够注册`Entity`的渲染工厂。

此注解的目标对象是一个已经`@ModEntity`的类。

此注解只有一个必要参数`value()`，需要一个`Class<? extends IRenderFactory<?>>`作为其值。

例如：

    @ModEntity
    @ModEntity.RenderFactory(TestEntityRenderFactory.class)
    public class TestEntity extends Entity{...}

    public class TestEntityRenderFactory implements IRenderFactory<TestEntity>{...}


