eg:
```
 
cmake_minimum_required(VERSION 3.10.2)
 

project("tools")

#// ${PROJECT_SOURCE_DIR}  实际当前module 但是有些AS 会有问题
#设置生成的so动态库最后输出的路径
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/libs/${ANDROID_ABI})
# 1. 定义so库和头文件所在目录，方面后面使用
set(curl_lib ${PROJECT_SOURCE_DIR}/libs/${ANDROID_ABI})


##当前 cpp目录的所有.c .cpp源文件,并且赋值到SRC_LIST
AUX_SOURCE_DIRECTORY(cpp/curl SRC_LIST_CURL)
AUX_SOURCE_DIRECTORY(cpp/json SRC_LIST_JSON)
AUX_SOURCE_DIRECTORY(cpp/my SRC_LIST_MY)

include_directories(${PROJECT_SOURCE_DIR}/cpp/curl)
include_directories(${PROJECT_SOURCE_DIR}/cpp/json)
include_directories(${PROJECT_SOURCE_DIR}/cpp/my)


add_definitions(-DDEBUG)

add_library( # Sets the name of the library.
        tools

        # Sets the library as a shared library.
        SHARED

        # Provides a relative path to your source file(s).
        ${SRC_LIST_CURL}
        ${SRC_LIST_JSON}
        ${SRC_LIST_MY}
        )
find_library(
        log-lib

        log )

find_package(curl REQUIRED CONFIG)
find_package(jsoncpp REQUIRED CONFIG)

set_target_properties(tools PROPERTIES CXX_STANDARD 17)
target_compile_options(tools PRIVATE -Wall -Werror)

target_link_libraries(tools ${log-lib} curl::curl jsoncpp::jsoncpp )
```

### 1. cmake最低版本
```shell
cmake_minimum_required(VERSION 3.10.2)
```
### 2. 指定项目
```shell
project(test)
```
### 3. 设置最后输出的路径:`.a、.so`库最后输出的路径
```
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/../libs/${ANDROID_ABI})
```
### 4. 生成可执行文件 main
```shell
add_executable(main main.c)
```
### 5. 将一个CMAKE变量设置为给定值
```
set(DIR_SRCS  ${PROJECT_SOURCE_DIR}/jni/include)
set(SRC_LIST main.cc util.cc train.cc)
```
### 6. 查找当前目录所有源文件 并将名称保存到 DIR_SRCS 变量
不能查找子目录
```shell
aux_source_directory(. DIR_SRCS)
```
### 7. 为了确保 CMake 可以在编译时定位头文件
```
include_directories( imported-lib/include/ )
```
### 8. 指定编译为静态库
```shell
add_library (child STATIC 
 
  other.cpp # 支持多文件
 ${DIR_SRCS})
```
### 9. 指定编译为动态库
```shell
add_library (child SHARED  
  other.cpp
  ${DIR_SRCS})
```
 ### 10. 添加预构建库，因为已经是被配置为cmake搜索路径的一部分
 所以可以：
```shell
findLibrary(log-lib log)

target_link_libraries( native-lib

                      ${log-lib} )

```
### 11. 使用 IMPORTED 标志告知 CMake 只希望将库导入到项目中
如果是静态库则将shared改为static
```shell
add_library( imported-lib

            SHARED

            IMPORTED )
	#参数分别为：库、属性、导入地址、so所在地址		
set_target_properties( avutil
        PROPERTIES
		IMPORTED_LOCATION
        ${ffmpeg_lib_dir}/libavutil.so )
```

 
## CMake 常用变量
- CMAKE_BINARY_DIR、PROJECT_BINARY_DIR：指的是工程编译发生的目录
- CMAKE_SOURCE_DIR、PROJECT_SOURCE_DIR:  指的是工程顶层目录
- CMAKE_CURRENT_SOURCE_DIR:  指的是当前处理的CMakeLists.txt所在路径
- CMAKE_CURRENT_BINARY_DIR:  指的是工程编译结果存放的目标目录，可以通过set命令或ADD_SUBDIRECTORY(src bin)改变这个变量的值，但是set(EXECUTABLE_OUTPUT_PATH <new_paht>)并不改变这个变量的值，只会影响最终的保存路径
- CMAKE_CURRENT_LSIT_FILE:  指的是当前CMakeLists.txt文件所在完整路径
- CMAKE_CURRENT_LSIT_LINE:  指的是调用这个变量当前所在行（在MakeLists.txt中的行数）
- CMAKE_MODULE_PATH:  指的是自己加入的cmake模块路径，通过set来设置
- EXECUTABLE_OUTPUT_PATH和LIBRARY_OUTPUT_PATH：定义最终编译结果的二进制执行文件和库文件的存放目录
- PROJECT_NAME:  指的是通过set设置的PROJECT的名称
- ENV{NAME}:  指的是环境变量，通过set(ENV{NAME} new_path)设置，通过$ENV{NAME}调用
- CMAKE_INCLUDE_PATH和CMAKE_LIBRARY_PATH：这两个是系统变量而不是cmake变量，需要在bash中用export或在csh中用set命令设置
- CMAKE_MAJOR_VERSION： CMAKE主版本号,比如 2.4.6 中的2
- CMAKE_MINOR_VERSION： CMAKE次版本号,比如 2.4.6 中的4
- CMAKE_PATCH_VERSION： CMAKE补丁等级,比如 2.4.6 中的6
- CMAKE_SYSTEM：系统名称,比如 Linux-2.6.22
- CMAKE_SYSTEM_NAME： 不包含版本的系统名,比如 Linux
- CMAKE_SYSTEM_VERSION： 系统版本,比如 2.6.22
- CMAKE_SYSTEM_PROCESSOR： 处理器名称,比如 i686.
- UNIX： 在所有的类UNIX平台为 TRUE,包括 OS X 和 cygwin
- WIN32：在所有的win32平台为 TRUE,包括 cygwin
