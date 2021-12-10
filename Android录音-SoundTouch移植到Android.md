# Android录音-SoundTouch移植到Android
 
## 一、SoundTouch介绍
- SoundTouch是一个音频处理库
- SoundTouch的主要功能是通过改变音速、音调使用功能变音。 
- 官网(http://www.surina.net/soundtouch)
- SoundTouch 处理的的是PCM 数据。 
## 二、移植SoundTouch(Android)
### 1. 下载源码
- 下载地址([http://www.surina.net/soundtouch](http://www.surina.net/soundtouch)
 
下载源码后解压可以得到SoundTouch的源码和Android demo;

整个demo是可以运行的，当然我们需要自己写，因为demo 只处理`wav`文件处理，我们需要进行**实时处理音频流**
 
### 2. 移植工作 (CMake)
1. 新建`Module`我们也取名 `soundTouch`，建立`cpp`文件夹
2. 把上面下载的源码的`include`中的头文件（.h）和 `source\SoundTouch` 以及 `source\SoundStretch`中的文件`.c`,`.h`文件移植到`cpp`文件夹下
![](../../../image/soundTouch源码移植.png)
3. 配置`bulid.gradle`
```groovy
 android {
    defaultConfig {
       //..
        //配置输出abi
        externalNativeBuild {
            cmake {
                abiFilters  'armeabi-v7a','arm64-v8a','x86_64', 'x86'
                cppFlags ''
            }
        }
    }
    //配置CMakeLists 位置和版本
    externalNativeBuild {
        cmake {
            path file('src/main/cpp/CMakeLists.txt')
            version '3.10.2'
        }
    }
    //配置需要打包文件so
    sourceSets {
        main {
            jniLibs.srcDirs = ['libs']
            jni.srcDirs=['src/main/cpp']
        }
    }
}

```
4. 编写`CmakeList.txt`,配置输出路径，配置编译的文件等等
```shell
cmake_minimum_required(VERSION 3.10.2)

# Declares and names the project.

project("soundTouch")

#// ${PROJECT_SOURCE_DIR}  实际当前module 但是有些AS 会有问题
#设置生成的so动态库最后输出的路径
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/../libs/${ANDROID_ABI})

##当前../jni目录的所有.c .cpp源文件,并且赋值到SRC_LIST
AUX_SOURCE_DIRECTORY(soundtouch SRC_LIST)

# 2. 添加头文件目录
include_directories(soundtouch)

add_library( # Sets the name of the library.
             soundTouch

             # Sets the library as a shared library.
             SHARED

             # Provides a relative path to your source file(s).
             soundtouch-jni.cpp
            ${SRC_LIST})


find_library( # Sets the name of the path variable.
              log-lib

              # Specifies the name of the NDK library that
              # you want CMake to locate.
              log )

target_link_libraries( # Specifies the target library.
                    soundTouch
                       # Links the target library to the log library
                       # included in the NDK.
                       ${log-lib} )
```

5. 源码修改，否则会出现很奇怪的噪音

 因为SoundTouch默认是处理float（32bit）格式的数据，这里需要先改成short(16bit）的格式。
 
因为`AudioRecord`的只可以是byte(8bit)和 short(16bit)，不支持32位

打开STTypes.h文件，修改如下代码：

```C++
        #define SOUNDTOUCH_INTEGER_SAMPLES     1    //< 16bit integer samples
//        #define SOUNDTOUCH_FLOAT_SAMPLES       1    //< 32bit float samples
```
 ### 3. 代码编写
这里我们只讲主要需要添加实时处理的2个方法的实现,`putSamples` 和`receiveSamples`，

其实都是可以看demo，`main.cpp`大部分功能已经有了，支持可以创建多个`soundTouch`的操作好骚啊，说真的我只看的懂C/C++，但是懂得很少，这个操作是真的6。
 ```c++
 extern "C" DLL_PUBLIC jlong jlong Java_xxxxxx_SoundTouch_newInstance(JNIEnv *env, jobject thiz)
{
	return (jlong)(new SoundTouch());
}
```
用的时候把这个long 转成地址
```c++
  SoundTouch *pSoundTouch = (SoundTouch*)handle;
 ```
 其中我们可以知道 `putSamples` 的次数可能小于`receiveSamples`
 ![](../../../image/soundTouch实时音频处理方法.png)
 我们使用JNI 进行调用，首先编写
 ```
 class SoundTouch {
    //其他省略
	//设置数据
    external fun putSamples(samples: ShortArray, len: Int)
    //读取数据
    external fun receiveSamples(outputBuf: ShortArray): Int
 }
 ```
 cpp部分：
```C++
extern "C" DLL_PUBLIC void
Java_me_shetj_ndk_soundtouch_SoundTouch_putSamples(JNIEnv *env, jobject thiz,
                                                   jlong handle,  jshortArray samples, jint size) {

    try {
        SoundTouch *pSoundTouch = (SoundTouch*)handle;
        jboolean isArrayCopied = false;
        jshort *samplesArray = env->GetShortArrayElements(samples, &isArrayCopied);
        int channel = pSoundTouch->numChannels();

        pSoundTouch->putSamples((SAMPLETYPE *) samplesArray, size/channel);

        if (isArrayCopied) {
            env->ReleaseShortArrayElements(samples, samplesArray, 0);
        }
    }
    catch (const runtime_error &e) {
        const char *err = e.what();
        // An exception occurred during processing, return the error message
        LOGV("JNI exception in SoundTouch::putSamples: %s", err);
        _setErrmsg(err);
    }
}

extern "C" DLL_PUBLIC jint
Java_me_shetj_ndk_soundtouch_SoundTouch_receiveSamples(JNIEnv *env, jobject thiz,
                                                       jlong handle,  jshortArray output) {

    try {
        SoundTouch *pSoundTouch = (SoundTouch*)handle;
        jboolean isArrayCopied = false;
        const jsize buf_size = env->GetArrayLength(output);
        int channel = pSoundTouch->numChannels();
        jshort *samplesArray = env->GetShortArrayElements(output, &isArrayCopied);
        int nSamples = pSoundTouch->receiveSamples((SAMPLETYPE *) samplesArray,buf_size/channel);
        if (nSamples == 0) {
            return 0;
        }
        if (isArrayCopied) {
            env->ReleaseShortArrayElements(output, samplesArray, 0);
        }
        return nSamples*channel;
    }
    catch (const runtime_error &e) {
        const char *err = e.what();
        // An exception occurred during processing, return the error message
        LOGV("JNI exception in SoundTouch::receiveSamples: %s", err);
        _setErrmsg(err);
        return 0;
    }

}
```
 ### 4. 配合`AudioRecord`调用
 ```kotlin 
    var processSamples: Int
    soundTouch.putSamples(task.data, task.readSize)
    do {
        processSamples = soundTouch.receiveSamples(mSTBuffer)
        //不等于0，说明得到了处理后的数据
		if (processSamples != 0) {
			//输出保存，或者做其他出来
			processBuffer(mSTBuffer,processSamples)
        }
    } while (processSamples != 0)
 ```
 
### 5. 遇到的问题
移植完成后测试全是噪音，发现是因为SoundTouch默认是处理float（32bit）格式的数据，这里需要先改成short(16bit）的格式。

### 6. 移植demo
[SoundTouch移植demo](https://github.com/SheTieJun/Android_NDK/tree/master/soundTouch)
