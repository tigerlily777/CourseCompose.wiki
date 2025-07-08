## side effect：副作用，附带效应。附加的作用并不是负面的作用。

what confused me the most is the meaning of side effect in Chinese. It's not the negative effect, it's just attached effect, not good or bad, right or wrong. It just means its not the main effect.

Side effect - 指一个method 如果对外界产生了影响，就可以说有side effect.

```kotlin
 var big = false

  fun a() {
    big = true //This fun has changed the value of `big`, which is from the outer scope.
    println("tiger test") //The print behaviour is also a side effect.
  }
```
如果一个fun cannot be replaced by its return value, 或者如果没有return value, 不能删掉代码，都说明这个fun有副作用。

## 为什么我们需要定义这个词？因为我们想保持fun的纯净性。我们可以定义一个fun without side effect

比如composable - should be without side effect，避免不可预期的结果。因为compose fun 可能被recompose，0次到100次，这个行为是不可预期的，如果在compose里写入了对外界有影响的code,我们就不会预知这些不完全或者重复调用行为，会对外界有什么影响。


