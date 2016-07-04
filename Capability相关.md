## Capabilities类
此类提供若干工厂方法或`Builder`来根据`Capability`创建`ICapabilityProvider`实例。

对于使用Capability默认实例的情况：

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).addDefualtToCurrent().build());
	}

`addDefualtToCurrent()`会调用`Capability.getDefaultInstance()`来生成实例，这样就直接调用`build()`意味着这个Capability是应用于所有`Side`的，故获取的时候可以`getCapbility(ITEM_HANDLER_CAPABILITY,null);`

这仅仅是个例子，因为IItemHandler的默认值没有任何意义，是一个空的背包。

若是想为特定实例创建ICapabilityProvider（这也是大多情况），需要调用`addToCurrent(T)`:

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		IItemHandler instance; //你准备好的实例
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).addToCurrent(instance).build());
	}

若想将其应用于特定`side`，则调用`withSide(EnumSide)`:

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		IItemHandler instance; //你准备好的实例
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).addToCurrent(instance).withSides(EnumFacing.UP).build());
	}

对于应用于很多面的情况：

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		IItemHandler instance; //你准备好的实例
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).addToCurrent(instance).withSides(EnumFacing.UP,EnumFacing.DOWN).build());
	}

注意withSides方法必须在`addToCurrent`或`addDefualtToCurrent`之前，不然将抛出`IllegalArgumentException`。同时，连续调用2个`addToCurrent`或`addDefualtToCurrent`也是会抛出`IllegalArgumentException`的。若所有的`Side`都被占用了，再往上分配实例的话，也是会抛出`IllegalArgumentException`的。

`build()`方法仅仅会返回`ICapabilitProvider`，若想让你的Capability被储存，则需要调用`buildSerializable()`。