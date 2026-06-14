# Frontend API Integration Guide

> 面向纯 JavaScript / axios 前端的对接手册。
> 基于 `AuthorizationInterceptor`、`CommonUtil.checkMap`、`ShangpinController`、`R` 返回结构等后端源码编写。

---

## 1. 统一返回结构 (`R`)

后端所有接口均返回 `R` 对象（继承自 `HashMap<String, Object>`）。

### 成功

```json
{
  "code": 0,
  "data": { ... }
}
```

### 失败

```json
{
  "code": 500,
  "msg": "未知异常，请联系管理员"
}
```

### 未登录 (401)

```json
{
  "code": 401,
  "msg": "请先登录"
}
```

**判断规则：`code === 0` 为成功，其他均为失败。**

---

## 2. 登录与 Token

### 2.1 登录接口

系统有两个角色各自的登录入口：

| 角色 | 端点 | 参数 |
|------|------|------|
| 用户 | `POST /yonghu/login` | `username`, `password`, `captcha` |
| 商家 | `POST /shangjia/login` | `username`, `password`, `captcha` |

> 参数通过 form 表单（`application/x-www-form-urlencoded`）提交，不是 JSON body。
> 密码在后端做 MD5 校验（`MD5Utils.md5(password)`），前端传**明文**即可。

### 2.2 登录成功响应

```json
{
  "code": 0,
  "token": "a1b2c3d4e5f6...（32 位随机字符串）",
  "role": "用户",
  "username": "张三",
  "tableName": "yonghu",
  "userId": 1
}
```

商家登录返回结构相同，`role` 为 `"商家"`，`tableName` 为 `"shangjia"`。

### 2.3 Token 有效期

Token 有效期为 **1 小时**，过期后需重新登录。同一用户再次登录会刷新 Token（旧 Token 立即失效）。

### 2.4 请求头携带 Token

登录成功后，后续所有需要鉴权的请求必须在 HTTP Header 中携带 Token：

```
Token: a1b2c3d4e5f6...
```

**Header Key 是 `Token`（首字母大写），不是 `Authorization`，也不需要 `Bearer` 前缀。**

### 2.5 axios 全局配置示例

```js
import axios from 'axios'

const http = axios.create({
  baseURL: 'http://localhost:8080',    // 后端地址
  timeout: 10000,
  headers: { 'Content-Type': 'application/json' }
})

// 请求拦截器：自动附加 Token
http.interceptors.request.use(config => {
  const token = localStorage.getItem('token')
  if (token) {
    config.headers['Token'] = token
  }
  return config
})

// 响应拦截器：统一处理错误
http.interceptors.response.use(
  response => {
    const res = response.data
    if (res.code === 401) {
      // Token 失效，跳转登录
      localStorage.removeItem('token')
      window.location.href = '/login'
      return Promise.reject(new Error(res.msg))
    }
    if (res.code !== 0) {
      return Promise.reject(new Error(res.msg || '请求失败'))
    }
    return res
  },
  error => Promise.reject(error)
)

export default http
```

### 2.6 登录请求示例

```js
// 登录（注意：form 参数，不是 JSON body）
const params = new URLSearchParams()
params.append('username', 'zhangsan')
params.append('password', '123456')
params.append('captcha', '')

const res = await http.post('/yonghu/login', params)

// 保存 Token 和用户信息
localStorage.setItem('token', res.token)
localStorage.setItem('role', res.role)
localStorage.setItem('userId', res.userId)
```

---

## 3. 分页与排序参数

### 3.1 核心参数

所有列表接口通过 query string 传递分页参数：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `page` | string/number | `"1"` | 当前页码，从 1 开始 |
| `limit` | string/number | `"10"` | 每页条数 |
| `sort` | string | `"id"` | 排序字段名（数据库列名） |
| `order` | string | `"desc"` | 排序方向：`asc` 或 `desc` |

