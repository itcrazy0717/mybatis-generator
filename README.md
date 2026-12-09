# mybatis-generator

#### 更新点 ！！！！！！

- 增强生成代码配置列表操作功能：选项可查看、删除和修改，增强灵活性
- 修复MySQL账号权限过大，跨库扫表问题
- 修复TINYINT(1)字段映射异常问题，增加TINYINT转Boolean类型选项（有时TINYINT并不代表true或false，此时不需要转换成Boolean类型）
- 升级MySQL驱动文件到8.4.0版本
- 适配达梦8 -2026.01.23
- 批量插入插件更新：1.字段有默认值：属性为null → 用默认值；属性非null → 正常传值; 2.字段无默认值：根据字段具体内容传值  -2026.03.20
- 批量插入插件更新：可根据具体配置，返回主键id -2026.04.23
- 达梦8模糊查询适配 -2026.05.07
- TinyInt默认转换成Integer，取消自定义选项 -2026.08.04
- 解决达梦8跨库问题 -2026.08.05
- 增加表搜索功能 -2026.11.18
- 修复selectByParamWithBLOBs无分页能力问题 -2026.12.09

#### 简介

该工具基于mybatis-generator-gui项目进行重构，调整原工具配置界面，并根据自己实际开发习惯进行相应调整，主要修改点如下：

- 升级mybatis-generator-core版本到1.3.7
- 升级MySQL驱动文件版本到8.4.0，兼容MySQL8.0以下版本，已满足绝大部分生产需求
- 重构配置界面，优化配置项，使其语义更加明确
- 插件默认化，无需勾选，默认常用插件，重构&添加相关插件，主要包含：批量插入插件、example内容替换插件、注释插件、排序插件、分页插件、xml文件覆写插件、TINYINT默认转换成Boolean插件
- 优化查询参数，参考自己生产使用情况，使其更符合开发习惯
- 实体对象与查询参数默认分目录存放，也可自定义配置，实现灵活管控
- 由于实际开发需求，目前只对MySQL数据库进行了测试，其他数据库未进行相应测试
- 原项目地址: https://github.com/zouzg/mybatis-generator-gui ,感谢原作者的无私奉献！

#### 相关说明

##### 工具运行相关界面

![img.png](src/main/resources/readmeimages/img.png)
![img.png](src/main/resources/readmeimages/img_1.png)
![img_2.png](src/main/resources/readmeimages/img_2.png)
<font color=red>代码生成截图如下：</font>

![img_3.png](src/main/resources/readmeimages/img_3.png)

##### 如何运行

##### <font color=red>jdk版本要求：jdk8效果最佳，且请使用小于jdk1.8.0_451的jdk版本运行此软件，高版本jdk不再内置javaFx，需自行下载配置</font>

- 1.下载项目后，直接运行：com.itcrazy.mybatis.generator.MainApplication
- 2.自行构建项目
  ```html
  git clone git@gitee.com:itcrazy0717/mybatis-generator.git
  cd mybatis-generator
  mvn jfx:jar
  cd target/jfx/app/
  java -jar mybatis-generator-gui.jar
  ```
- 3.可根据步骤2中生成的相关文件，自定义sh脚本的方式来实现快速启动，如下示例（根据实际情况修改相应路径即可)
  ```
  #!/bin/bash
  cd /Users/itcrazy/devsoft/mybatis-generator;
  /Library/Java/JavaVirtualMachines/jdk-1.8.jdk/Contents/Home/bin/java -jar mybatis-generator-ui.jar
