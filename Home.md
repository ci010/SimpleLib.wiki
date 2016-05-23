# 什么是Capability?

Capability是MinecraftForge于1.8.9开始提供的一个API，其主要目的是让modder能够更自由却又不失兼容性地将不同的数据结构插入Minecraft的一些元素中。

比如，你想给玩家添加口渴值或者体温之类的，就可以通过这个API简单实现，具体情况在下面讨论。

此API位于 `net.minecraftforge.common.capabilities`

# 原理

MinecraftForge 让 Minecraft 中大部分的数据体——在游戏中以Object形式存在的物体，实现了接口[ICapabilityProvider](https://github.com/MinecraftForge/MinecraftForge/blob/master/src/main/java/net/minecraftforge/common/capabilities/ICapabilityProvider.java)。

被实现了`ICapabilityProvider`接口的类有:
* `ItemStack`
* `Entity`
* `TileEntity`

`ICapabilityProvider`有2个方法：
* `<T> T getCapability(Capability<T> capability, EnumFacing facing)`： 通过Capability实例和EnumFacing来获得一个类型的实例。
* `boolean hasCapability(Capability<?> capability, EnumFacing facing)`：确定这个`ICapabilityProvider`接口是否在某个EnumFacing上有某个Capability。

_注：EnumFacing的值可以为null，除了TileEntity这种有方向的，或其他modder特殊设置的东西之外，一般情况下这个参数是null，毕竟Entity和ItemStack没有方向的概念。_

通过以上2点，我们大致可以得出一个结论，即ItemStack或Entity或TileEntity中可潜在任意类型的数据结构，我们可以直接调用`getCapability`来获取他们。

那么问题来了，参数中的Capability是什么？

按照Forge的设想，Capability的实例在其中充当的角色是寻找特定数据结构的索引，就如同Map中的Key。

你基本可以将ICapabilityProvider理解为一个简单的Map，他的Key是Capability实例，而且Value是各种数据结构，至于数据结构的类型，将显式写在Capability实例的泛型参数中，而`getCapability`的过程，就将ItemStack或Entity或TileEntity中潜在的为T类型的数据，取出来了。

我们来简单看一下Capability这个类:

首先，他有3个成员变量：
* String name
* IStorage<T> storage
* Callable<? extends T> factory

其次，他的构造函数是private的，因此Forge明显不是让你来实例化。

其中名字用于和其他Capability区分，Forge自动生成的，不用管。IStorage是用来序列化的这种类型<T>的，而Callalbe则是工厂，用来new默认情况下类型为<T>的实例。

而获得真正的Capability实例的方法，是通过在某个类里将一个static的Field注解上CapabilityInject。
    @CapabilityInject

# 流程简介

假如说你想给玩家添加`体温`这个属性，那你可以写一个BodyTemperature接口

    public interface BodyTemperature{
        int getTemperature();
        void affectBy(int environment);
    }

然后你需要将这个`BodyTemperature`注册为Capability: 在preInit阶段将其注册：

    CapabilityManager.INSTANCE.register(BodyTemperature.class, new Capability.IStorage<BodyTemperature>(){...}, new Callable(){...})

在你的API类中添加：

    @CapabilityInject(BodyTemperature.class)
    public static final Capability<BodyTemperature> BODY_TEMP = null;

_注意，你需要实际实现BodyTemperature接口，并将其实例化过程写进Callable并在注册的时候注册_

然后再你的EventHander——事件处理类中添加以下方法：

    @SubscribeEvent
    public void onAttackPlayerCap(AttachCapabilitiesEvent.Entity event){
        if(event.getEntity() instance EntityPlayer){
            event.addCapability(new ResourceLocation("body:temp"), new ICapabilityProvider(){
                private BodyTemperature temp = BODY_TEMP.getDefaultInstance();
                boolean hasCapability(Capability<?> capability, EnumFacing face){
                        return capability == BODY_TEMP;
                }
                <T> T getCapability(Capability<T> cap, EnumFacing face){
                    return cap == BODY_TEMP ? temp : null;
                }
            });
    }

使用的时候，比如玩家Tick的时候通过：

    @SubscribeEvent
    public void onPlayerTick(PlayerTickEvent event){
        if(event.player instance EntityPlayerMP)
            event.player.getCapability(BODY_TEMP).affectBy(this.getEnvTemperature(event.player));
    }

    private int getEnvTemperature(EntityPlayer player){...}

这样来更新玩家的温度，若你要显示这个温度到客户端，请参看Entity的DataWatcher部分。
