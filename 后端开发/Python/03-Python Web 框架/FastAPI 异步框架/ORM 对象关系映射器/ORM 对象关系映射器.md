# ORM 对象关系映射器

​	**ORM（Object-Relational-Mapping，对象关系映射器）**是可以在面向对象编程语言（如 Python, Java, JavaScript 等）与数据库（如 PostgreSQL, MySQL, SQLite 等）之间建立一座 **“沟通桥梁”** 的技术，允许**以面向对象编程的方式去操作数据库**。

## 核心映射关系

​	在没有 ORM 之前，后端程序员必须手写复杂的 SQL 语句来与数据库交互；有了 ORM 之后，数据库里的**表**变成了 Python 中的**类（Class）**，表里的**一条记录**变成了类的**实例对象（Object）**。

| **关系型数据库 (Database)** | **面向对象编程 (Code)**         | **概念解释**                               |
| --------------------------- | ------------------------------- | ------------------------------------------ |
| **表 (Table)**              | **类 (Class)**                  | 数据库里的一张表，对应代码里的一个模型类   |
| **行 (Row / Record)**       | **实例对象 (Instance/Object)**  | 表里的某一行具体数据，就是这个类的一个实例 |
| **列 (Column / Field)**     | **属性 (Attribute / Property)** | 表里的字段，对应对象上的属性               |

### 代码对比：有无 ORM 的区别

假设要在数据库的 `User` 表里插入一条新数据。

#### 不使用 ORM（使用原生 SQL）

需要连接数据库，并手动拼接 SQL 字符串：

```python
# 必须熟悉 SQL 语法
sql = "INSERT INTO users (username, email) VALUES (%s, %s)"
cursor.execute(sql, ("alex", "alex@example.com"))
db.commit()
```

#### 使用 ORM

以 Python 的 SQLAlchemy 为例，只需要像操作普通 Python 对象一样：

```python
# 完全是纯粹的面向对象代码
new_user = User(username="alex", email="alex@example.com")
session.add(new_user)
session.commit()
```

ORM 会在底层**自动**把这段 Python 代码**转换成对应的 `INSERT INTO...` SQL 语句并执行**。

## 优缺点

### 优点 👍

- **提高开发效率**：不需要写大量繁琐、重复的 SQL 语句，代码更加整洁、易读
- **数据库无关性（可移植性）**：ORM 屏蔽了底层数据库的差异，默认兼容支持各种数据库（PostgreSQL、MySQL、SQLite...）。如果原本用的是 PostgreSQL，想换成 MySQL，通常只需要修改一下连接字符串，ORM 会自动调整生成的 SQL 方言，不需要重写业务逻辑
- **安全性更高**：绝大多数 ORM 默认都会进行参数化查询，能够自动防御 **SQL 注入攻击**
- **更好维护**：数据库表结构和代码中的类绑定在一起，修改字段时在代码里一目了然

### 缺点 👎

- **性能损耗**：因为 ORM 需要把 Python 对象“翻译”成 SQL，再把 SQL 执行结果“翻译”回 Python 对象（这个过程叫序列化与反序列化），会有一定的性能开销
- **复杂查询捉襟见肘**：面对极其复杂的报表查询、多表连查或深度优化时，ORM 生成的 SQL 可能不是最优的，这时候依然需要手写原生 SQL
- **学习成本**：除了学习数据库本身，还需要学习特定 ORM 框架的 API 和内部机制（例如惰性加载、预加载等）

## 🛠️ Python 生态中常见的 ORM 框架

在 Python 领域，通常会遇到以下几大 ORM 框架：

- **Django ORM**：绑定在 Django 框架中，功能极其强大且开箱即用，属于“全家桶”类型的 ORM
- **Tortoise-ORM**
- **SQLAlchemy**：Python 社区最老牌、最强大的独立 ORM，灵活性极高，但学习曲线相对陡峭
- **PeeWee**：一个非常轻量级的 ORM，适合小型项目
- **SQLModel**（推荐）：新时代的产物（FastAPI 作者开发），它**基于 SQLAlchemy** 打造，同时**融合了 Pydantic**，**既有 SQLAlchemy 的强大，又有现代 Python 类型提示的优雅**，非常适合新项目