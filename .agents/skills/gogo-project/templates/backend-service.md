# Backend Service Template

## 服务目标
支撑 {{project_name}} 的核心业务，包括 {{core_features}}。

## 服务边界
{{service_boundaries}}

## 推荐接口能力
- 登录 / 当前用户
- 实体 CRUD
- 列表查询
- 条件筛选
- 权限校验
- 操作日志（如有需要）

## 数据处理原则
- 输入校验
- 权限校验
- 明确错误提示
- 保留关键操作记录

## 默认栈
- Node.js / Next.js API
- Prisma
- PostgreSQL
