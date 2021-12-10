## 一、数据类型

### 1. 基础数据类型 
| Java数据类型 | JNI本地类型 | C/C++数据类型  | 数据类型描述        |
| ------------ | ----------- | -------------- | ------------------- |
| boolean      | jboolean    | unsigned char  | C/C++无符号8为整数  |
| byte         | jbyte       | signed char    | C/C++有符号8位整数  |
| char         | jchar       | unsigned short | C/C++无符号16位整数 |
| float        | jfloat      | float          | C/C++32位浮点数     |
| double       | jdouble     | double         | C/C++64位浮点数     |
| long         | jlong       | signed long    | C/C++有符号64位整数 |
| int          | jint        | signed int     | C/C++有符号32位整数 |
| short        | jshort      | signed short   | C/C++有符号16位整数 |
### 2. 引用数据类型
| Java的类类型        | JNI的引用类型 | 类型描述                                                                    |
| ------------------- | ------------- | --------------------------------------------------------------------------- |
| java.lang.Object    | jobject       | 可以表示任何Java的对象，或者没有JNI对应类型的Java对象（实例方法的强制参数） |
| java.lang.String    | jstring       | Java的String字符串类型的对象                                                |
| java.lang.Class     | jclass        | Java的Class类型对象（静态方法的强制参数）                                   |
| Object[]            | jobjectArray  | Java任何对象的数组表示形式                                                  |
| boolean[]           | jbooleanArray | Java基本类型boolean的数组表示形式                                           |
| byte[]              | jbyteArray    | Java基本类型byte的数组表示形式                                              |
| char[]              | jcharArray    | Java基本类型char的数组表示形式                                              |
| short[]             | jshortArray   | Java基本类型short的数组表示形式                                             |
| int[]               | jintArray     | Java基本类型int的数组表示形式                                               |
| long[]              | jlongArray    | Java基本类型long的数组表示形式                                              |
| float[]             | jfloatArray   | Java基本类型float的数组表示形式                                             |
| double[]            | jdoubleArray  | Java基本类型double的数组表示形式                                            |
| java.lang.Throwable | jthrowable    | Java的Throwable类型，表示异常的所有类型和子类                               |
| void                | void          | N/A                                                                         |
 
### 3. 数据类型描述符
 | Java类型     | 类型描述符   |
 | ------------ | ------------ |
 | int          | I            |
 | long         | J            |
 | byte         | B            |
 | short        | S            |
 | char         | C            |
 | float        | F            |
 | double       | D            |
 | boolean      | Z            |
 | void         | V            |
 | 其他引用类型 	| L+类全名+;   |
 | 数组         | [            |
 | 方法         | (参数)返回值 |
 
 #### 3.1 数组
 ```
     Java 类型：String[]
    JNI 描述符：[Ljava/lang/String;
    Java 类型：int[][]
    JNI 描述符：[[I
	    数组就是简单的在类型描述符前加 [ 即可，二维数组就是两个 [ ，以此类推。
 ```
 
 #### 3.2 String 类
```
    Java 类型：java.lang.String
    JNI 描述符：Ljava/lang/String;
    即一个 Java 类对应的描述符，就是 L 加上类的全名，其中 . 要换成 / ，最后 不要忘掉末尾的分号。
```
####  3.3 方法
```
    Java 方法：long f (int n, String s, int[] arr);
    JNI 描述符：(ILjava/lang/String;[I)J
    Java 方法：void f ();
    JNI 描述符：()V
    括号内是每个参数的类型符，括号外就是返回值的类型符。
 ```
## 二、常用函数
#### 1.设置数组元素:

```
void Set<type>ArrayRegion(jshortArray array, jsize start, jsize len,const <type> *buf)
```
如果是Object数组需要使用：void SetObjectArrayElement(JNIEnv *env, jobjectArray array, jsize index, jobject value);

eg：

```
//把sampleBuffer 赋值给outArray
env->SetByteArrayRegion(outArray, 0, bufferSize, (jbyte *)sampleBuffer);
```
#### 2. 获取数组长度
```
const jsize buf_size = env->GetArrayLength(outArray);
```

#### 3. 创建新数组
```
ArrayType New<PrimitiveType>Array(jsize length);
```
eg:
```
 jbyteArray ret = env->NewByteArray(bufferSize);
```
	
#### 4. 通过JNI数组获取一个C/C++数组
- 一般和`ReleaseArrayElements`成对使用
```
<type>* Get<type>ArrayElements(jshortArray array, jboolean *isCopy)
```
 eg:
```
 jbyte* data = env->GetByteArrayElements(array, NULL);    
if (data != NULL) {
    memcpy(buffer, data, len);        
    env->ReleaseByteArrayElements(array, data, JNI_ABORT);
}
```

#### 5. 指定原数组的范围获取一个C/C++数组
- (该方法只针对于原始数据数组，不包括Object数组）
- 表示事先在C/C++中创建一个缓存区，然后将Java中的原始数组拷贝到缓冲区中去
```
void Get<PrimitiveType>ArrayRegion(JNIEnv *env, ArrayType array, jsize start, jsize len, NativeType *buf);
```
eg:
```
 env->GetByteArrayRegion(array, 0, len, buffer);
```

 
 