### 前言
尽管有了Capabilities类，对于自己写给自己写的TileEntity或Entity设置Capability的时候还是感到不便。
因此我做出了这个东西。

@CapabilityBuild注解用于自己写的TileEntity/Entity类中，用法类似于@SubscribeEvent，既需要一个`public void`的方法，不需要特定名字，但参数必须是经过注册的CapabilityBuilder。

虽然有@CapabilityBuilder注解，但这个注解仅仅是提示作用，在Runtime没有实际作用。
@CapabilityBuilder的value()将指出这个interface支持什么Capability类型。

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

在这种情况下，这个TileEntity将会自动拥有大小为10的IItemHandler，并且这个IItemHandler是无视面的。若想使其只在特定面上，用法与Capabilities中的builder相似，也是在参数中分配特定的面数，注意已经被分配的面是不能再分配的。

以下是LegacyInventoryBuilder的源码：

	@CapabilityBuilder(IItemHandler.class)
	public interface LegacyInventoryBuilder
	{
		void newSlot(int size, EnumFacing... face);
	}

对于LegacyInventoryBuilder，他明确标明使用它将使得对象拥有IItemHandler的Capability，而这个接口的存在极大简化了一个TileEntity或Entity添加背包的成本。


LegacyInventoryBuilder也是本mod中少数直接提供支持@CapabilityBuild的接口。一般情况下Mod作者需要自己做支持，使用`CapabilityBuilderHandler`，在实现了`CapabilityBuilderHandler`之后在你的实现类上标注`@ModCapabilityBuilderHandler`就能够自动注册他了，而这个`CapabilityBuilderHandler`处理的对象接口只需要正确填写在泛型参数中就可以了。

例如对LegacyInventoryBuilder的处理：


	@ModCapabilityBuilderHandler
	public class InvBaseProvider implements CapabilityBuilderHandler<LegacyInventoryBuilder>
	{
		//实现类
		private class Impl implements LegacyInventoryBuilder{...}

		//返回实现类
		@Override
		public LegacyInventoryBuilder createBuilder(Object contextSrc){return new Impl();}

		//构建，只需要将构建结果放进这个storage中就好了
		@Override
		public void build(ImmutableMap.Builder<ResourceLocation, ICapabilityProvider> storage, LegacyInventoryBuilder o, Object context){...}
	}

这样一来LegacyInventoryBuilder就会被自动处理。
