## 1.概述
本软件是为了配合SR-Robot系列硬件系统开发。主要的功能模块包含：机器人管理、变电站配置、停车位配置、台账管理、检测点设置、测点批量处理、字典管理、数据同步。
## 2.机器人管理
连接管理多台机器人，通过本模块可以连接机器人。连接成功后可查看机器人的相机类型、相机地址、以及分辨率，状态栏可查看连接机器人的信号状态、机器人电量、充电状态、机器人位置信息、机器人停车点位置。如下图
<br /> 1.机器人连接：
<br />![机器人连接](https://user-images.githubusercontent.com/20569620/179645741-622f7997-a71a-48fe-acc8-8d8804b1291d.png)
<br /> 2.机器人状态：  
![机器人状态](https://user-images.githubusercontent.com/20569620/179645790-f1cc8254-f31e-447d-a3a2-368fa9e7eb32.png)  
## 3.变电站配置
增加机器人、增加变电站、并配置之间的映射关系。如下图：
<br /> 1.机器人编辑：
![3](https://user-images.githubusercontent.com/20569620/179652595-1ff9cb7d-a813-4859-8a40-f34003e6c957.png)
<br /> 2.变电站编辑：
![4](https://user-images.githubusercontent.com/20569620/179652666-9c14dc5f-0686-4637-b5fc-09a7b0fc7fc2.png)
> 注意：变电站编辑是编辑变电站的树层级结构
>  1. 检测区域父ID,如果本条数据是根节点，则填写（#）
>  2. 检测区域父ID,如果本条数据是子节点，则填写（父节点检测区域编号） 
   
<br /> 3.变电站机器人映射：
![5](https://user-images.githubusercontent.com/20569620/179653059-c9fec5ea-bf30-4e14-b92d-3da359e8ed41.png)
## 4.停车位置配置
预览变电站编辑的树结构，编辑机器巡检的地图，编辑机器巡检停车点，编辑机器巡检走的线
<br /> 1.变电站树结构:  
![6](https://user-images.githubusercontent.com/20569620/179656297-792f9f86-9781-4d91-a1e8-2fa59b8d9cd2.png)
<br /> 2.巡检地图编辑：  
![7](https://user-images.githubusercontent.com/20569620/179656369-f93f63e3-3422-464d-8572-b13c6316ab19.png)
> 注意: 导航匹配地图为机器人导航地图ID  

<br /> 3.巡检停车点编辑：  
![8](https://user-images.githubusercontent.com/20569620/179656613-733b6b7d-b686-4d88-b9cb-5fb64339ce6c.png)
<br /> 4.巡检行走路线编辑：  
![9](https://user-images.githubusercontent.com/20569620/179656650-e812ecb5-5a8b-48ac-aee8-ee2870c2dcae.png)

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
