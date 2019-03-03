## Code

```java
// 饿汉模式
public class SingleTon {
	private static SingleTon INSTANCE = new SingleTon();

	private SingleTon() {
	}

	public static SingleTon getInstance() {
		return INSTANCE;
	}
}
```

``` java
// 延迟初始化占位(Holder)类模式
public class Resource {
	private Resource() {
	}

	private static class ResourceHolder {
		private static Resource INSTANCE = new Resource();
	}

	public static Resource getInstance() {
		return ResourceHolder.INSTANCE;
	}
}
```

## Reference
[深入理解单例模式](https://blog.csdn.net/mnb65482/article/details/80458571)