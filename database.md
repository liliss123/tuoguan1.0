# 云数据库集合说明

## users

任务 2 已经接入 `users` 集合。首次在登录页选择演示身份并登录时，`login` 云函数会按当前微信 `openid` 自动创建一条测试用户记录。

字段：

- `_id`
- `tenant_id`
- `openid`
- `name`
- `phone`
- `user_type`：`staff` / `parent`
- `role`：`owner` / `principal` / `finance` / `receptionist` / `teacher` / `assistant` / `parent`
- `campus_ids`
- `class_ids`
- `status`：`active` / `disabled`
- `is_demo`：开发期测试账号标记
- `created_at`
- `updated_at`

## 权限读取方式

- 登录页调用 `login` 云函数获取真实 `openid`。
- `login` 云函数从 `users` 集合读取或创建用户。
- 员工首页调用 `getStaffHomeData` 云函数。
- `getStaffHomeData` 会再次用当前 `openid` 查询 `users`，确认账号存在、状态为 `active`、并且 `user_type` 是 `staff` 后，才返回菜单和看板数据。

这样前端页面展示和后端接口都会经过角色判断，后续做学员、班级、签到接口时也按这个方式继续检查 `tenant_id` 和角色权限。

## classes

任务 3 已经接入 `classes` 集合。班级列表、新增、编辑都通过 `manageClasses` 云函数完成。

字段：

- `_id`
- `tenant_id`
- `campus_id`
- `campus_name`
- `name`
- `grade`
- `teacher_ids`
- `status`：`active` / `disabled`
- `created_at`
- `updated_at`

权限：

- `owner`、`principal`、`receptionist` 可以新增和编辑班级。
- `teacher` 只能查看自己 `class_ids` 范围内的班级。
- 所有查询都会按当前用户的 `tenant_id` 过滤。

## students

任务 4 已经接入 `students` 集合。学员列表、详情、新增、编辑都通过 `manageStudents` 云函数完成。

字段：

- `_id`
- `tenant_id`
- `campus_id`
- `class_id`
- `name`
- `gender`：`male` / `female` / `unknown`
- `grade`
- `parent_name`
- `parent_phone`
- `payment_expire_date`
- `status`：`active` / `paused` / `refunded` / `graduated`
- `remark`
- `created_at`
- `updated_at`

权限：

- `owner`、`principal`、`receptionist` 可以新增和编辑学员。
- `teacher` 只能查看自己负责班级下的学员。
- 所有查询都会按当前用户的 `tenant_id` 过滤。

## parent_student_relations

任务 5 已经接入 `parent_student_relations` 集合。家长登录后，`manageParentBinding` 云函数会用当前家长账号的手机号匹配 `students.parent_phone`，并自动建立绑定关系。

字段：

- `_id`
- `tenant_id`
- `parent_user_id`
- `student_id`
- `relation`：`father` / `mother` / `grandparent` / `other`
- `is_primary`
- `created_at`

权限：

- 家长端只读取当前 `openid` 对应家长账号的绑定关系。
- 家长只能看到 `parent_student_relations.parent_user_id` 等于自己的学生。
- 匹配和绑定都在云函数中完成，前端不直接决定可见学生范围。

## attendance_records

任务 6 已经接入 `attendance_records` 集合。老师、助教、前台、老板和校长可以按权限记录学生今日到校、离校、请假/缺勤。

字段：

- `_id`
- `tenant_id`
- `campus_id`
- `class_id`
- `student_id`
- `date`
- `status`：`not_arrived` / `arrived` / `left` / `absent`
- `arrive_time`
- `arrive_time_text`
- `leave_time`
- `leave_time_text`
- `photo_file_id`
- `operator_user_id`
- `created_at`
- `updated_at`

权限：

- 老板、校长、前台可以操作机构内所有班级学生。
- 老师、助教只能操作自己负责班级下的学生。
- 家长端只能读取自己已绑定孩子的今日签到状态。

## homework_records

任务 7 已经接入 `homework_records` 集合。老师可以按班级和日期记录作业状态、科目、备注和图片。

字段：`tenant_id`、`campus_id`、`class_id`、`student_id`、`date`、`status`、`subject`、`description`、`image_file_ids`、`teacher_comment`、`operator_user_id`、`created_at`、`updated_at`。

## daily_reports

任务 8、9 已经接入 `daily_reports` 集合。老师可生成草稿、编辑、发布；家长只能查看已绑定孩子的已发布日报。

字段：`tenant_id`、`campus_id`、`class_id`、`student_id`、`date`、`attendance_summary`、`homework_summary`、`performance`、`weak_points`、`teacher_comment`、`ai_polished_comment`、`final_content`、`status`、`published_at`、`publisher_user_id`、`created_at`、`updated_at`。

## payment_records

任务 10 已经接入 `payment_records` 集合。P0 只做人工登记，登记后会同步更新学生的 `payment_expire_date`。

字段：`tenant_id`、`campus_id`、`student_id`、`amount`、`pay_date`、`service_start_date`、`service_end_date`、`pay_method`、`remark`、`operator_user_id`、`created_at`。

## ai_usage_logs

任务 12 已经接入 `ai_usage_logs` 集合。当前 `polishDailyReport` 云函数先使用本地兜底润色，保证没有 AI Key 时也能跑通；后续可替换为真实大模型 API。

## tool_items

首页工具栏和教学页轻量功能已经接入 `tool_items` 集合。职位管理直接读取内置角色权限，员工管理直接读取和修改 `users` 集合；积分规则、排课消课、反馈模板、家长端设置、电子合同、校区食谱、学员积分、托管商学院、错题本、举一反三、学情报告等配置记录都通过 `manageTools` 云函数保存到这里。

字段：

- `_id`
- `tenant_id`
- `module`：功能模块，例如 `pointsRule`、`schedule`、`wrongBook`
- `title`
- `content`
- `status`：`active` / `disabled`
- `operator_user_id`
- `created_at`
- `updated_at`

权限：

- 老板、校长可以新增、启用、停用配置，也可以修改员工角色和启停员工账号。
- 其他员工可以查看配置和职位权限，但不能修改。
- 所有数据都会按当前员工的 `tenant_id` 过滤。

## leave_requests

家长端请假功能已经接入 `leave_requests` 集合。家长在“请假”页面提交日期和原因后，记录会保存到云数据库，后续可继续做员工端审批列表。

字段：

- `_id`
- `tenant_id`
- `campus_id`
- `class_id`
- `student_id`
- `parent_user_id`
- `leave_date`
- `reason`
- `status`：`pending` / `approved` / `rejected`
- `created_at`
- `updated_at`

权限：

- 家长只能给自己已绑定的孩子提交和查看请假记录。
- 数据按当前家长账号和 `tenant_id` 过滤。
