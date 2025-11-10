# 前言

药品管理系统是基于SSM框架开发的一款适用于药品销售、库存管理等业务场景的信息化系统。本项目致力于提高药品管理的效率，减少人为错误，确保药品信息的安全可靠。以下为项目详细介绍，欢迎了解并参与开源贡献。

## 内容介绍

基于SSM的药品管理系统主要包括以下功能模块：用户管理、药品信息管理、库存管理、销售管理等。系统采用前后端分离的设计模式，前端负责展示用户界面，后端处理业务逻辑和数据存储。通过Vue.js实现数据双向绑定，使得前端页面更加简洁、高效。

## 技术介绍

### 语言：Java

### 使用框架：

- Spring：实现业务逻辑和事务管理
- SpringMVC：处理前端请求，返回响应数据
- MyBatis：数据持久化操作

### 前端技术：

- JavaScript（JS）
- Vue.js：前端框架
- CSS3：样式表

### 开发工具：

- IDEA/Eclipse

### 数据库：

- MySQL 5.7/8.0

### 数据库管理工具：

- phpstudy/Navicat

### JDK版本：

- jdk1.8

### Maven：

- apache-maven 3.8.1-bin

### 前端环境：

- Node.Js 12\14\16

## 核心代码

以下为药品管理系统中，药品信息管理模块的部分核心代码：

```java
// 药品信息实体类
public class Drug {
    private int id;
    private String name;
    private String producer;
    private BigDecimal price;
    // getter和setter方法
}

// 药品信息Mapper接口
public interface DrugMapper {
    int insert(Drug record);
    int update(Drug record);
    int deleteById(int id);
    Drug selectById(int id);
    List<Drug> selectAll();
}

// 药品信息Service接口及其实现类
public interface DrugService {
    void addDrug(Drug drug);
    void updateDrug(Drug drug);
    void deleteDrug(int id);
    Drug getDrugById(int id);
    List<Drug> getAllDrugs();
}

@Service
public class DrugServiceImpl implements DrugService {
    @Autowired
    private DrugMapper drugMapper;

    @Override
    public void addDrug(Drug drug) {
        drugMapper.insert(drug);
    }

    // 其他方法实现
}
```

## 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

## 项目截图

![封面图片](https://img11.360buyimg.com/ddimg/jfs/t1/338263/12/9632/95783/68c2933dFab9484f0/f43680c349972de1.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/339142/26/9639/56588/68c29315Fc4562178/9fbf3a0398cf2b99.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/344999/27/2073/31927/68c29315Fdf1c1d3b/ef9eb1ca435ac502.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/336880/40/8971/45891/68c29316F47af19c8/60c0ca37f86ac295.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/331594/31/12061/95900/68c29316Fef4872b1/28879ede42a85f7b.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/337935/8/9562/23730/68c29316F14e005a0/938ab0374f307596.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/342897/26/2140/63837/68c29316F50be04bb/02a1bb79af5026ed.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/338012/33/9559/44844/68c29317Fc48c4fe1/8b7b41983c304d70.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/331388/25/11593/24871/68c29318F1d03942a/f07a48aefb421d3b.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/325660/36/18973/67041/68c29317Fb282bd0c/d800ed927180d61a.jpg)

