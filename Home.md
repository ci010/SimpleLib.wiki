# 什么是Capability?

Capability是MinecraftForge于1.8.9开始提供的一个API，其主要目的是让modder能够更自由却又不失兼容性地将不同的数据结构插入Minecraft的一些元素中。

此API位于 `net.minecraftforge.common.capabilities`

# 原理

MinecraftForge 让 Minecraft 中大部分的数据体——在游戏中以Object形式存在的物体，实现了接口[ICapabilityProvider](https://github.com/MinecraftForge/MinecraftForge/blob/master/src/main/java/net/minecraftforge/common/capabilities/ICapabilityProvider.java)，
被实现了`ICapabilityProvider`接口的类有:
* `ItemStack`
* `Entity`
* `TileEntity`

这个接口有2个方法
* `boolean hasCapability(Capability<?> capability, EnumFacing facing);`:确定这个`Capability`和`EnumFacing`来获得

# 应用

或许这么描述你还是会感到迷惑，那来举个例子:

假如说你想给玩家添加`体温`这个属性，你可以写