**前置条件：让方法调用的前置条件判断更简单。**

在我们的日常开发中，经常要对入参进行一定的参数校验，比如是否为空，参数的取值范围是否符合要求等等。这种参数校验如果我们单独进行校验的话，代码的重复率比较高，也不是很优雅。Guava提供了一个类PreConditions来统一校验我们的参数，同时可以抛出对应的异常信息，将参数校验的工作进行了统一   
下面是它提供的几种校验方法：  

| 方法说明（不包含额外参数） | 描述说明 | 检查失败时抛出的异常 |  
| --------   | :-----:   | :----: |
|checkArgument(boolean)|检查boolean是否为true，用来检查传递给方法的参数。|IllegalArgumentException|
|checkNotNull(T)|	检查value是否为null，该方法直接返回value，因此可以内嵌使用checkNotNull。|	NullPointerException|
|checkState(boolean)|	用来检查对象的某些状态。|	IllegalStateException|
|checkElementIndex(int index, int size)	|检查index作为索引值对某个列表、字符串或数组是否有效。index>=0 && index<size|	IndexOutOfBoundsException|
|checkPositionIndex(int index, int size)|	检查index作为位置值对某个列表、字符串或数组是否有效。index>=0 && index<=size	| IndexOutOfBoundsException |
|checkPositionIndexes(int start, int end, int size)|	检查[start, end]表示的位置范围对某个列表、字符串或数组是否有效|	IndexOutOfBoundsException|

代码：   
<pre><code>Preconditions.checkNotNull(name, "name may not be null");      
 Preconditions.checkArgument(age >= 18 && age < 99, "age must in range (18,99)");   
 Preconditions.checkArgument(desc !=null && desc.length() < 10, "desc too long, max length is ", 10);
</code></pre>

在编码时，如果某个值有多重的前置条件，我们建议你把它们放到不同的行，这样有助于在调试时定位。此外，把每个前置条件放到不同的行，也可以帮助你编写清晰和有用的错误消息。
看似Preconditions实现很简单，他的意义在于为我们提供了同一的参数校验，并对不同的异常情况抛出合适类型的异常，并对异常信息做格式化。



