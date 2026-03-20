# API Test Generator Skill

自动生成 REST API 测试用例的强大工具，支持 OpenAPI/Swagger 规范。

## 功能

- 📋 从 OpenAPI/Swagger 生成测试用例
- 🔍 自动检测所有端点和参数
- ✅ 生成完整的测试脚本（Python/JavaScript）
- 📊 生成测试覆盖率报告
- 🔄 支持参数化测试
- 🎯 自动验证响应格式

## 安装

```bash
# 通过 ClawHub 安装
clawdhub install api-test-generator

# 或直接使用
python3 api_test_generator.py
```

## 使用方法

### 1. 从 OpenAPI 规范生成测试

```bash
# 基本用法
./api_test_generator.py generate -s swagger.json -o tests/

# 指定测试框架
./api_test_generator.py generate -s swagger.json -o tests/ -f pytest

# 生成 JavaScript 测试
./api_test_generator.py generate -s openapi.yaml -o tests/ -f mocha
```

### 2. 生成测试覆盖报告

```bash
# 生成覆盖率报告
./api_test_generator.py coverage -t tests/ -r coverage-report/

# 查看覆盖率
./api_test_generator.py coverage -t tests/ --format html
```

### 3. 参数化测试

```bash
# 生成参数化测试
./api_test_generator.py generate -s swagger.json -o tests/ --parameterize

# 生成边界值测试
./api_test_generator.py generate -s swagger.json -o tests/ --boundary-values
```

### 4. 验证 API

```bash
# 验证所有端点
./api_test_generator.py validate -s swagger.json

# 验证特定端点
./api_test_generator.py validate -s swagger.json -e /api/users/1
```

## 输出示例

### Python (pytest) 测试

```python
import pytest
import requests

BASE_URL = "http://api.example.com"

def test_get_user():
    """测试 GET /api/users/{id}"""
    response = requests.get(f"{BASE_URL}/api/users/1")
    
    assert response.status_code == 200
    assert "name" in response.json()
    assert "email" in response.json()

def test_create_user():
    """测试 POST /api/users"""
    payload = {
        "name": "John Doe",
        "email": "john@example.com"
    }
    
    response = requests.post(
        f"{BASE_URL}/api/users",
        json=payload,
        headers={"Content-Type": "application/json"}
    )
    
    assert response.status_code == 201
    assert response.json()["name"] == "John Doe"

def test_update_user():
    """测试 PUT /api/users/{id}"""
    payload = {
        "name": "Jane Doe"
    }
    
    response = requests.put(
        f"{BASE_URL}/api/users/1",
        json=payload
    )
    
    assert response.status_code == 200
    assert response.json()["name"] == "Jane Doe"

def test_delete_user():
    """测试 DELETE /api/users/{id}"""
    response = requests.delete(f"{BASE_URL}/api/users/1")
    
    assert response.status_code == 204

def test_search_users():
    """测试 GET /api/users?name=John"""
    response = requests.get(
        f"{BASE_URL}/api/users",
        params={"name": "John"}
    )
    
    assert response.status_code == 200
    assert len(response.json()) > 0
```

### JavaScript (Mocha) 测试

```javascript
const request = require('supertest');
const app = require('../app');

describe('User API', () => {
  describe('GET /api/users/:id', () => {
    it('should return user by ID', async () => {
      const response = await request(app)
        .get('/api/users/1')
        .expect(200);

      expect(response.body).toHaveProperty('name');
      expect(response.body).toHaveProperty('email');
    });
  });

  describe('POST /api/users', () => {
    it('should create a new user', async () => {
      const userData = {
        name: 'John Doe',
        email: 'john@example.com'
      };

      const response = await request(app)
        .post('/api/users')
        .send(userData)
        .expect(201);

      expect(response.body.name).toBe('John Doe');
    });
  });
});
```

## OpenAPI/Swagger 规范示例

```yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0
paths:
  /api/users:
    get:
      summary: 获取所有用户
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 10
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    name:
                      type: string
    post:
      summary: 创建用户
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
      responses:
        '201':
          description: 成功创建

  /api/users/{id}:
    get:
      summary: 获取单个用户
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 成功
```

## 支持的测试框架

- ✅ **pytest** (Python) - 推荐
- ✅ **unittest** (Python)
- ✅ **mocha/chai** (JavaScript)
- ✅ **jest** (JavaScript)
- ✅ **cypress** (E2E)
- ✅ **playwright** (E2E)

## 高级功能

### 1. 响应验证

自动验证响应格式：
- 状态码
- 响应体结构
- 数据类型
- 必填字段

### 2. 错误处理

自动生成错误场景测试：
- 404 Not Found
- 400 Bad Request
- 500 Internal Server Error
- 验证错误消息

### 3. 性能测试

```bash
# 生成性能测试
./api_test_generator.py generate -s swagger.json -o tests/ --performance

# 查看性能指标
./api_test_generator.py performance -t tests/
```

### 4. 集成 CI/CD

```bash
# 生成 GitHub Actions 工作流
./api_test_generator.py ci -s swagger.json -o .github/workflows/

# 生成 Jenkins Pipeline
./api_test_generator.py jenkins -s swagger.json -o jenkins/
```

## 输出结构

```
tests/
├── conftest.py                # pytest 配置
├── fixtures/                   # 测试数据
│   ├── users.json
│   └── products.json
├── test_api/
│   ├── test_users.py          # 用户端点测试
│   ├── test_products.py       # 产品端点测试
│   └── test_auth.py           # 认证端点测试
├── test_e2e/
│   └── test_flow.py           # E2E 测试
└── utils/
    ├── api_client.py          # API 客户端
    └── validators.py          # 验证器
```

## 依赖

- `openapi-spec-validator` - OpenAPI 规范验证
- `pytest` 或 `mocha` - 测试框架
- `jsonschema` - JSON Schema 验证
- `requests` 或 `axios` - HTTP 客户端

**安装依赖**:
```bash
# Python 依赖
pip3 install openapi-spec-validator pytest jsonschema requests

# JavaScript 依赖
npm install openapi-spec-validator mocha chai axios
```

## 限制

- ⚠️ **仅支持 REST API** - 不支持 GraphQL
- ⚠️ **需要完整的 OpenAPI 规范** - 部分规范可能不兼容
- ⚠️ **不支持自定义响应** - 使用默认验证规则
- ⚠️ **不支持第三方服务** - 仅测试本地 API

## 性能

- **生成速度**: ~1MB/秒（OpenAPI 规范）
- **测试执行速度**: 取决于测试框架
- **内存占用**: ~50 MB

## 许可证

MIT License

## 支持

- 问题反馈: https://github.com/yourusername/api-test-generator/issues
- 文档: https://docs.example.com/api-test-generator
- 邮件: support@example.com

## 更新日志

### v1.0.0 (2026-03-20)
- ✨ 初始版本发布
- ✅ 从 OpenAPI 生成测试
- ✅ 支持多种测试框架
- ✅ 自动参数化测试
- ✅ 响应验证
- ✅ 覆盖率报告

---

**现在就开始自动生成 API 测试吧！** 🚀
