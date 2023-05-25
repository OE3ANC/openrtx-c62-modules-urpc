CSK6 URPC 统一仓库
==========

改仓库统一管理 CSK6 URPC 的 AP 和 CP 代码。

## 引入方式

在上层 `CMakeLists.txt` 里引入 `targets` 目录下对应的子目录即可：

#### CP

```cmake
add_subdirectory(urpc/targets/cp_xos)

# 在 app 里
target_link_libraries(app PRIVATE urpc)
```

#### AP (FreeRTOS)

```cmake
add_subdirectory(urpc/targets/ap_freertos)

# 在 app 里
target_link_libraries(app PRIVATE urpc)
```

#### AP (Zephyr)

```cmake
add_subdirectory(urpc/targets/ap_zephyr)

# 在 app 里
target_link_libraries(app PRIVATE urpc)
```
