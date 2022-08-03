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
## 三、停车位置配置
预览变电站编辑的树结构，编辑机器巡检的地图，编辑机器巡检停车点，编辑机器巡检走的线
<br /> 1.检测区域树结构:  
下图是：上面检测区域设置后刷新后的结果  
![6](https://user-images.githubusercontent.com/20569620/182092427-a8f0c241-118e-4d26-b95b-f80db252f40c.png)  
<br /> 2.巡检地图编辑：  
选中停车位置配置树结构，下的具体地图信息。 
![7](https://user-images.githubusercontent.com/20569620/182092625-3eeddbf0-c48a-4d3f-b29e-7962e15c8e5b.png)
> <font color=red>注意:</font>   
> <font color=red>1.导航匹配地图为机器人导航地图ID</font>    
> <font color=red>2.层数：对应机器人巡检多个楼层的区域，如果巡检区域只是有一层则，填写1，多层则填写对应的层数</font>    
> <font color=red>3.特征：特征表示多层的主层区域，如果单层则下拉选择Main ，如果是其他层地图则拉下选中相应的特征。</font>    

<br /> 3.巡检停车点编辑：  
对应巡检地图下面的停车位置。如下图 
![8](https://user-images.githubusercontent.com/20569620/182093081-4d803feb-cf07-40cb-9c26-832224298063.png)
<br /> 4.巡检行走路线编辑：
巡检停车点下面对应的行走路线。如下图：   
![9](https://user-images.githubusercontent.com/20569620/182093121-2e4a7906-f89b-42cb-a0c2-a5f9d8b2a3c0.png)

## 四、台账管理
本模块是对检测点以及整个台账进行有限的编辑，加载台账:加载用EXECL编辑好的台账信息到下面的数据列表中。数据验证：对列表中的数据正确性做初步的验证，验证结果会在列表的序号标出,待验证符号是'!' ，验证通过是'√', 验证失败是'×' ,校验失败的原因可通过超链接'校验详细结果'查看。推送数据:把列表中的数据推送到左边的设备树中，只有验证都通过的数据才能推送，拉取台账：把左边的树结构拉取到右边的数据列表，导出台账：把列表中的数据导出到EXECL文件中，如下图:
<br />  1.设备树：  
连接机器人后点击设备树，查看检测的设备树。  
![10](https://user-images.githubusercontent.com/20569620/182093985-5d33acfe-ddf0-4bed-847f-5890edd683b9.png)
<br />  2.数据列表：  
查看设备树下的详细信息：并能修改部分信息。  
基础模板：导出下面的列表的基础EXECL ,列表。  
校验数据详细结果：如果发生校验不合格可查看到具体不合格原因。  
![11](https://user-images.githubusercontent.com/20569620/182094034-cf1c97c4-fc12-4022-84db-35e716e40947.png)
> <font color=red>注意: </font>
> <font color=red>1.在数据列表中可修改设备类型，纲量，检测类型，检测小类，停车点ID，采集类型，检测特征.</font>

## 五、检测点设置
编辑完成后的台账信息添加检测步骤以下是各个模块的具体说明
### 1.设备树展示部分  
点击设备树按钮刷新设备树.   
![12](https://user-images.githubusercontent.com/20569620/182094557-52a83494-e961-407d-815a-9f3315b9e5b6.png)  
### 2.视频播放和调用车体  
播放：播放机器人本体的视频。  
调用：调用机器人到具体的停车位置。  
停车：停止机器人的运动。  
![13](https://user-images.githubusercontent.com/20569620/182094647-5f730cd2-0895-4277-81d2-b1a49019169d.png)
> <font color=red> 注意:</font>
> <font color=red> 1. 上面是可见光，下面是红外部分.</font>
> <font color=red> 2. 可见光和红外的视频播放是按比例全屏</font>

### 3.仪表设置  
添加检测点识别步骤:  
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
![14](https://user-images.githubusercontent.com/20569620/182094943-8a6e07b0-9236-4087-81f4-778e2e36380d.png)
> <font color=red>注意:</font>
> <font color=red> 1.镜头控制区域前面的数字代表:最后一次点击过的镜头倍数的按钮，对应的镜头倍数.  本倍数对应与下面的”低倍算法“ 中的算法类型选相。</font>

### 4.红外设置  
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
![15](https://user-images.githubusercontent.com/20569620/182095696-ac1f7b0f-fc6c-4d96-bd7f-7bca612a2c59.png)
> <font color=red>注意:</font>
> <font color=red> 1.红外设置：自动对焦，获取焦距、近焦、远焦、获取焦距支持室外机器人，室内机器人红外相机不支持这些功能。</font>

### 5.局放检测  
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
![15 1](https://user-images.githubusercontent.com/20569620/182095791-2510fd77-cf2b-4214-ba14-6009de0ed06d.png)
### 6.振动检测  
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
![15 2](https://user-images.githubusercontent.com/20569620/182095945-b4e37ea2-402b-467b-9349-e96afeb2e2e6.png)
### 7.录像检测 
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.   
![15 3](https://user-images.githubusercontent.com/20569620/182096152-30c575c9-86c8-46de-a513-e794595d6f7a.png)
### 8.音频检测  
模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
![15 4](https://user-images.githubusercontent.com/20569620/182096340-af443f0c-fae8-4e54-b174-153c2bfe0a8a.png)
> <font color=red>注意:</font>
> <font color=red> 1.音频采集分为从麦克风获取或是用测振仪器获取音频信息。</font>

### 9.三相测温  
暂无：期待后续开发  
## 六、测点批量处理  
对未设置的检测点添加到已经设置过的检测点下面，添加到同一组下面的检测点云台位置，镜头焦距倍率都是一致.(本功能需要实际使用中验证效果是否合适).  
![16](https://user-images.githubusercontent.com/20569620/182097057-0d3d29c4-99fe-4683-8a2e-c4b174e276b7.png)
## 七、字典管理
​对连接设备的系统字典做编辑.  
### 1.识别类型  
识别类型：机器人能识别的仪表的类型。  
![17](https://user-images.githubusercontent.com/20569620/182097322-f70e9e72-4919-4e41-9b1c-00ff500854c8.png)
### 2.设备类型  
设备类型：机器人能识别的设备（本页是以变电站设备类型为例）  
![18](https://user-images.githubusercontent.com/20569620/182097423-f00b1e21-3bd4-4d7d-9f8c-a465fb64019a.png)
### 3.巡检动作  
巡检动作：巡检中机器人能做的识别步骤，本步骤对应与”检测点设置“中。  
![19](https://user-images.githubusercontent.com/20569620/182097655-15488c8a-e776-4755-893b-252e6695afc4.png)
### 4.巡检结果  
巡检结果对应，识别程序识别出的结果的转化数值。  
![20](https://user-images.githubusercontent.com/20569620/182097879-7901d1f5-ef5b-44b9-a4de-c94930946a6a.png)
### 5.巡检类型  
巡检类型：巡检的类型。  
![21](https://user-images.githubusercontent.com/20569620/182098033-73f237e2-0029-4b7e-b454-5130121dbd8e.png)
### 6.定位算法  
对应与“检测点设置中的->低倍算法”.  
![22](https://user-images.githubusercontent.com/20569620/182098107-60eb22c6-e0a0-4855-849d-3f80b682632d.png)
### 7.纲量  
纲量为检测设备的数值单位(后期需要不断的补充)。    
![23](https://user-images.githubusercontent.com/20569620/182098212-6a9747f6-ad21-4e74-9299-6adfd0db6c2b.png)
### 8.机器人类型  
机器人类型：现在的机器人配置。  
![24](https://user-images.githubusercontent.com/20569620/182098322-3e195df2-074a-49a5-a13b-767d977efb66.png)
### 9.其他  
暂无
## 八、数据同步
暂无
