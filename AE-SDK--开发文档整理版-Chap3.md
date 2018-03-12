# Chap 3. 效果细节

    现在我们已经介绍了效果插件的基础知识，我们将介绍一些细节以改进效果。 并非每个部分都与每个插件相关，因此请随时使用PDF文档书签跳至与当前项目相关的部分。
### 免费代码== 好的
    
    After Effects为插件提供尽可能多的信息和支持代码。 使用我们的函数套件和回调函数来获取不同时间的参数值（包括源素材）。 使用我们的内存分配套件来避免与主机竞争资源。 使用我们的图像处理套件来复制，填充，混合和卷积图像，并在颜色空间之间进行转换。 获取有关应用于图层的蒙版的信息。 还提供ANSI仿真和数学实用程序套件，以及有关应用程序，用户，序列号和当前绘图上下文的信息。   
    以前版本的After Effects为许多常见任务提供了功能。 当我们移动到支持更深的颜色时，这些被移动到功能套件。 尽可能使用更新的功能套件; 事情会更好。 使用我们的功能套件可以让您的插件紧凑; 你编写并测试更少的代码。 这些功能经过测试，优化并由我们自己的插件使用。 这些功能分配给多个处理器并利用可用的硬件加速。 不，真的，使用提供的功能。
## 访问AE功能套件
    
    如果您正在编写C ++代码，使用AEGP_SuiteHandler可以轻松访问我们的PICA函数套件中的函数，AEGP_SuiteHandler会在需要时自动获取套件，并在完成后处理它。 只是像这样实例化处理程序： AEGP_SuiteHandler suites(in_data->pica_basicP);   
    之后，您可以调用任何套件中的任何函数，如下所示：   PF_Handle infoH = suites.HandleSuite1()>host_new_handle(sizeof(MyStruct));    
    如果您必须使用C代码，那么使用PF_Suite_Helper实用程序文件手动获取并释放套件，如Checkout示例项目中所示。 在幕后，这两种方法都使用AcquireSuite获取PICA函数套件，这是PF_InData中指向的SPBasicSuite的成员函数。

### 套件版本
    
    WhizBangSuite1可能提供一个Foobar（）函数，它需要两个参数，而WhizBangSuite2> Foobar（）可能需要三个参数。 虽然套件的每个新版本都取代旧套件，但可以随时获取同一套件的多个版本; 我们绝不会删除或更改之前发布的套件。    
    如果不确定插件主机的功能（除了Premiere以外没有其他第三方主机支持PICA），请尝试获取最新版本，并“回退”到以前的版本。 如果您需要的功能不可用，请警告用户，并返回错误（或在运行于更多“原始”插件主机时回退其他行为）。 请注意，在After Effects插件的其他主机中对这些套件的支持完全类似于曲折的洞穴和段落迷宫。
### 线程
    除非另有证明，否则假定我们套件提供的任何功能都不是线程安全的。 例如，只有您的插件的主线程应该执行任何修改用户界面的操作。
## 内存分配
    
    使用After Effects处理任何重要大小的内存分配。 对于小分配，你可以使用new和delete，但这是例外，而不是规则。 在内存不足的情况下（例如在RAM预览期间），非常重要的一点是插件可以正常处理内存不足的情况，并且不会与After Effects for OS内存竞争。 通过使用我们的内存分配功能，After Effects可以知道何时释放缓存的图像，以避免内存交换。 未能使用我们的功能进行大规模分配会导致锁定，崩溃和技术支持电话。 不要这样做。   
    如果你正在封装现有的C ++类，创建一个基类来实现该类的new和delete，并从中派生出来。 要超载STL，我们不建议您重载全局新建和删除。 而是提供一个分配器作为模板定义的一部分。 通过After Effects传递给您的句柄在您被调用之前会被锁定，并且一旦您返回，就会解锁。
### 表 16: PF_HANDLESUITE1
| 函数 | 作用 |
| :--------:| :----: |
| host_new_handle | 分配一个新的处理过程。 代替 PF_NEW_HANDLE。   PF_Handle (*host_new_handle)(A_HandleSize size); |
| host_lock_handle | 锁定一个处理过程。代替 PF_LOCK_HANDLE。    void* (*host_lock_handle)(PF_Handle pf_handle);|
| host_unlock_handle | 解锁一个处理过程。代替 PF_UNLOCK_HANDLE。 void (*host_unlock_handle)(PF_Handle pf_handle);|
| host_dispose_handle | 释放一个处理过程。代替 PF_DISPOSE_HANDLE。 void (*host_dispose_handle)(PF_Handle pf_handle);|
| host_get_handle_size | 返回传入处理过程的可重分配块的大小（以字节为单位）。代替 PF_GET_HANDLE_SIZE。 A_HandleSize (*host_get_handle_size)(PF_Handle pf_handle);|
| host_resize_handle | 调整一个处理过程的大小。代替 PF_RESIZE_HANDLE。 PF_Err (*host_resize_handle)(A_HandleSize new_sizeL,PF_Handle *handlePH);|

## 图像缓冲区管理函数

    使用这些函数创建并销毁PF_EffectWorlds，并找出它们的位深度。
### 表 17: PF_WORLDSUITE2
| 函数 | 描述 |
| :--------:| :----: |
| PF_NewWorld | 创建一个新的PF_EffectWorld。   PF_Err PF_NewWorld(PF_ProgPtr effect_ref,A_long widthL,A_long heightL,PF_Boolean clear_pixB,PF_PixelFormat pixel_format,PF_EffectWorld *worldP); |
| PF_DisposeWorld |  处理PF_EffectWorld。   PF_Err PF_DisposeWorld(PF_ProgPtr effect_ref,PF_EffectWorld *worldP); |
| PF_GetPixelFormat |  获取给定PF_EffectWorld的像素格式。 PF_Err PF_GetPixelFormat(const PF_EffectWorld *worldP, PF_PixelFormat *pixel_formatP);   pixel_formatP 可以是: PF_PixelFormat_ARGB32 - standard 8-bit RGB，PF_PixelFormat_ARGB64 - 16-bit RGB，PF_PixelFormat_ARGB128 - 32-bit floating point RGB。 |

## 迭代套件
    
    效果通常遍历图像中的所有像素，对每个像素进行过滤。 通过利用After Effects的迭代套件，您可以使After Effects将您的任务重新分配到尽可能多的处理器，并利用特定于硬件的加速。 After Effects还将自动管理进度报告和用户取消。 使用这些套件！ 确保传递给这些迭代器回调的像素处理函数是可重入的。
### 表 18: PF_ITERATE8SUITE1, PF_ITERATE16SUITE1, PF_ITERATEFLOATSUITE1
| 函数 | 描述 |
| :--------:| :----: |
| 函数 | 描述 |
| 函数 | 描述 |
| 函数 | 描述 |
| 函数 | 描述 |

 
 
 
 
