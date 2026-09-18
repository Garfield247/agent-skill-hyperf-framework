# Hyperf Framework Mastery Skill

> PHP 8.1+ 与 Hyperf 3.1 协程微服务架构通用开发与工程规范技能。

## 🌟 核心规范能力

1. **四层分层架构标准**：
   - `Controller → DTO → Service → Repository` 严密分工与防跨层
   - PHP 8 原生 Attribute 注解注册，杜绝与 `routes.php` 冲突
   - 构造器类型注入优先于属性注入
   - HTTP 路由与传参约定 (禁止 URL Path 传业务参数，GET 统一 Query，写请求统一 Body)
2. **Swoole 协程常驻内存安全黄金红线**：
   - 严禁在共享单例属性中保存请求级上下文，强制使用 `Hyperf\Context\Context` 隔离
   - 严禁使用传统全局超全局变量 (`$_GET`, `$_POST`, `$_SESSION`)
   - 异步派生子协程强制自包含 `try-catch (\Throwable $e)` 防止击垮 Worker 进程
3. **数据访问与性能规范**：
   - 杜绝循环内 SQL/Redis 批量查询 (N+1 绝对红线)，使用 `whereIn` 内存聚合
   - 安全的深层数组与对象属性访问 (`data_get` / `data_set`)
   - 事务边界归属 Service (`Db::transaction`)，大事务分块提交 (`chunkById`)
   - Redis 禁止阻塞式 `KEYS *`，统一游标 `SCAN`
4. **异步队列与多实例 Crontab 防护**：
   - 消费端至少一次投递与基于业务唯一 ID 的幂等防重
   - 明确的重试上限与指数退避机制
   - 多实例部署下，Crontab 定时任务强制依赖 Redis 分布式互斥锁防重
5. **PHP 8.1+ 现代化地道风格**：
   - 强制 `declare(strict_types=1);`
   - 强类型参数与返回值，杜绝长距离无约束裸关联数组

## 📦 安装与配置

本技能遵循 Antigravity IDE、Claude Desktop、Cursor Rules 等现代 Multi-Agent 标准体系。
