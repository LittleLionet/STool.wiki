## 概述
本软件是为了配合SR-Robot系列硬件系统开发。主要的功能模块包含：机器人管理、变电站配置、停车位配置、台账管理、检测点设置、测点批量处理、字典管理、数据同步。
## 一、机器人管理
连接管理多台机器人，通过本模块可以连接机器人。连接成功后可查看机器人的相机类型、相机地址、以及分辨率，状态栏可查看连接机器人的信号状态、机器人电量、充电状态、机器人位置信息、机器人停车点位置。如下图
<br /> 1.机器人连接：
<br />![1](https://user-images.githubusercontent.com/20569620/182089893-1b4f5537-b105-4ea1-bb16-d1de63086e04.png)
<br /> 2.机器人状态：  
![2](https://user-images.githubusercontent.com/20569620/182090188-c2d4f6a3-4e07-48e5-a89b-f9c9f9c8ded2.png)
## 二、检测区域配置
增加机器人、增加变电站、并配置之间的映射关系。如下图：
<br /> 1.机器人编辑：  
对机器设备编辑：如下图
![3](https://user-images.githubusercontent.com/20569620/182090630-f9d0569e-938d-43b9-9b50-3452d560d16c.png)
<br /> 2.检测区域编辑：  
检测区域编辑，其中的绑定机器人：表示在这个检测区域下是否有机器人绑定。  
![4](https://user-images.githubusercontent.com/20569620/182091230-1538f37f-5adc-47df-9cd7-ab22ec25164e.png)
> <font color=red>注意：变电站编辑是编辑变电站的树层级结构</font> 
> <font color=red>1. 检测区域父ID,如果本条数据是根节点，则填写（#）</font>  
> <font color=red>2. 检测区域父ID,如果本条数据是子节点，则填写（父节点检测区域编号） </font>  

<br /> 3.检测区域与机器人映射：
本映射是检测区域与机器人的映射列表，本映射可在一个检测区域中映射多个机器人，以实现本检测区域可多个多个机器人做巡检。
![5](https://user-images.githubusercontent.com/20569620/182091931-3b828f27-dd90-40f1-8391-d4c0fdefc885.png)  
## 4.停车位置配置
预览变电站编辑的树结构，编辑机器巡检的地图，编辑机器巡检停车点，编辑机器巡检走的线
<br /> 1.检测区域树结构:  
下图是：上面检测区域设置后刷新后的结果  
![6](https://user-images.githubusercontent.com/20569620/182092427-a8f0c241-118e-4d26-b95b-f80db252f40c.png)  
<br /> 2.巡检地图编辑：  
选中停车位置配置树结构，下的具体地图信息。 
![7](https://user-images.githubusercontent.com/20569620/182092625-3eeddbf0-c48a-4d3f-b29e-7962e15c8e5b.png)
> 注意: 
> 1.导航匹配地图为机器人导航地图ID  
> 2.层数：对应机器人巡检多个楼层的区域，如果巡检区域只是有一层则，填写1，多层则填写对应的层数  
> 3.特征：特征表示多层的主层区域，如果单层则下拉选择Main ，如果是其他层地图则拉下选中相应的特征。</font>  
<br /> 3.巡检停车点编辑：  
对应巡检地图下面的停车位置。如下图 
![8](https://user-images.githubusercontent.com/20569620/182093081-4d803feb-cf07-40cb-9c26-832224298063.png)
<br /> 4.巡检行走路线编辑：
巡检停车点下面对应的行走路线。如下图：   
![9](https://user-images.githubusercontent.com/20569620/182093121-2e4a7906-f89b-42cb-a0c2-a5f9d8b2a3c0.png)

## 5.台账管理
本模块是对检测点以及整个台账进行有限的编辑，加载台账:加载用EXECL编辑好的台账信息到下面的数据列表中。数据验证：对列表中的数据正确性做初步的验证，验证结果会在列表的序号标出,待验证符号是'!' ，验证通过是'√', 验证失败是'×' ,校验失败的原因可通过超链接'校验详细结果'查看。推送数据:把列表中的数据推送到左边的设备树中，只有验证都通过的数据才能推送，拉取台账：把左边的树结构拉取到右边的数据列表，导出台账：把列表中的数据导出到EXECL文件中，如下图:
<br />  1.设备树：  
![10](https://user-images.githubusercontent.com/20569620/179676675-a10c0a0e-85fc-4bba-8da5-26ef2363450a.png)
<br />  2.数据列表：  
![11](https://user-images.githubusercontent.com/20569620/179676759-b738ea36-44a2-4a3e-a878-58d12ddd817c.png)

## 6.检测点设置
编辑完成后的台账信息添加检测步骤以下是各个模块的具体说明
<br />  1.设备树展示部分  
点击设备树按钮刷新设备树  
![12](https://user-images.githubusercontent.com/20569620/179684272-db8e5009-27af-4210-9316-d297a6c57f9e.png)  
<br />  2.视频播放和调用车体  
![13](https://user-images.githubusercontent.com/20569620/179684386-fbd6e1ce-fa56-402a-9e08-3a9096551da2.png)
> 注意:
> 1. 上面是可见光，下面是红外部分.
> 2. 可见光和红外的视频播放是按比例全屏

<br />  3.仪表设置  
添加检测点识别步骤:  
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
![14](https://user-images.githubusercontent.com/20569620/179685274-e60baabf-2f10-4d56-9b86-c447a1a242b4.png)
<br />  4.红外设置  
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
![15](https://user-images.githubusercontent.com/20569620/179685396-58671588-145c-4082-8368-24b0f2c981d6.png)

## 7.测点批量处理
对未设置的检测点添加到已经设置过的检测点下面，添加到同一组下面的检测点云台位置，镜头焦距倍率都是一致.(本功能需要实际使用中验证效果是否合适).  
![16](https://user-images.githubusercontent.com/20569620/179686962-e797f46d-17ca-429f-9b16-6d741636e326.png)

## 8.字典管理
​对连接设备的系统字典做编辑.  
<br />  1.识别类型  
![17](https://user-images.githubusercontent.com/20569620/179690682-dcc18c50-8dd5-4c88-9396-5065f503814e.png)
<br />  2.设备类型  
![18](https://user-images.githubusercontent.com/20569620/179690805-3562afca-7a75-49b0-b198-9f5a83bdf759.png)
<br />  3.巡检类型  
![19](https://user-images.githubusercontent.com/20569620/179690935-86f5dabb-3373-48f0-a324-815fd404a57e.png)
<br />  4.巡检结果  
![20](https://user-images.githubusercontent.com/20569620/179691073-87847f2d-3372-41de-bb99-892b7b5cc89b.png)
<br />  5.巡检类型  
![21](https://user-images.githubusercontent.com/20569620/179691158-162d54aa-21a2-49e5-aa28-6f426e9dc324.png)
<br />  6.定位算法  
![22](https://user-images.githubusercontent.com/20569620/179691274-b72997e8-e392-4271-9e56-21234c21ccda.png)
<br />  7.纲量  
![23](https://user-images.githubusercontent.com/20569620/179691406-8b6517dc-d9f2-486c-b20c-e8d2df3ba6cb.png)
<br />  8.机器人类型  
![24](https://user-images.githubusercontent.com/20569620/179691560-3f6294b0-fcf7-4226-ad90-d1e3c8b79499.png)
<br />  9.其他  
暂无
## 9.数据同步
暂无
