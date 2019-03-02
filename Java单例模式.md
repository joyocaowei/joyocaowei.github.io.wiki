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

## Reference
[深入理解单例模式](https://blog.csdn.net/mnb65482/article/details/80458571)