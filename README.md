## 回答など

```java
new Train();

```
がString型コンストラクタなので互換性なし


```java
public class Main {
public static void main(String[] args) {
//Train t1 = new Train(); 
Train t2 = new Train("aline");
System.out.println("" + t2.name);
}
}

```

上記がコンパイル成功できる一例