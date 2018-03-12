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
| 函数 | 作用 |
| :--------:| :----: |
| iterate |  迭代来自源图像的像素，更改它们并填充目标图像。 你可以指定矩形区域的像素迭代; 如果不这样做，After Effects将遍历每个重叠的像素。 您给出一个refcon，然后使用该refcon调用该函数，加上当前像素的x和y坐标，以及指向源图像和目标图像中该像素的指针。 如果你传递一个NULL源，它将遍历dst。 此功能与质量无关。 不要依赖以任何特定顺序遍历的像素。 图像可能是不同CPU的子集，因此在处理After Effects时请考虑所有参数（dst除外）是只读的。 此回调会自动包含进度和中止检查，因此不要在像素函数中这样做。  iterate ( PF_InData *in_data, A_long progress_base, A_long progress_final, PF_EffectWorld *src, const PF_Rect *area, void *refcon, PF_Err (*pix_fn)(void *refcon,A_long x,A_long y,PF_Pixel *in,PF_Pixel *out),PF_EffectWorld *dst); | 
| iterate_origin |  让您指定从输入到输出的偏移量。 例如，如果您的输出缓冲区小于您的输入缓冲区，请将（in_- data> output_origin_x，in_data> output_origin_y）作为原点，并将NULL作为区域，并且此函数将为像素函数适当地偏移src像素指针。iterate_origin ( PF_InData *in_data, A_long progress_base, A_long progress_final, PF_EffectWorld *src, const PF_Rect *area, const PF_Point *origin, void *refcon, PF_Err (*pix_fn)( void *refcon, A_long x, A_long y, PF_Pixel *in, PF_Pixel *out), PF_EffectWorld *dst); |
| iterate_lut |  仅PF_Iterate8Suite。 允许传递查找表（LUT）进行迭代; 您可以为每个颜色通道传递相同或不同的LUT。 如果没有LUT通过，则使用身份LUT。 iterate_lut( PF_InData *in_data, A_long prog_base, A_long prog_final, PF_EffectWorld *src, const PF_Rect *area,  A_u_char *a_lut0, A_u_char *r_lut0, A_u_char *g_lut0, A_u_char *b_lut0, PF_EffectWorld *dst); |
| iterate_origin_non_clip_src | 允许跨越源图层和目标图层交叉点之外的像素进行迭代。 对于这些像素，您将传递一个值为{0,0,0,0}的PF_Pixel。 iterate_origin_non_clip_src( PF_InData *in_data, A_long progress_base, A_long progress_final, PF_EffectWorld *src, const PF_Rect *area, const PF_Point *origin, void *refcon, PF_Err (*pix_fn)( void *refcon, A_long x, A_long y, PF_Pixel *in, PF_Pixel *out), PF_EffectWorld *dst);|
| iterate_generic | 仅PF_Iterate8Suite。 如果你想在每个可用的CPU上执行一次操作，就可以使用这个函数（通过PF_Iterations_ONCE_PER_PROCESSOR进行迭代L）。 仅从线索索引0调用中止和进度函数。注意：您可以迭代多个像素。 在内部，我们将它用于基于行的图像处理，以及用于每次实体更新复杂序列数据。iterate_generic( A_long iterationsL, void *refconPV, PF_Err (*fn_func)( void *refconPV, A_long thread_idxL, A_long i, A_long itrtL); |

## 图形效用套件

    After Effects通过以下函数套件公开其内部变换和图形效用程序。
### 变换界

    这些函数以有趣的方式结合了PF_EffectWorlds。当你使用这些，你使用与After Effects在内部用的相同的代码。
### 表 19: PF_WORLDTRANSFORMSUITE1
 | 函数 | 作用 |
| :--------:| :----: |
 | composite_rect |  使用After Effects的传输模式之一将一个PF_EffectWorld中的矩形合成为另一个矩形。 PF_Err composite_rect ( PF_ProgPtr effect_ref, PF_Rect *src_rect, A_long src_opacity, PF_EffectWorld *src_world, A_long dst_x, A_long dst_y, PF_Field field_rdr, PF_XferMode xfer_mode, PF_EffectWorld *dst);   field_rdr可以是上限，下限或两者。 xfer_mode是以下之一：PF_Xfer_COPY，PF_Xfer_BEHIND，PF_Xfer_IN_FRONT。 |
 | blend |  混合两个图像，阿尔法加权。 不处理不同大小的数据源，但目标可能是PF_EffectWorld。 PF_Err blend ( PF_ProgPtr effect_ref, const PF_EffectWorld *src1, const PF_EffectWorld *src2, PF_Fixed ratio, PF_EffectWorld *dst); |
 | convolve |  分别在a，r，g和b通道的每一个通道上卷积任意大小的内核图像。 您可以指定一个矩形进行卷积（例如，extent_hint），或者传递0来卷积整个图像。 如果源是目标，则不要使用。 描述使用内核标志的卷积。 PF_Err convolve( PF_EffectWorld *src, const PF_Rect *area, PF_KernelFlags flags, A_long kernel_size, void *a_kernel, void *r_kernel,void *g_kernel, void *b_kernel, PF_EffectWorld *dst); |
 | copy  |将一个PF_EffectWorld的区域复制到另一个区域，保留Alpha（与Mac OS CopyBits不同）。PF_Err copy ( PF_EffectWorld *src, PF_EffectWorld *dst, PF_Rect *src_r, PF_Rect *dst_r);|
 | copy_hq | 以上的高保真度版本（使用相同的参数）。 |
 | transfer_rect | 使用传输模式混合，并带有可选的遮罩模板。 PF_Err transfer_rect ( PF_ProgPtr effect_ref, PF_Quality quality, PF_ModeFlags m_flags, PF_Field field, const PF_Rect *src_rec, const PF_EffectWorld *src_world, const PF_CompositeMode *comp_mode, const PF_MaskWorld *mask_world0, A_long dest_x, A_long dest_y, PF_EffectWorld *dst_world); |
 | transform_world |  给定一个PF_EffectWorld和一个矩阵（或矩阵数组），使用After Effects传输模式和可选遮罩模板进行变换和混合。 矩阵指针指向用于运动模糊的矩阵数组。 什么时候变换不是变换？ Z尺度变换不是变换，除非变换图层是其他图层的父图元，它们并不都位于z = 0平面中。 PF_Err transform_world ( PF_InData *in_data, PF_Quality quality, PF_ModeFlags m_flags, PF_Field field, const PF_EffectWorld *src_world, const PF_CompositeMode *comp_mode, const PF_MaskWorld *mask_world0, const PF_FloatMatrix *matrices, A_long num_matrices, Boolean src2dst_matrix, const PF_Rect *dest_rect, PF_EffectWorld *dst_world);|
### 内核标志

    诸如卷积或高斯内核之类的函数与内核或过滤器权重值的矩阵一起工作。 这些矩阵可以是任何格式。 内核标志描述了如何创建和使用矩阵。 或将您需要的任何标志放在一起 与给定例程相关的标志与常规原型一起记录。左列中的第一个条目始终是默认值，其值为0。
### 表 20: 内核标志
| 内核标志 | 表明 |
| :--------:| :----: |
| PF_KernelFlag_2D，PF_KernelFlag_1D| 指定一维或二维内核。 |
| PF_KernelFlag_UNNORMALIZED，PF_KernelFlag_NORMALIZED | 归一化均衡内核;内核表面下的体积与像素覆盖区域下的体积相同。|
| PF_KernelFlag_CLAMP，PF_KernelFlag_NO_CLAMP | CLAMP将值限制为其数据类型的有效范围。 |
| PF_KernelFlag_USE_LONG，PF_KernelFlag_USE_CHAR，PF_KernelFlag_USE_FIXED，PF_KernelFlag_USE_UNDEFINED | USE_LONG将内核定义为长度为0到255的数组。USE_CHAR将内核定义为从0到255的无符号字符数组。USE_FIXED将内核定义为从0到1的固定数组。USE_LONG是唯一实现的标志。 |
| PF_KernelFlag_HORIZONTAL，PF_KernelFlag_VERTICAL | 指定卷积的方向。 |
| PF_KernelFlag_TRANSPARENT_BORDERS，PF_KernelFlag_REPLICATE_BORDERS | 使用REPLICATE_BORDERS在边缘取样时复制边界像素，使用TRANSPARENT_BORDERS将像素从边缘视为零（黑色）。 REPLICATE_BORDERS未实现，将被忽略。 |
| PF_KernelFlag_STRAIGHT_CONVOLVE，PF_KernelFlag_ALPHA_WEIGHT_CONVOLVE | 使用STRAIGHT_CONVOLVE指示直卷积，使用ALPHA_WEIGHT_CONVOLVE将卷积代码指示为像素对所得卷积输出的贡献的阿尔法加权。 ALPHA_WEIGHT_CONVOLVE未实现，将被忽略。 |
### 填充!

FillMatteSuite可用于填充PF_EffectWorld，可以使用特定的颜色或预乘alpha值。
### 表 21: PF_FILLMATTESUITE2
| 函数 | 作用 |
| :--------:| :----: |
| fill |  用颜色填充矩形（或者，如果颜色指针为空，则填充黑色和alpha零）。 如果矩形为空，则会填充整个图像。 PF_Err fill ( PF_ProgPtr effect_ref, const PF_Pixel *color, const PF_Rect *dst_rect, PF_EffectWorld *world); |
|  fill16 | 与fill相同，但需要指向PF_Pixel16颜色的指针。 |
| fill_float |将指针指向PF_PixelFloat颜色。 |
| premultiply | 转换为（从）与黑色预乘的r，g和b颜色值以表示alpha通道。 质量无关。 forward用作布尔值; true意味着将非预乘转换为预乘，false意味着非预乘。 PF_Err premultiply ( A_long forward, PF_EffectWorld *dst);|
| premultiply_color |  转换为具有任何颜色预乘的r，g和b颜色值以表示alpha通道（从中）。 PF_Err premultiply_color ( PF_ProgPtr effect_ref, PF_EffectWorld *src, PF_Pixel *color, A_long forward, PF_EffectWorld *dst); |
|  premultiply_color16 | 与上面相同，但需要一个指向PF_Pixel16颜色的指针。|
| premultiply_color_float | 将指针指向PF_PixelFloat颜色。|
### 采样图像

    注意：被采样图像边界以外的区域被视为零阿尔法。 为方便起见，PF_Sampling8Suite1，PF_Sampling16Suite1和PF_SamplingFloatSuite1中的功能全部列在此表中。
### 表22: PF_SAMPLINGSUITE 函数 (多套件)
| 函数 | 作用 |
| :--------:| :----: |
| nn_sample | 执行最近邻采样。 PF_Err nn_sample ( PF_ProgPtr effect_ref, PF_Fixed x, PF_Fixed y, const PF_SampPB *params, PF_Pixel *dst_pixel ); |
| nn_sample16 | 与上面相同，但需要一个指向PF_Pixel16 dst_pixel的指针。|
| nn_sample_float |  将指针指向PF_PixelFloat dst_pixel。 |
| subpixel_sample | 以高质量查询源图像中非整数点处颜色的适当阿尔法加权插值。 最近邻采样用于低质量。 由于采样例程（如果使用的话）通常会被多次调用，所以将函数指针复制到回调结构并将其复制到寄存器或堆栈中以加快内部循环很方便。 查看示例代码。 注意：采样假定0,0是左上角像素的中心。 PF_Err subpixel_sample ( PF_ProgPtr effect_ref, PF_Fixed x, PF_Fixed y, const PF_SampPB *params, PF_Pixel *dst_pixel); |
| subpixel_sample16 |与上面相同，但需要一个指向PF_Pixel16* dst_pixel的指针。  |
| subpixel_sample_float | 将指针指向PF_PixelFloat* dst_pixel。|
| area_sample |  使用它可以高质量地计算源图像中颜色的轴对齐非整数矩形的相应Alpha加权平均值。 最近邻采样用于低质量。 由于溢出问题，这只能平均最大256×256像素区域（即x和y半径<128像素）。 注：x和y中的采样半径必须至少为1。 PF_Err area_sample ( PF_ProgPtr effect_ref, PF_Fixed x, PF_Fixed y, const PF_SampPB *params, PF_Pixel *dst_pixel);  注意：为了采样目的，图层边界外的区域被认为与零alpha相同。 |
| area_sample16 | 同上，但需要PF_Pixel16 * dst_pixel。|
### 表 23: PF_BATCHSAMPLINGSUITE1
| 函数 | 作用 |
| :--------:| :----: | 
| begin_sampling |  您的效果将执行一些批次抽样; After Effects将执行安装任务以优化您的采样。 PF_Err (*begin_sampling)( PF_ProgPtr effect_ref, PF_Quality qual, PF_ModeFlags mf, PF_SampPB *params); |
| end_sampling |  告诉After Effects您完成采样。 PF_Err (*end_sampling)( PF_ProgPtr effect_ref, PF_Quality qual, PF_ModeFlags mf, PF_SampPB *params); |
| get_batch_func |  获取After Effects的批量采样功能（高度优化）的指针。PF_Err (*get_batch_func)( PF_ProgPtr effect_ref, PF_Quality quality, PF_ModeFlags mode_flags, const PF_SampPB *params, PF_BatchSampleFunc *batch); |
| get_batch_func16 |  获得After Effects'16-bpc批量采样功能（也高度优化）的指针。 PF_Err (*get_batch_func16)( PF_ProgPtr effect_ref, PF_Quality quality, PF_ModeFlags mode_flags, const PF_SampPB *params, PF_BatchSample16Func *batch);|
### 为我做数学

    除了各种图形工具外，我们还提供了一组ANSI标准例程，以便插件不需要包含其他库以使用标准功能。 我们给函数指针提供了大量的数学函数（trig函数，平方根，日志等）。使用我们的套件函数提供了一些（应用程序级别）错误处理，并防止包含多个“标准”库的不同版本的问题。 所有函数都返回一个double。 所有角度均以弧度表示，如有必要，使用PF_RAD_PER_DEGREE（来自AE_EffectCB.h的常量）将度数转换为弧度。
### 表 24: PF_ANSICALLBACKSSUITE1
| 函数 | 作用 |
| :--------:| :----: |  
| acos | 返回x的反余弦。 替换PF_ACOS。 |
| asin | 返回x的反正弦。 替换PF_ASIN。  |
| atan | 返回x的反正切值。 替换PF_ATAN。 |
| atan2 | 返回atan（y / x）。 替换PF_ATAN2。 |
| ceil |  返回x上的下一个整数。 替换PF_CEIL。 |
| cos |  返回x的余弦。 替换PF_COS。|
| exp | 返回e的x指数幂。 替换PF_EXP。 |
| fabs |返回x的绝对值。 替换PF_FABS。 |
| floor | 返回x下面最接近的整数。 替换PF_FLOOR。 |
| fmod | 返回x模y的值。 替换PF_FMOD。|
| hypot |返回x和y的斜边，即sqrt（x * x + y * y）。 替换PF_HYPOT。 |
| log | 返回x的自然对数（ln）。 替换PF_LOG。 |
| log10 | 返回x的对数（底为10）。 替换PF_LOG10。 |
| pow |  返回x的y次幂。 替换PF_POW。|
| sin |  返回x的正弦值。 取代PF_SIN。|
| sqrt | 返回x的平方根。 取代PF_SQRT。|
| tan  | 返回x的正切值。 替换PF_TAN。 |
| sprintf | 模拟C sprintf函数。 替换PF_SPRINTF。 (虽然不是严格的数学函数，这些模拟ANSI功能)|
| strcpy | 模拟C strcpy函数。 替换PF_STRCPY。(虽然不是严格的数学函数，这些模拟ANSI功能)|
## 交互回调函数

    虽然PF_InData中提供了非宏函数指针，但使用提供的宏来访问它们。 了解我们对于不推荐使用宏的态度有多严格？ 让我们让这是我们的小秘密。
### 表 25: 交互回调
| 函数 | 作用 |
| :--------:| :----: |
| PF_ADD_PARAM |  在PF_Cmd_PARAM_SETUP期间，使用对此函数的多次调用，将插件的参数枚举为After Effects。 注意：未能完全清除PF_ADD_PARAM（）之前的PF_ParamDef会导致很多问题。 在添加参数之前始终使用AEFX_CLR_STRUCT。 PF_Err PF_ADD_PARAM ( PF_InData *in_data, PF_ParamIndex index, PF_ParamDefPtr def);  我们在Utils / Param_Utils.h中为特定的参数类型提供了便利的宏： PF_ADD_COLOR, PF_ADD_ARBITRARY, PF_ADD_SLIDER, PF_ADD_FIXED, PF_ADD_FLOAT_SLIDERX, PF_ADD_CHECKBOXX, PF_ADD_BUTTON, PF_ADD_ANGLE, PF_ADD_NULL, PF_ADD_LAYER, PF_ADD_255_SLIDER, PF_ADD_PERCENT, PF_ADD_POINT, PF_ADD_POINT_3D, PF_ADD_TOPICX, PF_END_TOPIC, PF_ADD_POPUPX, PF_ADD_FLOAT_SLIDERX_DISABLED |
|  PF_ABORT | 如果用户已取消，则返回非零值; 将该值返回到After Effects。 在循环中将渲染例程封装在“当中止没有被要求”中。 PF_Err PF_ABORT (PF_InData *in_data); |
| PF_PROGRESS |  在处理过程中显示进度条; 当前和总数描述完成的百分比。 如果您应暂停或中止当前处理，则返回非零值; 将该值返回到After Effects。 每条扫描线调用一次，除非您的效果非常缓慢。 如果总数为0，则改用PF_ABORT（向用户提供不同的选择）。 PF_Err PF_PROGRESS ( PF_InData *in_data, A_long current, A_long total ); |
| PF_CHECKOUT_PARAM | 在指定的时间获取参数值或源视频图层。 After Effects根据参数的检出状态进行缓存决定。 分配一个新的PF_ParamDef来保存结果; 传递给插件的是只读的。 如果检出设置为<无>的图层参数，则返回的图层将填充零。 校验图层不包含面具。 在UI事件处理期间不要检出图层参数。PF_Err PF_CHECKOUT_PARAM ( PF_InData *in_data, PF_ParamIndex index, A_long what_time, A_long step, A_long time_scale, PF_ParamDef *param); 如果检出源图层，则会返回一个非隔行扫描帧。 如果您询问引用上方字段的时间，您将收到带有用于生成额外扫描线的过滤器的上方字段。 例如，假设第0行和第2行是上部字段，第1行是较低字段，如果检出上部字段，第0行和第2行将直接从源素材返回，第1行将通过平均值计算 第0行和第2行。如果要重新组合具有两个字段的全分辨率源帧，可以两次调用PF_CHECKOUT_PARAM以获取两个字段，然后重新插入镜头。检查一个不是帧对齐的图层时会发生什么？ 所有物品都具有基本无限的时间分辨率，因此当需要任何时间值时，AE会在当时渲染物品。 对于构图而言，其涉及将所有关键帧值插值到子帧时间。 对于素材，AE会返回与所问时间相对应的完整图像，这是最接近左侧的帧。 如果用户在该图层上进行了帧混合，则会生成插值帧。 |
| PF_CHECKIN_PARAM | 用PF_CHECKIN_PARAM平衡每个PF_CHECKOUT_PARAM。 不这样做会导致令人沮丧的性能并泄漏内存。 一旦签入，PF_ParamDef中的字段将不再有效。 PF_Err PF_CHECKIN_PARAM ( PF_InData *in_data, PF_ParamDef *param );|
| PF_REGISTER_UI |  注册一个自定义用户界面元素。 查看活动。 PF_Err PF_REGISTER_UI ( PF_InData *in_data, PF_CustomUIInfo *cust_info ); |
| PF_CHECKOUT_LAYER_AUDIO |  给定索引，start_time，duration，time_scale，rate，bytes_per_sample，num_channels和fmt_signed，After Effects将返回相应的PF_LayerAudio。 After Effects将执行任何必要的重采样。PF_Err PF_CHECKOUT_LAYER_AUDIO ( PF_InData *in_data, PF_ParamIndex index, A_long start_time, A_long duration, A_u_long time_scale, PF_UFixed rate, A_long bytes_per_sample, A_long num_channels, A_long fmt_signed, PF_LayerAudio *audio); |
| PF_CHECKIN_LAYER_AUDIO |  将所有对PF_CHECKOUT_LAYER_AUDIO的调用与PF_CHECKIN_LAYER_AUDIO的匹配调用进行平衡，无论错误情况如何。 PF_Err PF_CHECKIN_LAYER_AUDIO ( PF_InData *in_data, PF_LayerAudio audio ); |
| PF_GET_AUDIO_DATA |  返回有关PF_LayerAudio的信息。 音频后的所有参数都是可选的; 将您不感兴趣的任何值传递给0。 rate0是无符号的，并且fmt_signed0对于有符号应该是非零，对于无符号是零。 此回调用于读取音频信息的视觉效果。 要改变音频，请编写一个音频过滤器。 PF_Err PF_GET_AUDIO_DATA ( PF_InData *in_data, PF_LayerAudio audio, PF_SndSamplePtr *data0, A_long *num_samples0, PF_UFixed *rate0, A_long *bytes_per_sample0, A_long *num_channels0, A_long *fmt_signed0);|