> 以上四个参数由 `CommonUtil.checkMap()` 提供默认值——如果前端不传，后端会自动补全。
> 传空字符串 `""` 或字符串 `"null"` 等同于不传（会被 `checkMap` 清理后补默认值）。

### 3.2 `sort` 与 `JQPageInfo.sidx` 的区别

后端存在两套排序参数入口，前端必须了解差异：

| 维度 | `sort`（Map 参数） | `sidx`（JQPageInfo 参数） |
|------|-------------------|--------------------------|
| 传递方式 | query string 中的 `sort` 键 | query string 中的 `sidx` 键 |
| 默认值 | `"id"`（由 `CommonUtil.checkMap` 补充） | 无默认值 |
| 生效位置 | MyBatis Mapper XML：`ORDER BY a.${params.sort} ${params.order}` | MyBatis-Plus Page 对象：`page.setOrderByField(sidx)` |
| 适用场景 | `/list`、`/page` 等所有 `@RequestParam Map` 接口 | 仅当 Controller 方法签名接收 `JQPageInfo` 对象时 |

**结论：`ShangpinController` 的 `/list` 和 `/page` 均使用 `Map<String, Object>` 接收参数，因此前端排序参数应传 `sort`，不要传 `sidx`。**

MyBatis Mapper XML 中实际执行的 SQL 为：

```sql
ORDER BY a.${params.sort} ${params.order}
-- 例如：ORDER BY a.id desc
```

`sort` 的值必须是数据库表的列名（如 `id`、`insert_time`、`shangpin_clicknum`），不是 Java 驼峰字段名。

---

## 4. `/shangpin/list` — 前端商品列表（免登录）

### 4.1 说明

- **URL**: `GET /shangpin/list`
- **鉴权**: 不需要（标注了 `@IgnoreAuth`），无需携带 Token
- **用途**: 面向所有访客的公开商品列表
- **无角色过滤**: 不注入任何 session 条件，返回全部未删除商品

### 4.2 请求示例

```js
const res = await http.get('/shangpin/list', {
  params: {
    page: 1,
    limit: 8,
    sort: 'id',
    order: 'desc',
    // 可选筛选参数（与 MyBatis XML 中的 <if> 条件对应）
    shangpinName: '手机',          // 模糊搜索商品名称
    shangpinTypes: 1,              // 商品分类（字典值）
  }
})
```

**HTTP 请求:**

```
GET /shangpin/list?page=1&limit=8&sort=id&order=desc&shangpinName=%E6%89%8B%E6%9C%BA HTTP/1.1
```

### 4.3 响应示例

```json
{
  "code": 0,
  "data": {
    "total": 42,
    "pageSize": 8,
    "totalPage": 6,
    "currPage": 1,
    "list": [
      {
        "id": 10,
        "shangjiaId": 3,
        "shangpinName": "二手 iPhone 13",
        "shangpinUuidNumber": "SP20240101001",
        "shangpinPhoto": "upload/shangpin1.jpg",
        "shangpinTypes": 1,
        "shangpinKucunNumber": 5,
        "shangpinOldMoney": 3999.0,
        "shangpinNewMoney": 2500.0,
        "shangpinClicknum": 128,
        "shangpinContent": "九成新，无磕碰...",
        "shangpinDelete": 1,
        "insertTime": "2024-01-15 10:30:00",
        "createTime": "2024-01-15 10:30:00",
        "shangpinValue": "电子产品",
        "shangjiaName": "优品数码店",
        "shangjiaPhone": "13800138000"
      }
    ]
  }
}
```

> `data` 即 `PageUtils` 对象的 JSON 序列化。
> `list` 中每个元素是 `ShangpinView`，包含商品自身字段 + 级联商家字段 + 字典转换后的 `xxxValue` 文本字段。

### 4.4 `data`（PageUtils）字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `total` | number | 总记录数 |
| `pageSize` | number | 每页条数 |
| `totalPage` | number | 总页数 |
| `currPage` | number | 当前页码 |
| `list` | array | 当前页数据列表 |

