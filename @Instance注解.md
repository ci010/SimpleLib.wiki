本Mod中有种种地方使用了@Instance注解，此注解一般意味着单例模式，或为了不多生成一个新的实例而指定特定的实例。

此注解的对象可为成员变量/方法，其对象类型/返回类型需要与类相同，且必须为`static`。

成员变量可以有`private`修饰符，但方法必须是`public`的。

建议将成员变量命名为`instance`或`INSTANCE`，将方法命名为`instance`或`getInstance`，这样Mod能够更快地获取实例。

例如在Test类中可以有：

	@Instance
	private static Test instance = new Test();

或

	@Instance
	public static final Test INSTANCE = new Test();

或
	
	@Instance
	public static Test getInstance(){...}

或

	@Instance
	public static Test instance(){...}