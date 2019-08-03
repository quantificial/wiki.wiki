## Quick Start

https://github.com/quantificial/springboot-book-essence

## Code Snippet

**AOP**

```java
	@Around("@within(org.springframework.stereotype.Controller) ")
	public Object simpleAop(final ProceedingJoinPoint pjp) throws Throwable {
		try {
			Object[] args = pjp.getArgs();
			System.out.println("args:" + Arrays.asList(args));
			Object o = pjp.proceed();
			System.out.println("return :" + o);
			return o;

		} catch (Throwable e) {
			throw e;
		}
	}
```

**Controller**

```java
	@RequestMapping("/sayhello.html")
	@Function()
	public @ResponseBody String say(String name){
		return "hello "+name;
	}
```

## Resources

