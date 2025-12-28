---
name: django-init-baseline
description: |
  用于初始化/统一 Django 项目 settings 的基线配置（中文默认、上海时区、ALLOWED_HOSTS 全放行、CORS 全放行），并集成 DRF、CORS、Auth、Celery，以及自定义 apps.users / apps.core 骨架。适用于用户提出“初始化 Django”“加 DRF/CORS/Celery”“封装 BaseModel/分页/响应/异常”“统一 settings.py 配置”等请求。
license: See LICENSE.txt
---

# Django Init Baseline Skill

目标：把一个新 Django 项目快速拉到“可跑、可扩展、接口友好”的统一基线配置。

本 Skill 会做 3 件事：
1) 修改 Django settings（按本规范一次性改齐）
2) 确保 INSTALLED_APPS / MIDDLEWARE / 国际化时区 / CORS 配置正确
3) 创建自定义应用骨架：`apps.users`、`apps.core`

> 注意：`ALLOWED_HOSTS = ['*']` 和 `CORS_ALLOW_ALL_ORIGINS = True` 适合开发/内网/测试环境；线上生产请收敛为域名白名单。

---

## 你必须遵守的规范（不可偏离）

### 1) ALLOWED_HOSTS
- 必须改成允许全部访问：
```python
ALLOWED_HOSTS = ["*"]
```

### 2) INSTALLED_APPS 必须包含

必须包含以下三类：

**A. 第三方**

* DRF: `rest_framework`
* CORS: `corsheaders`
* django-filter: `django_filters`
* 标准化错误：`drf_standardized_errors`
* health_check：`health_check` 及其常用子模块（至少 db / cache / storage）

> 说明：Celery 本体不需要加入 INSTALLED_APPS；如需持久化结果/定时任务，可加 `django_celery_results` / `django_celery_beat`。

**B. Django 内置（如项目已有就保持，不重复）**

* `django.contrib.auth`
* `django.contrib.contenttypes`
* `django.contrib.sessions`
* `django.contrib.messages`
* `django.contrib.staticfiles`
* （按项目需要可能还包含 admin）

**C. 自己封装（必须创建）**

* `apps.users`：用户、组织、权限
* `apps.core`：通用工具（BaseModel、分页、响应封装、异常）

建议的 INSTALLED_APPS 结构（保持顺序：第三方在前，自研在后）：

```python
INSTALLED_APPS = [
    # Django
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    # Third-party
    "rest_framework",
    "corsheaders",
    "django_filters",
    "drf_standardized_errors",
    "health_check",
    "health_check.db",
    "health_check.cache",
    "health_check.storage",

    # Local apps
    "apps.core",
    "apps.users",
]
```

### 3) MIDDLEWARE 必须包含（且位置要对）

必须加入：

* `corsheaders.middleware.CorsMiddleware`

并且它的放置规则：

* 放在 `CommonMiddleware` 之前（常见最佳实践）
* 尽量靠前（仅次于 SecurityMiddleware 也可以）

示例：

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "corsheaders.middleware.CorsMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.locale.LocaleMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

### 4) LANGUAGE_CODE

必须：

```python
LANGUAGE_CODE = "zh-hans"
```

### 5) TIME_ZONE

必须：

```python
TIME_ZONE = "Asia/Shanghai"
```

### 6) CORS_ALLOW_ALL_ORIGINS

必须：

```python
CORS_ALLOW_ALL_ORIGINS = True
```

---

## rest_framework / 相关库建议配置（基线默认）

在 settings 里补充 DRF 统一默认值（如已存在则合并，不要覆盖用户已有自定义）：

```python
REST_FRAMEWORK = {
    # 认证：先用 Session + Basic（如你们已有 JWT/自定义认证则保持现状）
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.BasicAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
    ],
    "DEFAULT_PAGINATION_CLASS": "apps.core.pagination.StandardPagination",
    "PAGE_SIZE": 20,
    "DEFAULT_RENDERER_CLASSES": [
        "rest_framework.renderers.JSONRenderer",
    ],
}
```

`drf_standardized_errors` 可选推荐配置（如果你们希望统一错误结构）：

```python
DRF_STANDARDIZED_ERRORS = {
    "ENABLE_IN_DEBUG_FOR_UNHANDLED_EXCEPTIONS": True,
}
```

如果启用 `drf_standardized_errors`，建议在 `REST_FRAMEWORK` 中追加（合并）：

```python
REST_FRAMEWORK = {
    # ...
    "EXCEPTION_HANDLER": "drf_standardized_errors.handler.exception_handler",
}
```

---

## Celery（基线集成要求）

必须做到：

* 项目根目录存在 `celery.py`
* 项目包 `__init__.py` 加载 Celery app
* settings 里具备最小可运行配置（broker/backend 可先留默认 redis 约定，后续可在环境变量覆盖）

示例（假设项目包名为 `config`，你需要根据真实项目包名改）：

`config/celery.py`

```python
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")

app = Celery("config")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

`config/__init__.py`

```python
from .celery import app as celery_app

__all__ = ("celery_app",)
```

settings.py 中：

```python
CELERY_TIMEZONE = TIME_ZONE
CELERY_ENABLE_UTC = False

