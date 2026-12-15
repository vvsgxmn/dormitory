# 基于SpringBoot+Vue的高校宿舍管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校学生公寓日常后勤运营场景的智慧宿舍管理平台，针对传统宿舍床位台账混乱、入住调宿核验繁琐、设施报修响应滞后以及访客卫生管理缺乏留痕等痛点，将楼栋房间床位维护、入住退宿分配、调宿审批、在线报修、访客登记与卫生检查整合于统一前后端分离工程中，构建“资源建档—入住分配—日常服务—数据监管”的完整宿舍管理闭环。

系统采用 Spring Boot + MyBatis-Plus + Vue3 前后端分离架构，结合 JWT 实现管理员、宿管员与学生三类角色的协同作业与权限隔离；内置自动床位生成、入住性别与空闲校验、调宿自动迁移、退宿床位释放及 ECharts 运营看板等核心业务规则，适合作为毕业设计、课程设计与高校后勤信息化实践参考。

## 主要功能模块

- **三角色认证与用户管理**：支持管理员、宿管员与学生统一入口登录并自动分流至对应界面，支持演示账号一键体验及后台账号增删、密码重置与筛选管理
- **楼栋房间与床位生成**：支持新建宿舍楼栋、设置性别属性并指派负责宿管员，按楼栋新增房间后自动生成对应床位，且禁止删除仍有学生在住的房间
- **入住分配与退宿核销**：在入住管理中为学生分配空闲床位，系统自动校验床位占用、学生既有住宿及楼栋性别一致性，退宿办理后自动释放床位资源
- **调宿退宿在线审批**：学生可提交调宿或退宿申请并追踪办理进度，管理员与宿管员审批通过后系统自动完成床位迁移或退宿结算，驳回则保持原状
- **在线报修与维修跟进**：学生端支持图文提交宿舍设施报修申请并查看处理状态，宿管员与管理员可在报修管理后台接单派工、更新进度并闭环反馈
- **宿舍卫生检查与评分**：支持管理员或宿管员定期登记宿舍卫生检查结果与量化评分，学生端可在我的卫生页面实时查看所属寝室的卫生检查历史
- **宿舍访客登记与管理**：提供学生在线报备及宿管后台登记双通道访客管理，完整记录来访人员信息、出入时间与事由，保障学生公寓出入安全规范
- **宿舍公告置顶与看板**：支持管理员发布并置顶重要宿舍通知以便学生端优先阅读，后台首页基于 ECharts 可视化汇总楼栋、房间、入住及报修运营指标

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Validation + Hutool + Lombok
- **前端**：Vue 3.5 + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E5%AD%A6%E7%94%9F%E9%A6%96%E9%A1%B5.png" alt="学生首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E6%88%91%E7%9A%84%E5%AE%BF%E8%88%8D.png" alt="我的宿舍" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E5%9C%A8%E7%BA%BF%E6%8A%A5%E4%BF%AE.png" alt="在线报修" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E6%A5%BC%E6%A0%8B%E7%AE%A1%E7%90%86.png" alt="楼栋管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E5%85%A5%E4%BD%8F%E7%AE%A1%E7%90%86.png" alt="入住管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E6%8A%A5%E4%BF%AE%E7%AE%A1%E7%90%86.png" alt="报修管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/dormitory/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
