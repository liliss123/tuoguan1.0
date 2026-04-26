# 托管班小程序 P0

这是根据《托管班小程序 P0 开发施工手册》初始化的微信小程序云开发项目。

## 当前完成范围

- 微信小程序原生项目骨架
- 员工端与家长端入口
- 微信云函数登录，获取真实 openid
- `users` 集合用户模型，含 `tenant_id`、`role`、`campus_ids`、`class_ids`
- 登录页可创建/切换当前 openid 的开发期测试角色
- 员工首页通过云函数读取角色菜单
- 家长首页假数据与日报入口
- 学员、教学、日报、我的页面占位
- 云函数 `getStaffHomeData`，用于后端校验员工端访问权限
- `classes` 集合班级管理，支持列表、新增、编辑和角色权限校验
- `students` 集合学员管理，支持列表、搜索、班级筛选、新增、编辑、详情和角色权限校验
- `parent_student_relations` 集合家长绑定，家长按手机号自动匹配孩子并支持切换
- `attendance_records` 集合签到打卡，支持到校、离校、请假/缺勤和签到照片
- `homework_records` 集合作业记录，支持状态、科目、备注、图片
- `daily_reports` 集合日报生成、保存、发布和家长查看
- `payment_records` 集合人工收费登记和到期提醒
- `ai_usage_logs` 集合记录 AI 润色调用
- `tool_items` 集合维护职位以外的工具配置、错题本、举一反三、学情报告等轻量功能
- `manageTools` 云函数接入职位权限、员工角色启停和首页/教学页工具配置
- `leave_requests` 集合保存家长端请假申请
- `manageParentTools` 云函数接入家长端错题本、缴费记录和请假申请

## 如何运行

1. 打开微信开发者工具。
2. 选择“导入项目”。
3. 项目目录选择本文件夹：`C:\Users\Admin\Desktop\托管系统`。
4. AppID 可以先选择测试号或自己的小程序 AppID。
5. 在微信开发者工具里开通云开发。
6. 在云开发数据库里创建集合：`users`、`classes`、`students`、`parent_student_relations`、`attendance_records`、`homework_records`、`daily_reports`、`payment_records`、`ai_usage_logs`、`tool_items`、`leave_requests`。
7. 上传并部署云函数：`login`、`getStaffHomeData`、`manageClasses`、`manageStudents`、`manageParentBinding`、`manageAttendance`、`manageHomework`、`manageReports`、`managePayments`、`polishDailyReport`、`manageTools`、`manageParentTools`。
8. 导入后点击“编译”。

## 任务 2 验收方法

1. 进入登录页，选择“老板”，点击“进入小程序”。
2. 进入员工首页后，应看到“签到拍照、学员管理、录作业、生成日报、缴费登记、班级管理、家长管理、员工管理”等入口。
3. 返回登录页，选择“老师”，再次进入。
4. 老师首页应只看到教学相关入口，不应看到“缴费登记、班级管理、家长管理、员工管理”。
5. 返回登录页，选择“家长”，应进入家长首页，不能进入员工首页。
6. 打开云开发数据库 `users` 集合，可以看到当前微信 openid 对应的用户记录，包含 `role`、`user_type`、`tenant_id` 等字段。

## 任务 4 验收方法

1. 确认云数据库已经创建 `students` 集合。
2. 上传并部署 `manageStudents` 云函数。
3. 先用“老板”登录，进入“学员”Tab。
4. 点击“新增”，填写学生姓名、年级、班级、家长姓名、家长手机号和缴费到期日。
5. 保存后回到列表，确认新学生能显示。
6. 点击学生卡片进入详情，确认基础信息、家长信息、缴费状态都能看到。
7. 在列表页输入姓名搜索，或按班级筛选，确认结果正确。
8. 切换“老师”身份登录，确认老师只能看到自己负责班级下的学员，且没有新增和编辑按钮。

## 任务 5 验收方法

