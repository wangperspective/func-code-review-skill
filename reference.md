# 代码审查技能参考文档

## 审查检查项详解

### 1. 功能逻辑检查 (Logic Checks)

#### 1.1 空值检查
- 检测未验证的空值访问
- 可选链操作符使用建议
- 默认值处理

```typescript
// ❌ 问题代码
const name = user.profile.name;

// ✅ 建议修复
const name = user?.profile?.name ?? 'Unknown';
```

#### 1.2 异步处理
- Promise 错误捕获
- async/await 错误处理
- 竞态条件检测

```typescript
// ❌ 问题代码
async function fetchData() {
    const data = await api.get(); // 无错误处理
    return data;
}

// ✅ 建议修复
async function fetchData() {
    try {
        const data = await api.get();
        return data;
    } catch (error) {
        logger.error('Fetch failed:', error);
        throw error;
    }
}
```

#### 1.3 边界条件
- 数组边界
- 数值范围验证
- 字符串长度检查

### 2. 安全检查 (Security Checks)

#### 2.1 SQL 注入
```javascript
// ❌ 危险
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ 安全
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [userId]);
```

#### 2.2 XSS 防护
```javascript
// ❌ 危险
div.innerHTML = userInput;

// ✅ 安全
div.textContent = userInput;
// 或使用 DOMPurify.sanitize(userInput)
```

#### 2.3 敏感信息检测
- 硬编码的 API 密钥
- 硬编码的密码
- 暴露的 Token

### 3. 性能检查 (Performance Checks)

#### 3.1 时间复杂度
```javascript
// ❌ O(n²) - 嵌套循环
for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length; j++) {
        // ...
    }
}

// ✅ O(n) - 使用 Map
const map = new Map(arr.map(item => [item.id, item]));
```

#### 3.2 不必要的重渲染
```jsx
// ❌ 每次渲染都创建新对象
<Component style={{ color: 'red' }} />

// ✅ 提取到外部
const headerStyle = { color: 'red' };
<Component style={headerStyle} />
```

### 4. 代码质量检查 (Quality Checks)

#### 4.1 命名规范
```javascript
// ❌ 不好的命名
const a = 1;
const temp = getUser();

// ✅ 好的命名
const maxRetryCount = 1;
const currentUser = getUser();
```

#### 4.2 函数复杂度
- 圈复杂度超过 10 建议拆分
- 函数长度超过 50 行建议拆分

### 5. 框架特定检查

#### 5.1 Vue.js
```vue
<!-- ❌ 问题：v-for 缺少 key -->
<div v-for="item in items">{{ item.name }}</div>

<!-- ✅ 正确：使用唯一 key -->
<div v-for="item in items" :key="item.id">{{ item.name }}</div>
```

#### 5.2 React
```jsx
// ❌ 问题：缺少依赖项
useEffect(() => {
    fetchData(userId);
}, []); // 缺少 userId

// ✅ 正确：包含所有依赖
useEffect(() => {
    fetchData(userId);
}, [userId]);
```

#### 5.3 TypeScript
```typescript
// ❌ 问题：使用 any
function processData(data: any) { }

// ✅ 正确：定义类型
interface UserData {
    id: string;
    name: string;
}
function processData(data: UserData) { }
```

## 常见问题模式

### 问题模式 1: 未处理的 Promise
```typescript
// 问题
fetch('/api/data').then(res => res.json());

// 建议
fetch('/api/data')
    .then(res => res.json())
    .catch(err => console.error(err));
```

### 问题模式 2: 资源未释放
```javascript
// 问题
fs.readFile('file.txt', (err, data) => {
    // 使用 data
});

// 问题场景：流未关闭
const stream = fs.createReadStream('file.txt');
// 忘记 stream.destroy()
```

### 问题模式 3: 内存泄漏
```javascript
// 问题：未清理的事件监听器
componentDidMount() {
    window.addEventListener('resize', this.handleResize);
}
// 缺少 componentWillUnmount 中的移除
```

## 审查报告示例

详见 `templates/report-template.md`

## 扩展检查规则

可以通过配置文件添加自定义检查规则：

```json
{
  "customRules": [
    {
      "name": "no-console-log",
      "pattern": "console\\.log\\(",
      "message": "生产代码不应包含 console.log",
      "severity": "warning"
    },
    {
      "name": "require-jsdoc",
      "pattern": "^function [a-zA-Z]+\\(",
      "message": "函数应该有 JSDoc 注释",
      "severity": "info"
    }
  ]
}
```
