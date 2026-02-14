# ScanLineZBuffer

## 项目简介

ScanLineZBuffer是一个使用C++和MFC实现的扫描线Z缓冲算法的3D渲染程序。该项目实现了基于扫描线的Z缓冲算法，用于高效地渲染3D模型。

## 核心功能

- 实现扫描线Z缓冲算法，用于3D模型的深度测试和渲染
- 支持加载和显示3DS格式的3D模型文件
- 支持模型的旋转操作
- 支持显示模型的边
- 提供友好的MFC图形界面

## 技术实现

### 核心算法

项目实现了扫描线Z缓冲算法，主要步骤如下：

1. **初始化**：创建帧缓冲区(FrameBuffer)和Z缓冲区(ZBuffer)，初始化多边形列表和边列表
2. **加载模型**：通过lib3ds库加载3DS格式的模型文件
3. **多边形处理**：将模型分解为多边形，并计算每个多边形的属性
4. **边处理**：为每个多边形生成边，并按y最大值排序
5. **扫描线处理**：
   - 从上到下扫描每条扫描线
   - 维护活动多边形列表和活动边列表
   - 对每条扫描线上的像素进行深度测试和颜色计算
   - 更新帧缓冲区和Z缓冲区
6. **显示结果**：将帧缓冲区的内容显示到屏幕上

### 数据结构

- **CPoint3D**：3维点类，用于表示3D空间中的点
- **CPolygon**：多边形类，用于表示3D模型中的多边形
- **CEdge**：边类，用于表示多边形的边
- **CActiveEdge**：活化边类，用于扫描线算法中的边处理
- **CPolygonList**：多边形列表类，用于管理多边形
- **CEdgeList**：边列表类，用于管理边
- **CScanLineZbufferProcess**：扫描线Z缓冲算法实现类，包括3DS文件加载，旋转，扫描过程，显示等

## 项目结构

```
ScanLineZBuffer/
├── ScanLineZBuffer/           # 主项目目录
│   ├── Debug/                 # 调试版本输出
│   ├── Release/               # 发布版本输出
│   ├── res/                   # 资源文件
│   ├── ActiveEdge.cpp/h       # 活化边类
│   ├── Edge.cpp/h             # 边类
│   ├── EdgeList.cpp/h         # 边列表类
│   ├── Point3D.cpp/h          # 3D点类
│   ├── Polygon.cpp/h          # 多边形类
│   ├── PolygonList.cpp/h      # 多边形列表类
│   ├── ScanLineZbufferProcess.cpp/h  # 核心算法实现
│   ├── ScanLineZBuffer.cpp/h  # 应用程序主类
│   ├── ScanLineZBufferDoc.cpp/h  # 文档类
│   ├── ScanLineZBufferView.cpp/h  # 视图类
│   └── MainFrm.cpp/h          # 主框架类
├── lib3ds/                    # lib3ds库目录（无需提交到Git）
├── release/                   # 发布目录
│   ├── ScanLineZBuffer.exe    # 可执行文件
│   └── lib3ds-2_0.dll         # lib3ds库文件
├── README.md                  # 项目说明文件
├── jeep.3ds                   # 示例模型文件
└── 灯笼.3DS                   # 示例模型文件
```

## 环境要求

- Visual Studio 2013或更高版本
- Windows操作系统
- MFC库

## 使用方法

1. 编译项目：在Visual Studio中打开`ScanLineZBuffer.sln`解决方案文件，编译生成可执行文件
2. 运行程序：执行`release/ScanLineZBuffer.exe`或调试版本
3. 加载模型：点击"File"菜单，选择"Open"，打开3DS格式的模型文件
4. 查看效果：程序会自动渲染并显示3D模型

## 示例模型

项目包含两个示例3DS模型文件：
- `jeep.3ds`：吉普车模型
- `灯笼.3DS`：灯笼模型

## 核心代码

### 扫描线算法实现

扫描线算法的核心实现位于`ScanLineZbufferProcess.cpp`文件中的`Scan()`方法：

```cpp
void CScanLineZbufferProcess::Scan()
{
    ActivePolygonList = new CPolygonList();//活动多边形表
    ActiveEdgeList = new CActiveEdge();//活动边表

    for(int y = nHeight/2; y>-nHeight/2;y--)//从下向上扫描
    {
        try
        {
            //step1 处理新的多边形加入活动多边形表,处理新多边形时添加边到活动边表
            AddActivePolygonList(y);
            AddActiveEdgeList(y);

            //step2 插值计算颜色值
            UpdateZBufferColor(y);
            
            //活动多边形表中的元素修改
            UpdateActivePolygonList();

            //step3 活动边表中的元素修改:修改老的活动边表中的每一条边，得到下一条扫描线的活动边表
            UpdateActiveEdgeList(y);
        }
        catch(...)
        {
            AfxMessageBox(_T("扫描出错"));
        }
    }
}
```

### 3DS文件加载

3DS文件加载功能通过lib3ds库实现，位于`ScanLineZbufferProcess.cpp`文件中的`Load3ds()`方法：

```cpp
bool CScanLineZbufferProcess::Load3ds(char *argv)
{
    getScalFor3dsFile(argv);//计算缩放因子

    model = lib3ds_file_open(argv);//加载到内存

    if (!model) {
        AfxMessageBox(_T("读3ds文件失败\n"));
        return false;
    }

    Lib3dsNode *nod;
    for (nod=model->nodes; nod!=NULL; nod=nod->next)
    {
        if(nod->type==LIB3DS_NODE_MESH_INSTANCE)
        {
            render_node(nod);
        }
    }   

    lib3ds_file_free(model);
    return true;
}
```

## 注意事项

- 项目使用了lib3ds库来读取3DS格式的模型文件，该库已包含在项目中
- lib3ds文件夹无需提交到Git
- 项目在Visual Studio 2013环境下开发，可能需要在较新版本的Visual Studio中进行兼容性调整

## 许可证

本项目为学习用途的开源项目，可自由使用和修改。
