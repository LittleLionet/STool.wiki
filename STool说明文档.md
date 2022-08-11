## 概述
&emsp;&emsp;本软件是为了配合SR-Robot系列硬件系统开发。主要的功能模块包含：机器人管理、变电站配置、停车位配置、台账管理、检测点设置、测点批量处理、字典管理、数据同步。
### 安装
&emsp;[下载安装包SToolSetup.exe](https://github.com/LittleLionet/STool/wiki/STool%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3/_edit) 进行安装。
## 一、机器人管理
&emsp;连接管理多台机器人，通过本模块可以连接机器人。连接成功后可查看机器人的相机类型、相机地址、以及分辨率，状态栏可查看连接机器人的信号状态、机器人电量、充电状态、机器人位置信息、机器人停车点位置。
1.机器人端本体配置  
&emsp;配置相机信息和机器人类型：配置文件的位置机器人程序中  Center程序/EquipCfgFiles/CameraInfo.xml 。
&emsp;&emsp;![1 1](https://user-images.githubusercontent.com/20569620/184100639-f2057669-791d-4fc5-a8ab-c6c2139db021.png)  
&emsp;配置文件的具体信息配置见配置文件中的说明。  
2.机器人连接  
&emsp;机器人IP为机器人本体工控机IP。    
&emsp;![1](https://user-images.githubusercontent.com/20569620/184101054-c137f505-6d1f-4d3b-be58-cefdc9c3a020.png)  
3.机器人状态   
&emsp;![2](https://user-images.githubusercontent.com/20569620/184101509-5fe87380-bab6-4254-b2da-e2ddc9e4698a.png)  
## 二、检测区域配置
&emsp;增加机器人、增加变电站、并配置之间的映射关系。  
1.机器人编辑  
&emsp;对机器设备编辑 
&emsp;![3](https://user-images.githubusercontent.com/20569620/184101878-5a8ebf33-b869-4d7d-9ed6-f407105b0494.png)  
&emsp;机器人ID：唯一ID。  
&emsp;机器人名称：机器人名称。  
&emsp;机器人类型：根据下拉和实际机器人类型填写。  
&emsp;可见光URL：机器人本体可见光相机Rtsp视频流。  
&emsp;红外光URL：机器人本体红外光相机Rtsp视频流。  
&emsp;机器人型号：根据实际机器人下拉填写。  
&emsp;URL查询：生成不同相机类型的Rtsp视频流。用于填写可见光URL，红外URL。具体如下图  
&emsp;![3 1](https://user-images.githubusercontent.com/20569620/184102014-16d47e45-3658-4e29-bc37-10da481dc42b.png)  
2.检测区域编辑  
&emsp;检测区域编辑，其中的绑定机器人：表示在这个检测区域下是否有机器人绑定。  
&emsp;![4](https://user-images.githubusercontent.com/20569620/184102139-00b89887-538c-4394-aa21-64f0416d4c3a.png)  
&emsp;检测区ID：唯一ID。  
&emsp;检测区名称：需要检测区域的名称。  
&emsp;检测区等级：要检测的区域的电压等级  
&emsp;检测区父ID：如果是根节点则填写（#），是子节点则是填写上一层数据的检测区ID。  
&emsp;绑定机器人：如果该区域有机器人则填选绑定，没有机器人只是添加个区域就是“未绑定”。  
> <font color=red>注意：变电站编辑是编辑变电站的树层级结构</font>   
> <font color=red>1. 检测区域父ID,如果本条数据是根节点，则填写（#）</font>    
> <font color=red>2. 检测区域父ID,如果本条数据是子节点，则填写（父节点检测区域编号） </font>   

3.检测区域与机器人映射  
&emsp;本映射是检测区域与机器人的映射列表，本映射可在一个检测区域中映射多个机器人，以实现本检测区域可多个多个机器人做巡检。  
&emsp;![5](https://user-images.githubusercontent.com/20569620/184102520-b574b800-7294-4841-85b7-8848fc85d238.png)  
&emsp;映射ID：唯一ID。  
&emsp;检测区ID：根据下拉选中要检测的区域。  
&emsp;映射名称：本条数据的名称。  
&emsp;机器人ID：根据下列选中机器人ID。  
&emsp;机器人在线状态：选中在线。   
## 三、停车位置配置
&emsp;预览变电站编辑的树结构，编辑机器巡检的地图，编辑机器巡检停车点，编辑机器巡检走的线
1.检测区域树结构  
&emsp;下图是：上面检测区域设置后刷新后的结果  
&emsp;![6](https://user-images.githubusercontent.com/20569620/182092427-a8f0c241-118e-4d26-b95b-f80db252f40c.png)    
2.巡检地图编辑：  
&emsp;选中停车位置配置树结构，下的具体地图信息。 
![7](https://user-images.githubusercontent.com/20569620/184105481-b554a56b-72b1-482e-863c-5c40a8453aa6.png)  
&emsp;检测区名称：下拉选中关联的检测区域。  
&emsp;地图名称：地图的名称。  
&emsp;导航地图ID：机器人本体导航系统当下的地图ID。  
&emsp;层数：机器人所在的检测层，如果是第一层，则是1.  
&emsp;特征：本地图的特征。    
> <font color=red>注意:</font>   
> <font color=red>1.导航匹配地图为机器人导航地图ID</font>    
> <font color=red>2.层数：对应机器人巡检多个楼层的区域，如果巡检区域只是有一层则，填写1，多层则填写对应的层数</font>    
> <font color=red>3.特征：特征表示多层的主层区域，如果单层则下拉选择Main ，如果是其他层地图则拉下选中相应的特征。</font>    

3.巡检停车点编辑：  
&emsp;对应巡检地图下面的停车位置。  
&emsp;![8](https://user-images.githubusercontent.com/20569620/184106042-2722b14b-3ba3-4971-b3dc-74a0ec4f643c.png)
&emsp;ID：为唯一ID。  
&emsp;机器人ID：根据机器人选中ID。  
&emsp;检测区域名称：机器人要检测的区域。  
&emsp;导航地图ID：机器人本体导航系统当下的地图ID。  
&emsp;停车点ID：机器人能停车的位置。  
&emsp;导航ｘ：机器人地图中导航的ｘ坐标。  
&emsp;导航ｙ：机器人地图中导航的ｙ坐标。  
&emsp;导航ｚ：机器人地图中导航的ｚ坐标。  
&emsp;地图ｘ：网页端显示地图的X位置。  
&emsp;地图ｙ：网页端显示地图的Y位置。  
&emsp;检测点类型：根据该位置需要做的任务选具体类型.  
> <font color=red>注意: </font>
> <font color=red>本表数据初始值由导航工具软件导入</font>  

4.巡检行走路线编辑：
&emsp;巡检停车点下面对应的行走路线。 
&emsp;![9](https://user-images.githubusercontent.com/20569620/184106811-07782624-f68a-4c7c-96da-ca15606e094c.png)
&emsp;ID：为唯一ID。  
&emsp;机器人ID：根据机器人选中ID。  
&emsp;检测区域名称：机器人要检测的区域。  
&emsp;导航地图ID：机器人本体导航系统当下的地图ID。  
&emsp;开始点ID：根据实际位置选填。  
&emsp;结束点ID：根据实际位置选填。  
&emsp;距离：两位置之间的距离。  
&emsp;转弯：无。  
&emsp;类型：无。  
> <font color=red>注意: </font>
> <font color=red>本数据初始值由导航工具软件导入</font>  

## 四、台账管理
&emsp;&emsp;本模块是对检测点以及整个台账进行有限的编辑，加载台账:加载用EXECL编辑好的台账信息到下面的数据列表中。数据验证：对列表中的数据正确性做初步的验证，验证结果会在列表的序号标出,待验证符号是'!' ，验证通过是'√', 验证失败是'×' ,校验失败的原因可通过超链接'校验详细结果'查看。推送数据:把列表中的数据推送到左边的设备树中，只有验证都通过的数据才能推送，拉取台账：把左边的树结构拉取到右边的数据列表，导出台账：把列表中的数据导出到EXECL文件中.  
1.设备树  
&emsp;连接机器人后点击设备树，查看检测的设备树。  
&emsp;![10](https://user-images.githubusercontent.com/20569620/182093985-5d33acfe-ddf0-4bed-847f-5890edd683b9.png)  
2.数据列表  
&emsp;查看设备树下的详细信息：并能修改部分信息。  
&emsp;基础模板：导出下面的列表的基础EXECL ,列表。  
&emsp;校验数据详细结果：如果发生校验不合格可查看到具体不合格原因。  
&emsp;![11](https://user-images.githubusercontent.com/20569620/182094034-cf1c97c4-fc12-4022-84db-35e716e40947.png)  
&emsp;以下是基础模板   
&emsp;![11 1](https://user-images.githubusercontent.com/20569620/184107449-fcc554a1-be78-4b8b-bd55-26903abbf039.png)  
&emsp;填写内容请根据列名详细填写。   
> <font color=red>注意: </font>
> <font color=red>1.在数据列表中可修改设备类型，纲量，检测类型，检测小类，停车点ID，采集类型，检测特征.</font>
> <font color=red>2.EXECL 编辑 关于ID的位置不要填写,初始为空,如果再次从机器人导出则会自动的填写。</font>  

## 五、检测点设置
&emsp;&emsp;编辑完成后的台账信息添加检测步骤以下是各个模块的具体说明
### 1.设备树展示部分  
&emsp;点击设备树按钮刷新设备树.   
&emsp;![12](https://user-images.githubusercontent.com/20569620/182094557-52a83494-e961-407d-815a-9f3315b9e5b6.png)  
### 2.视频播放和调用车体  
&emsp;播放：播放机器人本体的视频。  
&emsp;调用：调用机器人到具体的停车位置。  
&emsp;停车：停止机器人的运动。  
&emsp;![13](https://user-images.githubusercontent.com/20569620/182094647-5f730cd2-0895-4277-81d2-b1a49019169d.png)
> <font color=red> 注意:</font>
> <font color=red> 1. 上面是可见光，下面是红外部分.</font>
> <font color=red> 2. 可见光和红外的视频播放是按比例全屏</font>

### 3.仪表设置  
&emsp;添加检测点识别步骤:  
&emsp;模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
&emsp;![14](https://user-images.githubusercontent.com/20569620/184108275-fa442e19-ae45-4e82-9745-660bb67958b0.png)  
&emsp;1. 微调  
&emsp;&emsp;选中后控制云台上下按照微调角度.  
&emsp;2. 补光灯控制联动  
&emsp;&emsp;选中控制联动：点击开/关补光灯会联动车体打开/关闭补光灯。取消控制联动：点击开/关补光灯着不联动车体打开/关闭补光灯。  
&emsp;&emsp;![14 3](https://user-images.githubusercontent.com/20569620/184108538-dfe2dcba-2eb3-4410-b91d-e1da81fab2e3.png)  
&emsp;3.低倍模板  
&emsp;&emsp;弹出对话框如下图  
&emsp;&emsp;![14 1](https://user-images.githubusercontent.com/20569620/184109163-c093ac16-973c-42c2-a7d1-2e614320fce6.png)  
&emsp;&emsp;低倍模板分为三类  
&emsp;&emsp;1. 无：正常的模板(不代表不抓取模板) ，与不选中“低倍按钮”前面的“高级”直接抓取的模板一致，约定模板名称为(组ID-DW倍数.jpg)，例:154-DW5.jpg。  
&emsp;&emsp;2. 补光灯模板：扩展模板，不与其他模板产生冲突，是该测点下的额外模板，约定模板名称为(组ID-L-DW倍数.jpg)，例:154-L-DW5.jpg。  
&emsp;&emsp;3. 时段段模板：扩展模板，不与其他模板产生冲突，是该测点下的额外模板，约定模板名称为(组ID-D(开始小时分钟-结束小时分钟)-DW倍数.jpg)，时间段模板可添加多个，但多个时间段不能重复，例:154-D(1400-1800)-DW5.jpg。  
&emsp;4.高倍模板  
&emsp;&emsp;弹出对话框如下图  
&emsp;&emsp;![14 2](https://user-images.githubusercontent.com/20569620/184109643-e55c271f-4e97-4c94-b564-c7a58b42a9a8.png)  
&emsp;&emsp;高倍模板分为四类  
&emsp;&emsp;1. 无：正常的模板(不代表不抓取模板) ，与不选中"高倍按钮"前面的“高级”直接抓取的模板一致，约定模板名称为(检测点ID-SB.jpg)，例:154-SB.jpg。    
&emsp;&emsp;2. 补光灯模板：扩展模板，不与其他模板产生冲突，是该测点下的额外模板，约定模板名称为(检测点ID-L-SB.jpg)，例:154-L-SB.jpg。
&emsp;&emsp;3. 时段段模板：扩展模板，不与其他模板产生冲突，是该测点下的额外模板，约定模板名称为(检测点-D(开始小时分钟-结束小时分钟)-SB.jpg)，时间段模板可添加多个，但多个时间段不能重复，例:154-D(1400-1800)-SB.jpg。  
&emsp;&emsp;4. 液位计多模板顺序：针对类似液位计检测仪表的检测，及一张图片无法覆盖整个检测区域的检测点，需要拍摄多张图片作为识别模板。拍摄的顺序为选中的下拉框的顺序，约定模板名称为(*-SB模板顺序.jpg) ，多模板顺序可以与时间段、补光灯、无 类型的模板混合使用，例:154-D(1400-1800)-SB1.jpg ，154-L-SB1.jpg。  
&emsp;5.水印  
&emsp;&emsp;一张图片识别多个检测点，单独的标记图片中识别的检测点。生成的水印图片最后在“设置图像识别“的过程中使用。  
> <font color=red>注意:</font>  
> <font color=red> 1.点击低倍模板的时候会关联到下一步的低倍算法。</font>  
> <font color=red> 2.低倍模板位置: 低倍相应机器人IP位置下面的 Robot_TemplateImage 文件夹中。</font>   
> <font color=red> 3.高倍模板位置: 低倍相应机器人IP位置下面的 Server_TemplateImage 文件夹中。</font>  
> <font color=red> 4.水印模板位置: 低倍相应机器人IP位置下面的 SY_TemplateImage文件夹中。</font>  

### 4.红外设置  
&emsp;模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
&emsp;![15](https://user-images.githubusercontent.com/20569620/182095696-ac1f7b0f-fc6c-4d96-bd7f-7bca612a2c59.png)
> <font color=red>注意:</font>
> <font color=red> 1.红外设置：自动对焦，获取焦距、近焦、远焦、获取焦距支持室外机器人，室内机器人红外相机不支持这些功能。</font>

### 5.局放检测  
&emsp;模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
&emsp;![15 1](https://user-images.githubusercontent.com/20569620/182095791-2510fd77-cf2b-4214-ba14-6009de0ed06d.png)
### 6.振动检测  
&emsp;模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
&emsp;![15 2](https://user-images.githubusercontent.com/20569620/182095945-b4e37ea2-402b-467b-9349-e96afeb2e2e6.png)
### 7.录像检测 
&emsp;模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.   
&emsp;![15 3](https://user-images.githubusercontent.com/20569620/182096152-30c575c9-86c8-46de-a513-e794595d6f7a.png)
### 8.音频检测  
&emsp;模板创建->对添加的步骤做对应的修改，具体的修改方式由按钮提示操作.  
&emsp;![15 4](https://user-images.githubusercontent.com/20569620/182096340-af443f0c-fae8-4e54-b174-153c2bfe0a8a.png)
> <font color=red>注意:</font>
> <font color=red> 1.音频采集分为从麦克风获取或是用测振仪器获取音频信息。</font>

### 9.三相测温  
&emsp;暂无：期待后续开发  
## 六、测点批量处理  
&emsp;对未设置的检测点添加到已经设置过的检测点下面，添加到同一组下面的检测点云台位置，镜头焦距倍率都是一致.(本功能需要实际使用中验证效果是否合适).  
![16](https://user-images.githubusercontent.com/20569620/184125568-c45a6cdc-d987-4394-a8e8-74fcbac3adbc.png)  
## 七、字典管理
​&emsp;对连接设备的系统字典做编辑.  
### 1.识别类型  
&emsp;&emsp;识别类型：机器人能识别的仪表的类型。对应与台账信息中检测点类型.  
&emsp;&emsp;![17](https://user-images.githubusercontent.com/20569620/182097322-f70e9e72-4919-4e41-9b1c-00ff500854c8.png)  
### 2.设备类型  
&emsp;&emsp;设备类型：机器人能识别的设备（本页是以变电站设备类型为例）对应与台账信息中的测点小类.  
&emsp;&emsp;![18](https://user-images.githubusercontent.com/20569620/182097423-f00b1e21-3bd4-4d7d-9f8c-a465fb64019a.png)  
### 3.巡检动作  
&emsp;&emsp;巡检动作：巡检中机器人能做的识别步骤，对应与”检测点设置“中的检测步骤。 
&emsp;&emsp;![19](https://user-images.githubusercontent.com/20569620/182097655-15488c8a-e776-4755-893b-252e6695afc4.png)  
### 4.巡检结果  
&emsp;&emsp;巡检结果对应，识别程序识别出的结果的转化数值。  
&emsp;&emsp;![20](https://user-images.githubusercontent.com/20569620/182097879-7901d1f5-ef5b-44b9-a4de-c94930946a6a.png)  
### 5.巡检类型  
&emsp;&emsp;巡检类型：巡检的类型。  
&emsp;&emsp;![21](https://user-images.githubusercontent.com/20569620/182098033-73f237e2-0029-4b7e-b454-5130121dbd8e.png)  
### 6.定位算法  
&emsp;&emsp;对应与“检测点设置中的->低倍算法”.  
&emsp;&emsp;![22](https://user-images.githubusercontent.com/20569620/182098107-60eb22c6-e0a0-4855-849d-3f80b682632d.png)  
### 7.纲量  
&emsp;&emsp;纲量为检测设备的数值单位(后期需要不断的补充)。对应与台账信息中的纲量单位   
&emsp;&emsp;![23](https://user-images.githubusercontent.com/20569620/182098212-6a9747f6-ad21-4e74-9299-6adfd0db6c2b.png)  
### 8.机器人类型  
&emsp;&emsp;机器人类型：现在的机器人配置。  
&emsp;&emsp;![24](https://user-images.githubusercontent.com/20569620/182098322-3e195df2-074a-49a5-a13b-767d977efb66.png)  
### 9.其他  
&emsp;暂无
## 八、数据同步
&emsp;暂无