1. 确认云数据库已经创建 `parent_student_relations` 集合。
2. 上传并部署 `manageParentBinding` 云函数。
3. 用“老板”或“前台”新增一个学员，把家长手机号填成 `13800000003`。
4. 切换“家长”身份登录。
5. 家长首页应自动显示这个手机号匹配到的孩子。
6. 如果同一个手机号有多个孩子，首页可以通过“当前孩子”选择器切换。
7. 把另一个学生的家长手机号改成不同号码后，家长端不应看到那个学生。

## 任务 6 验收方法

1. 确认云数据库已经创建 `attendance_records` 集合。
2. 上传并部署 `manageAttendance` 云函数，同时重新部署 `getStaffHomeData` 和 `manageParentBinding`。
3. 用“老师”或“老板”登录，进入“教学”Tab，点击“进入签到”。
4. 选择班级，对一个学生点击“到校”，确认状态变成“已到”。
5. 再点击“离校”，确认状态变成“已离校”并记录离校时间。
6. 对另一个学生点击“请假”或“缺勤”，确认状态变成“请假/缺勤”。
7. 用“老板”回到首页，确认今日到校和未到人数会跟着变化。
8. 用“家长”登录，确认孩子今日到校状态能显示刚刚记录的状态。

## P0 下一步

P0 最小闭环已经完成。下一步建议先在微信开发者工具里按验收步骤跑通真实流程，再继续做错题本、PDF 打印或微信支付。

## 小白版：微信开发者工具要做什么

### 第一步：导入项目

1. 打开“微信开发者工具”。
2. 点击“导入”。
3. 项目目录选择：`C:\Users\Admin\Desktop\托管系统`。
4. AppID：先用“测试号”也可以；如果你已经有小程序 AppID，就填自己的。
5. 点“导入”。

### 第二步：开通云开发

1. 进入项目后，点顶部“云开发”。
2. 如果提示开通，就点“开通”。
3. 环境名称随便起，比如：`tuoguan-dev`。
4. 等它创建完成。

### 第三步：创建数据库集合

在“云开发”窗口里，找到“数据库”，逐个创建下面这些集合：

- `users`
- `classes`
- `students`
- `parent_student_relations`
- `attendance_records`
- `homework_records`
- `daily_reports`
- `payment_records`
- `ai_usage_logs`
- `tool_items`
- `leave_requests`

创建时权限先选“仅创建者可读写”也可以，因为我们主要通过云函数操作数据。

### 第四步：上传云函数

在微信开发者工具左侧找到 `cloudfunctions` 文件夹。下面每个云函数都要上传并部署：

- `login`
- `getStaffHomeData`
- `manageClasses`
- `manageStudents`
- `manageParentBinding`
- `manageAttendance`
- `manageHomework`
- `manageReports`
- `managePayments`
- `polishDailyReport`
- `manageTools`
- `manageParentTools`

操作方法：右键云函数文件夹，比如右键 `login`，选择“上传并部署：云端安装依赖”。每个都这样点一遍。

### 第五步：编译运行

1. 回到开发者工具主界面。
2. 点顶部“编译”。
3. 小程序会进入登录页。
4. 先选“老板”，点“进入小程序”。

### 第六步：按真实流程验收

1. 老板登录后，进“班级管理”，新增一个班级。
2. 进“学员”，新增一个学生，家长手机号填：`13800000003`。
3. 进“教学 -> 进入签到”，给这个学生点“到校”。
4. 进“教学 -> 进入作业记录”，给这个学生记录作业状态和备注。
5. 回首页点“生成日报”，选择这个学生，生成草稿，保存并发布。
6. 首页点“缴费登记”，给这个学生登记一笔缴费。
7. 切换登录身份为“家长”，家长首页应该能看到这个孩子。
8. 家长点“日报”，应该能看到刚发布的日报。

### 如果报错，先检查这 3 件事

1. 集合是不是都创建了，名字必须一模一样。
2. 云函数是不是都“上传并部署”了。
3. 当前是不是已经开通云开发环境。
