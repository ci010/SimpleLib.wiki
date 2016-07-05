### 前言
尽管有了Capabilities类，对于自己写给自己写的TileEntity或Entity设置Capability的时候还是感到不便。
因此我做出了这个东西。

@CapabilityBuild注解用于自己写的TileEntity/Entity类中，用法类似于@SubscribeEvent，既需要一个`public void`的方法，不需要特定名字，但参数必须是经过注册的CapabilityBuilder。

虽然有@CapabilityBuilder注解，但这个注解仅仅是提示作用，在Runtime没有实际作用。

例子：

	@ModTileEntity
	public TestTileEntity extends TileEntity
	{
		@CapabilityBuild
		public void anyName(LegacyInventoryBuilder builder)
		{
			builder.newSlot(10);
		}
	}

在这种情况下，这个TileEntity将会自动拥有大小为10的IItemHandler，并且这个IItemHandler是无视面的。

以下是LegacyInventoryBuilder的源码：

	@CapabilityBuilder(IItemHandler.class)
	public interface LegacyInventoryBuilder
	{
		void newSlot(int size, EnumFacing... face);
	}

