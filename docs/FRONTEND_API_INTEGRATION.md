# 前端 JavaScript 对接手册

> 本文档面向前端开发同学，说明如何与后端 Java 接口对接。
> 仅涉及 HTTP 请求/响应层面，不涉及后端代码修改。

---

## 目录

1. [基础约定](#1-基础约定)
2. [登录与 Token 获取](#2-登录与-token-获取)
3. [请求头携带 Token](#3-请求头携带-token)
4. [统一返回结构 R](#4-统一返回结构-r)
5. [分页参数详解](#5-分页参数详解)
6. [列表接口：/list 与 /page 的区别](#6-列表接口list-与-page-的区别)
7. [角色过滤机制（/page 自动注入）](#7-角色过滤机制page-自动注入)
8. [axios 封装示例](#8-axios-封装示例)
9. [完整请求/响应示例](#9-完整请求响应示例)
10. [常见错误码与排查](#10-常见错误码与排查)

---

## 1. 基础约定

| 项目 | 说明 |
|------|------|
| Base URL | 根据部署环境确定，如 `http://localhost:8080` |
| 协议 | 所有接口均为 HTTP（无 HTTPS 强制） |
| 请求方法 | 后端使用 `@RequestMapping`，**GET/POST 均可**，前端按习惯用 GET 查询、POST 提交 |
| Content-Type | 查询类接口用 `application/x-www-form-urlencoded` 或 URL query string；文件上传用 `multipart/form-data` |
| 跨域 | 后端已在拦截器中设置 CORS，允许所有 Origin（开发阶段） |

---

## 2. 登录与 Token 获取

系统有三种角色，对应三个独立的登录端点：

| 角色 | 端点 | 参数 |
|------|------|------|
| 管理员 | `POST /users/login` | `username`, `password` |
| 用户 | `POST /yonghu/login` | `username`, `password` |
| 商家 | `POST /shangjia/login` | `username`, `password` |

> `captcha` 参数虽被接收但后端**不做验证码校验**，前端可不传。

### 登录成功响应

```json
{
  "code": 0,
  "token": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "role": "用户",
  "username": "zhangsan",
  "tableName": "yonghu",
  "userId": 3
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | `number` | `0` 表示成功 |
| `token` | `string` | 32 位随机字符串，**有效期 1 小时** |
| `role` | `string` | `"管理员"` / `"用户"` / `"商家"` |
| `username` | `string` | 登录用户名 |
| `tableName` | `string` | 来源表名：`users` / `yonghu` / `shangjia` |
| `userId` | `number` | 用户在对应表中的 ID |

### 登录失败响应

```json
{
  "code": 500,
  "msg": "用户名或密码不正确"
}
```

### 前端 Token 存储建议

```javascript
// 登录成功后保存
localStorage.setItem('token', res.data.token);
localStorage.setItem('role', res.data.role);
localStorage.setItem('userId', res.data.userId);
```

---

## 3. 请求头携带 Token

**Header 名称为 `Token`**（注意大小写，不是 `Authorization`）。

```
GET /shangpin/page?page=1&limit=10 HTTP/1.1
Token: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

### 哪些接口不需要 Token

以下接口带有 `@IgnoreAuth` 注解，无需传 Token：

- `/yonghu/login`、`/shangjia/login`、`/users/login` — 登录
- `/yonghu/register` — 用户注册
- `/shangpin/list` — 商品前台列表
- `/shangpin/detail/{id}` — 商品前台详情
- `/shangpin/gexingtuijian` — 个性推荐
- `/dictionary/page` — 字典查询
- `/file/upload` — 文件上传

其余所有接口**必须携带 Token**，否则返回：

```json
{
  "code": 401,
  "msg": "请先登录"
}
```

> **注意**：后端返回 401 时 HTTP 状态码仍然是 **200**，前端需要在业务层判断 `code === 401`。

---

## 4. 统一返回结构 R

后端所有接口统一返回 `R` 对象，本质是一个 `HashMap<String, Object>`：

### 成功（通用）

```json
{
  "code": 0,
  "msg": "操作成功",
  "data": { ... }
}
```

### 成功（分页列表）

```json
{
  "code": 0,
  "data": {
    "total": 58,
    "pageSize": 10,
    "totalPage": 6,
    "currPage": 1,
    "list": [ ... ]
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `total` | `number` | 符合条件的总记录数 |
| `pageSize` | `number` | 每页条数（等于传入的 `limit`） |
| `totalPage` | `number` | 总页数 |
| `currPage` | `number` | 当前页码 |
| `list` | `Array` | 当前页的数据数组 |

### 失败

```json
{
  "code": 500,
  "msg": "未知异常，请联系管理员"
}
```

---

## 5. 分页参数详解

### 5.1 标准分页参数

所有列表/分页接口通过 URL query 参数接收以下字段：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `page` | `number` | `1` | 当前页码 |
| `limit` | `number` | `10` | 每页条数 |
| `sort` | `string` | `"id"` | 排序字段名（**数据库列名**，非 JSON 字段名） |
| `order` | `string` | `"desc"` | 排序方向：`asc` 或 `desc` |

示例：

```
GET /shangpin/list?page=2&limit=20&sort=shangpin_new_money&order=asc
```

### 5.2 CommonUtil.checkMap 的默认值注入

后端在调用分页查询前，会经过 `CommonUtil.checkMap(params)` 处理：

1. **清除**值为 `null`、空字符串 `""`、或字符串 `"null"` 的参数
2. **补全**缺失的分页参数（`page`/`limit`/`sort`/`order`）为上述默认值

> 前端可以不传这四个参数，后端会自动补全。但如果传了空值（如 `sort=`），会被清除后再补默认值。

### 5.3 sort 与 sidx 的差异（重要）

后端 `Query` 构造器会从 params 中读取两组排序字段，用途不同：

| 参数 | 去向 | 用途 |
|------|------|------|
| `sort` | MyBatis XML mapper 的 `ORDER BY a.${params.sort} ${params.order}` | **实际控制 SQL 排序** |
| `sidx` | MyBatis-Plus `Page.setOrderByField()` | 框架层排序（在大多数接口中**不生效**） |

**结论：前端排序请传 `sort`，不要传 `sidx`。**

`sort` 的值必须是数据库表中的**列名**（snake_case），例如：

| 列名 | 含义 |
|------|------|
| `id` | 主键 |
| `shangpin_new_money` | 商品价格 |
| `shangpin_clicknum` | 点击量 |
| `shangpin_kucun_number` | 库存 |
| `insert_time` | 发布时间 |

### 5.4 筛选/搜索参数

除分页参数外，还支持以下过滤条件（均为可选）：

| 参数 | 匹配方式 | 说明 |
|------|----------|------|
| `shangpinName` | LIKE 模糊 | 商品名称搜索 |
| `shangpinUuidNumber` | LIKE 模糊 | 商品编号搜索 |
| `shangpinTypes` | 精确匹配 | 商品类型（字典编码） |
| `shangpinNewMoneyStart` | `>=` | 价格下限 |
| `shangpinNewMoneyEnd` | `<=` | 价格上限 |
| `shangpinKucunNumberStart` | `>=` | 库存下限 |
| `shangpinKucunNumberEnd` | `<=` | 库存上限 |
| `shangpinClicknumStart` | `>=` | 点击量下限 |
| `shangpinClicknumEnd` | `<=` | 点击量上限 |
| `insertTimeStart` | `>=`（UNIX 时间戳） | 发布时间起 |
| `insertTimeEnd` | `<=`（UNIX 时间戳） | 发布时间止 |

---

## 6. 列表接口：/list 与 /page 的区别

这两个端点返回的数据结构完全一致，但使用场景不同：

| 对比项 | `/list` | `/page` |
|--------|---------|---------|
| 场景 | 前台展示（用户浏览商品） | 后台管理（管理列表） |
| 需要 Token | **不需要**（`@IgnoreAuth`） | **需要** |
| 角色过滤 | 无 | 有（根据登录角色自动注入，见下文） |
| 软删除过滤 | 无 | 自动注入 `shangpinDeleteStart=1, shangpinDeleteEnd=1` |
| 字典转换 | 有 | 有 |

> **前端建议**：前台商品列表用 `/list`，后台管理面板用 `/page`。

---

## 7. 角色过滤机制（/page 自动注入）

调用 `/page` 接口时，后端根据当前登录用户的 `role` 自动向查询参数中注入过滤条件：

### 商品接口（/shangpin/page）

| 登录角色 | 注入参数 | 效果 |
|----------|----------|------|
| `"用户"` | `yonghuId = {userId}` | 后端 SQL 中实际**未使用**此条件，等同于不过滤 |
| `"商家"` | `shangjiaId = {userId}` | **只查询该商家自己的商品** |
| `"管理员"` | 无注入 | 查询全部商品 |

### 其他实体接口（/yonghu/page、/shangjia/page、/gonggao/page）

同样遵循上述模式：

| 登录角色 | 注入参数 |
|----------|----------|
| `"用户"` | `yonghuId = {userId}` |
| `"商家"` | `shangjiaId = {userId}` |

> **前端无需手动传这些参数**，后端会从 Session 中自动读取。如果前端传了同名参数，也会被后端的注入值**覆盖**。

---

## 8. axios 封装示例

### 8.1 创建 axios 实例

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8080',
  timeout: 15000,
});

// 请求拦截器 -- 自动带 Token
api.interceptors.request.use(config => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers['Token'] = token;   // 注意：Header 名是 "Token"
  }
  return config;
});

// 响应拦截器 -- 统一处理错误
api.interceptors.response.use(
  response => {
    const res = response.data;
    if (res.code === 401) {
      // Token 过期或无效，跳转登录
      localStorage.clear();
      window.location.href = '/login';
      return Promise.reject(new Error(res.msg || '请先登录'));
    }
    if (res.code !== 0) {
      return Promise.reject(new Error(res.msg || '请求失败'));
    }
    return res;
  },
  error => Promise.reject(error)
);

export default api;
```

### 8.2 封装登录

```javascript
/**
 * 用户登录
 * @param {'yonghu' | 'shangjia' | 'users'} role - 登录端点
 * @param {string} username
 * @param {string} password
 */
export function login(role, username, password) {
  const endpoint = role === 'users' ? '/users/login' : `/${role}/login`;
  return api.post(endpoint, null, {
    params: { username, password },
  }).then(res => {
    localStorage.setItem('token', res.token);
    localStorage.setItem('role', res.role);
    localStorage.setItem('userId', res.userId);
    localStorage.setItem('username', res.username);
    return res;
  });
}
```

### 8.3 封装分页请求

```javascript
/**
 * 通用分页查询
 * @param {string} path  - 如 '/shangpin/list' 或 '/shangpin/page'
 * @param {object} query - 分页与筛选参数
 */
export function fetchPage(path, query = {}) {
  return api.get(path, {
    params: {
      page: query.page || 1,
      limit: query.limit || 10,
      sort: query.sort || 'id',
      order: query.order || 'desc',
      ...query,  // 合并其他筛选参数
    },
  });
}
```

---

## 9. 完整请求/响应示例

### 9.1 用户登录

**请求**

```http
POST /yonghu/login?username=zhangsan&password=123456 HTTP/1.1
Content-Type: application/x-www-form-urlencoded
```

**响应**

```json
{
  "code": 0,
  "token": "xK9mP2nQ7rT4wY6uA1dF8gH3jL5oS0vE",
  "role": "用户",
  "username": "张三",
  "tableName": "yonghu",
  "userId": 3
}
```

### 9.2 前台商品列表（/list，无需 Token）

**请求**

```http
GET /shangpin/list?page=1&limit=10&sort=shangpin_new_money&order=asc&shangpinName=手机 HTTP/1.1
```

**响应**

```json
{
  "code": 0,
  "data": {
    "total": 23,
    "pageSize": 10,
    "totalPage": 3,
    "currPage": 1,
    "list": [
      {
        "id": 12,
        "shangjiaId": 2,
        "shangpinName": "小米手机 14",
        "shangpinUuidNumber": "SP20240001",
        "shangpinTypes": "1",
        "shangpinNewMoney": 3999.00,
        "shangpinKucunNumber": 50,
        "shangpinClicknum": 1280,
        "shangpinDelete": 1,
        "insertTime": "2024-03-15 10:30:00",
        "shangjiaName": "小米官方旗舰店",
        "shangjiaPhone": "13800138000",
        "shangpinTypeName": "数码产品"
      },
      {
        "id": 15,
        "shangjiaId": 3,
        "shangpinName": "华为手机 Mate60",
        "shangpinUuidNumber": "SP20240015",
        "shangpinTypes": "1",
        "shangpinNewMoney": 5999.00,
        "shangpinKucunNumber": 30,
        "shangpinClicknum": 2560,
        "shangpinDelete": 1,
        "insertTime": "2024-03-20 14:00:00",
        "shangjiaName": "华为专卖店",
        "shangjiaPhone": "13900139000",
        "shangpinTypeName": "数码产品"
      }
    ]
  }
}
```

### 9.3 后台商品分页（/page，需 Token，商家角色）

**请求**

```http
GET /shangpin/page?page=1&limit=10 HTTP/1.1
Token: xK9mP2nQ7rT4wY6uA1dF8gH3jL5oS0vE
```

> 后端检测到角色为 `"商家"`（userId=2），自动注入 `shangjiaId=2`，只返回该商家的商品。

**响应**

```json
{
  "code": 0,
  "data": {
    "total": 8,
    "pageSize": 10,
    "totalPage": 1,
    "currPage": 1,
    "list": [
      {
        "id": 12,
        "shangjiaId": 2,
        "shangpinName": "小米手机 14",
        "shangpinUuidNumber": "SP20240001",
        "shangpinNewMoney": 3999.00,
        "shangpinKucunNumber": 50,
        "shangpinClicknum": 1280,
        "shangpinDelete": 1,
        "insertTime": "2024-03-15 10:30:00",
        "shangjiaName": "小米官方旗舰店",
        "shangpinTypeName": "数码产品"
      }
    ]
  }
}
```

### 9.4 Token 过期 / 未登录

**请求**

```http
GET /shangpin/page?page=1&limit=10 HTTP/1.1
Token: expired_token_abc123
```

**响应**（HTTP 状态码仍为 200）

```json
{
  "code": 401,
  "msg": "请先登录"
}
```

### 9.5 axios 调用示例代码

```javascript
import api from './api';

// 前台：搜索商品（无需登录）
async function searchProducts(keyword, page = 1) {
  const res = await api.get('/shangpin/list', {
    params: {
      page,
      limit: 20,
      sort: 'shangpin_clicknum',
      order: 'desc',
      shangpinName: keyword,
    },
  });
  console.log('总数:', res.data.total);
  console.log('列表:', res.data.list);
  return res.data;
}

// 后台：商家查看自己的商品（需登录）
async function getMyProducts(page = 1) {
  const res = await api.get('/shangpin/page', {
    params: { page, limit: 10 },
  });
  // 后端自动按 shangjiaId 过滤，前端无需关心
  return res.data;
}

// 后台：管理员查看全部商品
async function getAllProducts(page = 1, sort = 'id', order = 'desc') {
  const res = await api.get('/shangpin/page', {
    params: { page, limit: 10, sort, order },
  });
  return res.data;
}

// 价格区间筛选
async function getByPriceRange(min, max, page = 1) {
  const res = await api.get('/shangpin/list', {
    params: {
      page,
      limit: 10,
      sort: 'shangpin_new_money',
      order: 'asc',
      shangpinNewMoneyStart: min,
      shangpinNewMoneyEnd: max,
    },
  });
  return res.data;
}
```

---

## 10. 常见错误码与排查

| code | 含义 | 前端处理建议 |
|------|------|-------------|
| `0` | 成功 | 正常渲染数据 |
| `401` | 未登录或 Token 过期 | 清除本地存储，跳转登录页 |
| `500` | 服务端错误 | 显示 `msg` 字段内容给用户 |

### 排查清单

| 问题 | 检查项 |
|------|--------|
| 所有请求返回 401 | Token 是否存入 `localStorage`？请求拦截器是否设置了 `headers['Token']`？ |
| 排序不生效 | `sort` 值是否为数据库列名（snake_case），而非 JSON 字段名（camelCase）？ |
| 分页始终返回第 1 页 | 参数名是否为 `page`（非 `pageNum`、`current`）？ |
| 后台列表为空但前台有数据 | `/page` 需要 Token 且有角色过滤，确认登录角色是否正确 |
| 搜索无结果 | 模糊搜索参数名是否正确（如 `shangpinName` 而非 `name`）？ |

---

## 附录：接口速查表

| 接口 | Token | 说明 |
|------|-------|------|
| `POST /yonghu/login` | 不需要 | 用户登录 |
| `POST /shangjia/login` | 不需要 | 商家登录 |
| `POST /users/login` | 不需要 | 管理员登录 |
| `POST /yonghu/register` | 不需要 | 用户注册 |
| `GET /shangpin/list` | 不需要 | 前台商品列表 |
| `GET /shangpin/page` | **需要** | 后台商品分页（含角色过滤） |
| `GET /shangpin/detail/{id}` | 不需要 | 前台商品详情 |
| `GET /shangpin/info/{id}` | **需要** | 后台商品详情 |
| `POST /shangpin/save` | **需要** | 后台新增商品 |
| `POST /shangpin/update` | **需要** | 修改商品 |
| `POST /shangpin/delete` | **需要** | 删除商品（软删除） |
| `GET /dictionary/page` | 不需要 | 字典数据查询 |
| `POST /file/upload` | 不需要 | 文件上传 |
