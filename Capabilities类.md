此类提供若干工厂方法或`Builder`来根据`Capability`创建`ICapabilityProvider`实例。

对于使用Capability默认实例的情况：

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).appendDefaultInstance().build());
	}

`appendDefaultInstance()`会调用`Capability.getDefaultInstance()`来生成实例，这样就直接调用`build()`意味着这个Capability是应用于所有`Side`的，故获取的时候可以`getCapbility(ITEM_HANDLER_CAPABILITY,null);`

这仅仅是个例子，因为IItemHandler的默认值没有任何意义，是一个空的背包。

若是想为特定实例创建ICapabilityProvider（这也是大多情况），需要调用`append(T)`:

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		IItemHandler instance; //你准备好的实例
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).append(instance).build());
	}

若想将其应用于特定`side`，由于`append(T, EnumFacing...)`中`EnumFacing`是可变参数，那么我们可以直接加上`EnumFacing`参数:

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		IItemHandler instance; //你准备好的实例
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).append(instance,EnumFacing.UP).build());
	}

对于应用于很多面的情况：

	@SubscribeEvent
	public void onAttachCap(AttachCapabilitiesEvent.Entity event)
	{
		IItemHandler instance; //你准备好的实例
		event.addCapability(new ResourceLocation("test"),
			Capabilities.newBuilder(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).append(instance,EnumFacing.UP,EnumFacing.DOWN).build());
	}

注意，在`append(instance)`————已经调用过一次无视`EnumFacing`的`append`方法时————再调用`append(T,EnumFacing)`会抛出`IllegalArgumentException`，因为此时所有的面都被占用了。

同时，对于已经被分配过instance的面，重复分配也会抛出`IllegalArgumentException`。

`build()`方法仅仅会返回`ICapabilitProvider`，若想让你的Capability被储存，则需要调用`buildSerializable()`。