---

## 5. `/shangpin/page` — 后台商品列表（需登录 + 角色过滤）

### 5.1 说明

- **URL**: `GET /shangpin/page`
- **鉴权**: 需要 Token
- **用途**: 后台管理页面，不同角色看到不同数据

### 5.2 Session 自动注入的角色过滤

`/page` 的核心区别在于：后端根据当前登录用户的角色，**自动向查询参数中注入过滤条件**，前端无法绕过。

| 登录角色 | 自动注入参数 | 效果 |
|----------|-------------|------|
| `用户` | `yonghuId = session.userId` | 只能看到自己发布的商品 |
| `商家` | `shangjiaId = session.userId` | 只能看到自己店铺的商品 |
| 管理员 | 无注入 | 看到全部商品 |

此外，`/page` 始终注入 `shangpinDeleteStart=1, shangpinDeleteEnd=1`，即只返回未被软删除的商品。

### 5.3 请求示例

```js
// 前端不需要传 yonghuId / shangjiaId，后端自动从 session 注入
const res = await http.get('/shangpin/page', {
  params: {
    page: 1,
    limit: 10,
    sort: 'id',
    order: 'desc',
    shangpinName: '笔记本'    // 可选筛选
  }
})
```

**HTTP 请求:**

```
GET /shangpin/page?page=1&limit=10&sort=id&order=desc&shangpinName=%E7%AC%94%E8%AE%B0%E6%9C%AC HTTP/1.1
Token: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

### 5.4 响应示例

响应结构与 `/list` 完全一致：

```json
{
  "code": 0,
  "data": {
    "total": 5,
    "pageSize": 10,
    "totalPage": 1,
    "currPage": 1,
    "list": [
      {
        "id": 7,
        "shangjiaId": 3,
        "shangpinName": "ThinkPad X1 Carbon",
        "shangpinUuidNumber": "SP20240201003",
        "shangpinPhoto": "upload/shangpin7.jpg",
        "shangpinTypes": 1,
        "shangpinKucunNumber": 2,
        "shangpinOldMoney": 8999.0,
        "shangpinNewMoney": 4500.0,
        "shangpinClicknum": 56,
        "shangpinContent": "2023 款，轻微使用痕迹...",
        "shangpinDelete": 1,
        "insertTime": "2024-02-01 14:20:00",
        "createTime": "2024-02-01 14:20:00",
        "shangpinValue": "电子产品",
        "shangjiaName": "优品数码店",
        "shangjiaPhone": "13800138000"
      }
    ]
  }
}
```

---

## 6. `/list` 与 `/page` 对比

| 维度 | `/shangpin/list` | `/shangpin/page` |
|------|-----------------|-----------------|
| 注解 | `@IgnoreAuth` | 无（需鉴权） |
| Token | 不需要 | **必须携带** |
| 角色过滤 | 无 | 按角色自动注入 userId |
| 软删除过滤 | 无（需前端自行加条件） | 自动限制 `shangpinDelete = 1` |
| 典型场景 | 首页商品展示、搜索 | 后台管理列表 |

---

## 7. 免鉴权接口白名单

以下接口无需 Token 即可访问（`@IgnoreAuth` 或拦截器硬编码放行）：

| 路径 | 说明 | 放行方式 |
|------|------|---------|
| `/yonghu/login` | 用户登录 | `@IgnoreAuth` |
| `/shangjia/login` | 商家登录 | `@IgnoreAuth` |
| `/yonghu/register` | 用户注册 | 拦截器硬编码放行 |
| `/shangpin/list` | 前端商品列表 | `@IgnoreAuth` |
| `/shangpin/detail/{id}` | 前端商品详情 | `@IgnoreAuth` |
| `/shangpin/gexingtuijian` | 个性推荐 | `@IgnoreAuth` |
| `/dictionary/page` | 字典数据 | 拦截器硬编码放行 |
| `/file/upload` | 文件上传 | 拦截器硬编码放行 |

---

## 8. 完整 axios 使用示例

### 8.1 登录

```js
async function login(username, password) {
  const params = new URLSearchParams()
  params.append('username', username)
  params.append('password', password)
  params.append('captcha', '')

  const res = await http.post('/yonghu/login', params)
  // res = { code: 0, token: "abc123...", role: "用户", username: "张三", tableName: "yonghu", userId: 1 }

  localStorage.setItem('token', res.token)
  localStorage.setItem('role', res.role)
  localStorage.setItem('userId', res.userId)
  return res
}
```

### 8.2 获取公开商品列表

```js
async function getProductList(page = 1, limit = 10, filters = {}) {
  const res = await http.get('/shangpin/list', {
    params: { page, limit, sort: 'id', order: 'desc', ...filters }
  })
  // res = { code: 0, data: { total, pageSize, totalPage, currPage, list: [...] } }
  return res.data
}

