# Capability流程简介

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
