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

 
 