// 调用
const data = await getProductList(1, 8, { shangpinName: '手机' })
console.log(`共 ${data.total} 条，当前第 ${data.currPage} 页`)
data.list.forEach(item => {
  console.log(item.shangpinName, item.shangpinNewMoney)
})
```

### 8.3 获取后台管理列表（带角色过滤）

```js
async function getProductPage(page = 1, limit = 10) {
  // Token 由请求拦截器自动附加
  // yonghuId / shangjiaId 由后端根据 session 自动注入，前端不需要传
  const res = await http.get('/shangpin/page', {
    params: { page, limit, sort: 'id', order: 'desc' }
  })
  return res.data
}
```

### 8.4 获取商品详情

```js
async function getProductDetail(id) {
  const res = await http.get(`/shangpin/detail/${id}`)
  // res = { code: 0, data: { id, shangpinName, ..., shangjiaName, ... } }
  return res.data
}
```

### 8.5 新增商品（前端入口）

```js
async function addProduct(product) {
  // POST JSON body
  const res = await http.post('/shangpin/add', {
    shangjiaId: 3,
    shangpinName: '二手 iPad Pro',
    shangpinUuidNumber: 'SP20240301010',
    shangpinPhoto: 'upload/ipad.jpg',
    shangpinTypes: 1,
    shangpinKucunNumber: 1,
    shangpinOldMoney: 6999,
    shangpinNewMoney: 4200,
    shangpinContent: '2023 款 M2 芯片...'
  })
  // 成功: { code: 0 }
  // 重复: { code: 511, msg: "表中有相同数据" }
  return res
}
```

---

## 9. 常见注意事项

1. **Header Key 大小写**：必须是 `Token`，不是 `token` 或 `Authorization`。
2. **排序字段用数据库列名**：`sort` 的值直接拼入 SQL（已做 SQL 注入过滤），需使用下划线格式如 `insert_time`，不是驼峰 `insertTime`。
3. **不要传 `sidx`**：`/list` 和 `/page` 使用 `Map` 接收参数，排序走 MyBatis XML 中的 `params.sort`。`sidx` 仅在 `JQPageInfo` 场景下有效（当前商品接口不涉及）。
4. **空值参数会被清理**：`CommonUtil.checkMap` 会删除值为 `null`、`""`、`"null"` 的参数，因此不必担心传入空筛选条件。
5. **`/page` 不需要手动传角色 ID**：后端从 session 中读取当前登录用户的角色和 ID，自动注入查询条件。前端强行传 `yonghuId` 等参数不会覆盖后端注入的值（后端 `params.put` 会覆盖前端传入的同名参数）。
6. **CORS 已处理**：拦截器中设置了 `Access-Control-Allow-Origin` 响应头，支持跨域请求，前端 axios 无需额外 CORS 配置。
7. **Token 过期**：过期后任何需鉴权接口返回 `{ "code": 401, "msg": "请先登录" }`，前端应捕获并跳转登录页。