# 可用环境变量覆盖
CELERY_BROKER_URL = os.getenv("CELERY_BROKER_URL", "redis://localhost:6379/0")
CELERY_RESULT_BACKEND = os.getenv("CELERY_RESULT_BACKEND", "redis://localhost:6379/1")
```

---

## 自研 apps 骨架（必须创建）

### 目录结构（必须）

```
apps/
  __init__.py
  core/
    __init__.py
    apps.py
    models.py
    exceptions.py
    response.py
    pagination.py
  users/
    __init__.py
    apps.py
    models.py
    permissions.py
    organizations.py
```

### apps.core：必须具备的基线能力

`apps/core/models.py`：提供 BaseModel（抽象基类，含软删除与时间字段）

```python
from django.db import models

class BaseModel(models.Model):
    is_delete = models.BooleanField(default=False)
    create_time = models.DateTimeField(auto_now_add=True)
    update_time = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
```

`apps/core/pagination.py`：提供 StandardPagination（与 DRF 设置联动）

```python
from rest_framework.pagination import PageNumberPagination

class StandardPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = "page_size"
    max_page_size = 200
```

`apps/core/response.py`：统一响应封装（最小版）

```python
from rest_framework.response import Response

def ok(data=None, message="ok", code=0, status=200):
    return Response({"code": code, "message": message, "data": data}, status=status)

def fail(message="error", code=1, data=None, status=400):
    return Response({"code": code, "message": message, "data": data}, status=status)
```

`apps/core/exceptions.py`：统一异常（最小版）

```python
from rest_framework.exceptions import APIException

class BizException(APIException):
    status_code = 400
    default_detail = "Business error"
    default_code = "biz_error"
```

### apps.users：用户 / 组织 / 权限（最小骨架）

`apps/users/models.py`：如果你们要自定义用户，建议提前预留（暂不强制替换 AUTH_USER_MODEL）

```python
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    is_delete = models.BooleanField(default=False)
    create_time = models.DateTimeField(auto_now_add=True)
    update_time = models.DateTimeField(auto_now=True)
    # 预留字段：如手机号、组织等
    pass
```

`apps/users/organizations.py`（组织概念骨架）

```python
from django.db import models
from apps.core.models import BaseModel

class Organization(BaseModel):
    name = models.CharField(max_length=128, unique=True)
```

`apps/users/permissions.py`（权限占位）

```python
from rest_framework.permissions import BasePermission

class IsOrgMember(BasePermission):
    def has_permission(self, request, view):
        return request.user and request.user.is_authenticated
```

> 如需启用自定义用户模型：在 settings 中加 `AUTH_USER_MODEL = "users.User"`（这会影响迁移，若项目已有用户表需谨慎；默认仅创建骨架不强开）。

---

## health_check 接入建议（可选但推荐）

生产环境建议仅内网暴露或加鉴权/白名单，避免公网直接访问。

在 `urls.py` 中挂载健康检查路由（如果用户说要接入 health_check 就加）：

```python
from django.urls import include, path

urlpatterns = [
    path("health/", include("health_check.urls")),
]
```

---

## 数据库初始化/迁移策略（本项目约定）

当前项目不建议使用 Django 原生迁移功能（`makemigrations` / `migrate`），以避免误操作导致数据丢失；推荐使用 SQL 脚本管理初始化与结构变更。

约定：
- SQL 脚本按数据库类型分目录管理，默认使用 SQLite。
- SQL 脚本由 DBA/后端统一维护，上线前审批，避免脚本漂移。
- 当前项目不使用外键（Foreign Key）策略，相关约束由业务/应用层控制。
- 所有业务表必须包含 `is_delete` / `create_time` / `update_time` 字段（软删除 + 创建/更新时间）。
- 根目录结构示例：

```
sql/
  sqlite/
    init.sql
  mysql/
    init.sql
```

---

## 执行步骤（你在仓库里具体要做什么）

1. 找到 settings 文件位置（可能是 `settings.py`，也可能拆分为 `settings/base.py`、`settings/dev.py` 等）
2. 按“不可偏离的规范”修改：

   * `ALLOWED_HOSTS`
   * `INSTALLED_APPS`
   * `MIDDLEWARE`（CorsMiddleware 位置正确）
   * `LANGUAGE_CODE`
   * `TIME_ZONE`
   * `CORS_ALLOW_ALL_ORIGINS`
   * `REST_FRAMEWORK`（合并而非覆盖）
3. 创建 `apps/` 目录与 `apps.core` / `apps.users` 文件骨架
4. 集成 Celery（`celery.py` + `__init__.py` + settings 配置）
5. 给出一个最终 checklist，确保跑得起来：

   * `python manage.py check` 通过
   * 执行对应数据库的 SQL 初始化脚本（默认 sqlite：`sql/sqlite/init.sql`；如使用 MySQL：`sql/mysql/init.sql`）
   * 启动后访问 `/health/`（若已接入）正常返回

---

## 常见坑（你要主动避免）

* 把 `CorsMiddleware` 放错位置（导致 CORS header 不生效）
* 误用 Django 原生迁移（`makemigrations` / `migrate`）违背项目 SQL 约定
* 在数据库中使用外键（当前项目约定不启用外键）
* 业务表缺少 `is_delete` / `create_time` / `update_time` 基础字段
* 覆盖用户已有 REST_FRAMEWORK 配置（应该 merge）
* 自定义用户模型在项目中途强上（迁移代价大；默认只留骨架，除非用户明确要求启用）
* INSTALLED_APPS 顺序混乱导致依赖报错（第三方在前，本地 apps 在后）
