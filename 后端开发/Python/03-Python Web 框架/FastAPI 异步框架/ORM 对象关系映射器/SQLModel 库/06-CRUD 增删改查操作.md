# 基于 ORM 模型的数据操作

核心要点：Pydantic 模型负责**数据校验**，SQLAlchemy ORM 模型负责**状态追踪**，而 SQLModel 把这两者**缝合**在了一起。

## ORM 对象模型的 “缝合” 机制

核心前提：Pydantic 和 SQLAlchemy 本质上是两种完全不同、甚至在设计哲学上相互冲突的库。

- **Pydantic 的哲学：** 它是**无状态的（Stateless）**。它是一个“数据容器”，只关心数据进来的那一刻合不合法（校验），以及出去的时候长什么样（序列化）。一旦校验通过，它就是一个普通的 Python 字典包装物，你改了里面的值，除了内存里的数字变了，不会触发任何外部连锁反应。
- **SQLAlchemy 的哲学：** 它是**有状态的（Stateful）**。它是一个“活的追踪器”。你修改了对象的任何一个属性，它都必须立刻感知到，并在后台的小本本上记下来，以便后续同步给数据库。

而 SQLModel 通过采用 元编程（Metaclass），精妙的将截然不同的两个模型对象融合在了一起，使得同一套 Pydantic 模型既能处理数据验证、又能实现状态追踪。

### `SQLModel` 的继承架构（元编程）

当定义了一个 SQLModel 时：

```python
from sqlmodel import Field, SQLModel

class Hero(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    name: str
    secret_name: str
    age: int | None = None
```

当写下 `class Hero(SQLModel, table=True)` 时，SQLModel 在幕后主要做了这 2 件事：

1. **继承自 `SQLModel`，构建 Pydantic 模型**：

   ```
   BaseModel（Pydantic） >> SQLModel >> Hero
   ```

   ​	`SQLModel` 本身继承自 Pydantic 的 `BaseModel`。所以它天然拥有 Pydantic 的一切字段校验、JSON 序列化/反序列化能力。

   ​	`SQLModel` 会先解析 Python 模型内部的类型注解（如 `name: str`），将其转化为 `FieldInfo` 字段信息类，生成用于数据校验和序列化的内部元数据。

2. **构建 SQLAlchemy 模型**：

   ​	当**检测到 `table=True`** 时，`SQLModel.metadata` 元数据会**动态**地将 `Hero` 这个类**注册到 ORM 映射系统中**，并**建立 `Table` 表对象（添加 `__table__` 类属性）与 `Mapper` 映射关系**，最后再**将 Pydantic 模型的字段转换为 SQLAlchemy 的 `Column` 列字段对象，并最终存储到全局注册表（Registry）中**。

最终，`Hero` 类内部**既拥有 Pydantic 的 `__fields__`（用于字段值校验）、又拥有了 SQLAlchemy 的 `__table__` （用于数据库）**。

#### 构建流程

```css
【 用户定义代码 】
 class Hero(SQLModel, table=True):
    id: int | None = Field(...)
    name: str
           │
           ▼
┌──────────────────────────────────────┐
│       SQLModel 内部元类拦截解析      │
│ (通过 __init_subclass__ 或 metaclass) │
└──────────────────┬───────────────────┘
                   │
         ┌─────────┴─────────┐
         ▼                   ▼
┌─────────────────┐ ┌─────────────────────────────────┐
│ 1. Pydantic 侧  │ │ 2. SQLAlchemy 侧                │
│  (数据校验/序列化) │ │  (ORM 映射/数据库交互)          │
└────────┬────────┘ └────────────────┬────────────────┘
         │                           │
         │ 解析类型注解              │ 检测到 table=True
         ▼                           ▼
┌─────────────────┐ ┌─────────────────────────────────┐
│ 提取 Python 类型 │ │ 初始化 SQLAlchemy 元数据        │
│ (str, int 等)    │ │ 准备构建数据库表结构            │
└────────┬────────┘ └────────────────┬────────────────┘
         │                           │
         │ 转化为 Pydantic           │ 字段类型映射转换
         ▼                           ▼
┌─────────────────┐ ┌─────────────────────────────────┐
│ 生成 FieldInfo  │ 转化：                            │
│ 绑定数据校验规则 │ │ str  ──► String()               │
│ 和 JSON 序列化器 │ │ int  ──► Integer()              │
└────────┬────────┘ └────────────────┬────────────────┘
         │                           │
         │                           ▼
         │                  ┌─────────────────────────────────┐
         │                  │ 创建 Column 列对象              │
         │                  │ 识别 primary_key/default 等约束 │
         │                  └────────────────┬────────────────┘
         │                                   │
         │ 核心交汇：将两侧能力注入 Hero 类   │
         └───────────────────┬───────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────┐
│                 【 最终的 Hero 类 】                 │
│                                                     │
│ ──► 继承自 Pydantic.BaseModel                       │
│     (获得 __fields__)							   │
│                                                     │
│ ──► 注入 __table__ 属性并注册到 SQLModel.metadata   │
│     (成为合法的 SQLAlchemy ORM 映射模型)             │
└─────────────────────────────────────────────────────┘
```

​	结果：流程结束后，`Hero` 实例既能直接传给 `session.add(hero)` 写入数据库，又能直接调用 `hero.model_dump_json()` 返回给前端，实现了“一套代码，两处开花”。

关键点：在 Session 中操作的实际对象，**永远都是 SQLAlchemy 的 ORM 实例**，而不是 Pydantic 实例。

### 全局注册表（`default_registry`）

在 SQLAlchemy 的**底层空间**中始终维护着一个**全局注册表（Registry）**，它是一个 **Python 字典**。

核心特点：

- ✅ **全局唯一**：整个程序只有一份，在应用程序启动时就会创建
- ✅ **只读**：定义好后不再改变
- ✅ **永久存在**：程序启动到结束

`SQLModel` 的部分源码：

```python
default_registry = registry() # 这个就是全局注册表

class SQLModel(BaseModel, metaclass=SQLModelMetaclass, registry=default_registry):
```

> [!IMPORTANT]
>
> 关键点：每个**继承自 `SQLModel` 类，且 `table=True` 的 ORM 模型类**都会被**自动注册到 `default_registry` 全局注册表**中。
>
> 包括：
>
> - 将 **ORM 模型类名** 和 **类本身** 的**映射关系**，**注册到 `class_registry`**
> - 为**每个 ORM 模型类创建专属对应的 `Mapper` 映射器对象**，并**加入 `_mappers` 集合中**
> - 将**每个 ORM 模型类**对应的**数据库表原始结构**作为一个 **Python 字典项**，**添加到 `metadata` 字典中**，表示一个**元数据**

#### 存储结构

**全局注册表** 类似于 ORM 模型类的一个 **“模板工厂”**，它是一个**全局唯一的 Python 字典**，存储着 2 个**核心组件**：

- **`metadata`：一个 `Metadata` 元数据对象（字典）。存储**了**所有 ORM 模型类 对应的 数据库表结构**

  > 以 **`User.__tablename__` 表名作为 key 键**，**`User.__table__` 表对象结构（`Table(...)`）作为 value 键**的形式进行存储

- **`_mappers`：一个字典集合，存储所有 ORM 模型的 `Mapper` 映射器对象**

  ​	`Mapper` 映射器：定义了 **ORM 模型类中的类属性 -> Column 表列字段**的**映射规则**

核心要点：**全局注册表 `Registry`** 是**更高层的容器**，通过引用 **`MetaData`** 和 **`Mapper` 集合**来**管理所有映射信息**。

```python
# Registry 内部结构（简化）
class Registry:
    def __init__(self):
        # 1️⃣ 类名 → 模型类的映射（用于字符串解析）
        self.class_registry = WeakValueDictionary()
        # 存储示例：
        # {'User': <class '__main__.User'>, 'Order': <class '__main__.Order'>}
        
        # 2️⃣ Mapper 对象的集合
        self._mappers = set(UserMapper,OrderMapper,...)
        # 存储示例：
        # {<Mapper at 0x...; User>, <Mapper at 0x...; Order>}
        
        # 3️⃣ ⭐ 元数据对象的集合
        self.metadata = MetaData()
        # MetaData 内部存储了：
        # ...
        # "tables": {
        #     'users': Table('users', ...),  # 包含描述的列信息
        #     'orders': Table('orders', ...)
        # }
```

##### 验证方式

```python
from sqlmodel import SQLModel, Field
from sqlalchemy import String, inspect

class User(SQLModel, table=True):
    __tablename__: str = "users"
    id: int = Field(default=None, primary_key=True)
    name: str = Field(sa_type=String(50))
    age: int

# 查看 registry.metadata 中存储的表结构
print(SQLModel.registry.metadata.tables)
# 输出：{'users': Table('users', ...)}

# 查看表的列信息
users_table = SQLModel.registry.metadata.tables['users']
for column in users_table.columns:
    print(column.name, column.type, column.primary_key)
# 输出：
# id INTEGER True
# name VARCHAR(50) False
# age INTEGER False
```

#### **`MetaData`** 元数据（原始表结构）

##### `<模型>.__table__` 属性

核心定义：

​	每一个**继承自 `SQLModel`，且 `table=True`** 的 **ORM 模型表类**，都会创建 **`Table()` 表对象**，并**绑定到 `<ORM 表类>.__table__` 属性**身上，表示对应的**数据库表原始结构**。

​	后面以 **`{表名: 表结构}`** 的**字典项**形式，**存储**到**全局注册表 `default_registry` 中**的 **`metadata` 元数据字典中。**

> 以 **`User.__tablename__` 表名作为 key 键**，**`User.__table__` 表对象结构（`Table(...)`）作为 value 键**的形式进行存储
>
> ```python
> # 1. 创建 Table 对象，绑定到 User 模型类的 __table__ 属性上
> User.__table__ = Table('users', metadata, ...)
> 
> # 2. 添加到 registry.metadata 
> registry.metadata.tables['users'] = User.__table__
> ```

##### 存储结构

假设项目中有 2 个 ORM 表模型：

```python
from sqlmodel import SQLModel, Field
from sqlalchemy import String

class User(SQLModel, table=True):
    __tablename__: str = "users"
    
    id: int = Field(default=None, primary_key=True)
    name: str = Field(sa_type=String(50))
    age: int

    
class Order(SQLModel, table=True):
    __tablename__: str = "orders"
    
    id: int = Field(default=None, primary_key=True)
	user_id: int = Field(foreign_key="users.id")
    total: float
```

那么全局注册表 `default_registry.metadata` 属性的存储结构如下：

```python
# Registry 内部结构（简化）
class Registry:
    def __init__(self):
        ...
        
        # 3️⃣ ⭐ 元数据对象（这才是真正存储表结构的地方）
        self.metadata = Metadata({
            ...
            "tables": {
                # __tablename__ 表名：__table__ 表对象（Table 表结构）
                'users': Table({
                    'table_name': 'users',	# __tablename__ 表名
                    'columns': {	# Column 列字段
                        'id': {'type': 'Integer', 'primary_key': True},
                        'name': {'type': 'String(50)'},
                        'age': {'type': 'Integer'}
                    },
                    'primary_key': ['id'] # 主键约束
                }),
                'orders': Table({
                    'table_name': 'orders',
                    'columns': {
                        'id': {'type': 'Integer', 'primary_key': True},
                        'user_id': {'type': 'Integer', 'foreign_key': 'users.id'},
                        'total': {'type': 'Float'}
                    }
                })
            }
        })
```

#### `Mapper` 映射器（属性与列的映射规则）

##### `<模型>__mapper__` 属性

​	通常情况下，在**每个 SQLAlchemy 的 ORM 模型类**在创建之后，都会**立即创建一个专属的唯一 `Mapper` 映射器对象**，并**绑定到 `User.__mapper__` 属性上**。

```python
class User(SQLModel, table=True):
    ...
    
print(User.__mapper__)  # Mapper[User(user)]
```

​	这个 `Mapper` 专门**负责该 ORM 模型类属性对应到 数据表 Column 列**的**映射规则、关系配置**等**描述信息**。（**一个类 -> 一个 `Mapper`**）。

> [!NOTE]
>
> 还存在另外一种情况：
>
> 当多个模型类映射到**同一张数据库表**时（单表继承），它们会共享同一个 **`Mapper` 映射器对象**。**（多个类 -> 一个 Mapper）**

##### 作用范围

核心职责：用于**映射 Python 类与 ORM 模型对象之间的关系**，并由此**动态生成原始 SQL 语句**。

核心作用：

1. **建立映射**：将 Python 类的属性（不仅是列，还有关系、计算属性）映射到数据库的列或 SQL 表达式
2. **管理关系**：存储 `relationship` 的完整配置（JOIN条件、加载策略、级联规则）
3. **处理继承**：支持单表继承、具体表继承、联接表继承
4. **配置行为**：存储排序、版本控制、默认值策略等运行时行为
5. **作为桥梁**：连接 Python 对象和 SQL 执行引擎，知道查询时如何构建 SELECT，插入时如何构建 INSERT

##### 存储结构

​	**`Mapper` 映射器对象**存储的是 **ORM 模型类**中 **类属性** 到 **数据库表 Column 列字段** 的**映射关系**；它包含多个关键的存储属性来**支撑整个ORM映射**。

假设项目中有 2 个 ORM 表模型：

```python
from sqlmodel import SQLModel, Field
from sqlalchemy import String

class User(SQLModel, table=True):
    __tablename__: str = "users"
    
    id: int = Field(default=None, primary_key=True)
    name: str = Field(sa_type=String(50))
    age: int

    
class Order(SQLModel, table=True):
    __tablename__: str = "orders"
    
    id: int = Field(default=None, primary_key=True)
	user_id: int = Field(foreign_key="users.id")
    total: float
```

那么**全局注册表 `default_registry._mappers` 属性**的存储结构如下：

```python
# Registry 全局注册表内部结构（简化）
class Registry:
    def __init__(self):
        # 1️⃣ 类名 → 模型类的映射（用于字符串解析）
        self.class_registry = WeakValueDictionary()
        # 存储示例：
        # {'User': <class '__main__.User'>, 'Order': <class '__main__.Order'>}
        
        # 2️⃣ Mapper 对象的集合
        self._mappers = set(UserMapper,OrderMapper,...)
        # 存储示例：
        # {<Mapper at 0x...; User>), <Mapper at 0x...; Order>}

        
# UserMapper 映射器对象内部存储的简化表示
UserMapper = {
    "class_": User,                    # Python 类  class User(SQLModel, table=True)
    "table": User.__table__,           # 📌对应的 Table 对象（包含写的那些元数据）
    "properties": {
        "id": ColumnProperty(users_table.c.id),      # 映射到 id 列
        "name": ColumnProperty(users_table.c.name),  # 映射到 name 列
        "age": ColumnProperty(users_table.c.age),    # 映射到 age 列
    },
    "primary_key": (users_table.c.id,),   # 主键列（可能与数据库主键不同）
    "polymorphic_identity": "user",        # 多态标识
    "inherits": None,                      # 继承关系
    "version_id_col": users_table.c.version, # 乐观锁列
    "order_by": users_table.c.name,       # 默认排序	
    "tables": (ordes_table,...)			 # Mapper涉及的所有Table对象的集合，用于 JOIN 连接复杂查询时引用相关表
    "allow_partial_pks": False,           # 映射行为配置
    # ... 还有更多配置
}

User.__mapper__ = UserMapper	# 与 ORM 模型类建立绑定关系
```

#### 核心总结

| 组件                      | 存储内容                               | 你的例子                      | 核心作用                       |
| :------------------------ | :------------------------------------- | :---------------------------- | :----------------------------- |
| **`MetaData` 元数据**     | 数据库表的**原始结构**                 | 你上面写的那个JSON结构        | 描述"数据库长什么样"           |
| **`Registry` 全局注册表** | 所有**映射配置**的容器                 | 包含`MetaData` + 所有`Mapper` | 作为"总指挥部"，管理所有映射   |
| **`Mapper` 映射器**       | **类属性**到**数据库列**的**映射规则** | 见下方详解                    | 描述"Python类如何对应到数据库" |

##### 核心架构

```css
┌─────────────────────────────────────────────┐
│          Registry (全局注册表)                │
│  ┌───────────────────────────────────────┐  │
│  │   MetaData (表结构元数据)              │  │
│  │   {                                   │  │
│  │     "users": Table(...),              │  │
│  │     "orders": Table(...)              │  │
│  │   }                                   │  │
│  └───────────────────────────────────────┘  │
│  ┌───────────────────────────────────────┐  │
│  │   Mapper 集合                         │  │
│  │   {                                   │  │
│  │     User: Mapper(                    │  │
│  │       class_=User,                   │  │
│  │       table=users_table,  ← 引用上面的 MetaData │
│  │       properties={                   │  │
│  │         'id': ColumnProperty(...),   │  │
│  │         'full_name': SQL表达式,      │  │
│  │         'orders': Relationship(...)  │  │
│  │       }                              │  │
│  │     ),                               │  │
│  │     Order: Mapper(...)               │  │
│  │   }                                   │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

#### 核心流程

1. **ORM 模型定义：**

   ```python
   from sqlmodel import SQLModel, Field
   from sqlalchemy import String
   
   class User(SQLModel, table=True):
       __tablename__: str = "users"
       
       id: int = Field(default=None, primary_key=True)
       name: str = Field(sa_type=String(50))
       age: int
   ```

   - **创建 `__tablename__` 类属性、`__table__` 表结构对象（`Table` 表对象 = `Metadata` 元数据）**

2. **将 `User.__table__` 表结构对象（`Metadata` 元数据），添加到 `registry.metadata` 元数据集合中：**

   ​	根据 `User.__table__` 表示 **`User` 模型类 到 `users` 数据库表**的**原始表结构**，以 **Python 字典项**的形式存储。

   ```python
   # __table__ 表结构对象
   User.__table__ = Table({
       'table_name': 'users',  # __tablename__ 表名
       'columns': {  # Column 列字段
           'id': {'type': 'Integer', 'primary_key': True},
           'name': {'type': 'String(50)'},
           'age': {'type': 'Integer'}
       },
       'primary_key': ['id']  # 主键约束
   })
   ```

3. **根据 `User.__table__` 表对象，创建专属唯一的 `UserMapper` 映射器对象：**

   ​	根据 **`User.__table__` 表对象提取出对应的表字段结构及相关配置**，并添加一些其他额外配置，最后**使用 `table` 属性引用 `User.__table__` 表对象。**

   ​	再**把 `UserMapper` 挂载到 `User.__mapper__` 属性身上**，形成**绑定关系**。

   - `UserMapper` 映射器表示 **类属性 到 Column 列字段**的**映射规则**，以 **Python 字典项**的形式存储。

   ```python
   # UserMapper 映射器对象内部存储的简化表示
   UserMapper = {
       "class_": User,                    # Python 类  class User(SQLModel, table=True)
       "table": User.__table__,           # 📌对应的 Table(...) 对象（包含写的那些元数据）
       "properties": {
           "id": ColumnProperty(users_table.c.id),      # 映射到 id 列
           "name": ColumnProperty(users_table.c.name),  # 映射到 name 列
           "age": ColumnProperty(users_table.c.age),    # 映射到 age 列
       },
       "primary_key": (users_table.c.id,),   # 主键列（可能与数据库主键不同）
       "polymorphic_identity": "user",        # 多态标识
       "inherits": None,                      # 继承关系
       "version_id_col": users_table.c.version, # 乐观锁列
       "order_by": users_table.c.name,       # 默认排序	
       "tables": (ordes_table,...)			 # Mapper涉及的所有Table对象的集合，用于 JOIN 连接复杂查询时引用相关表
       "allow_partial_pks": False,           # 映射行为配置
       # ... 还有更多配置
   }
   
   User.__mapper__ = UserMapper	# 建立 User 模型类与专属 UserMapper 映射器对象的绑定关系
   ```

4. **集成注册到 `default_registry` 全局注册表中**

   将 `Metadata()` 和 `Mapper` **随着 `User` ORM 模型类**作为一个**项**，**集成注册**到 **`default_registry` 全局注册表**中。

   - **`User.__table__` 表对象（元数据）：添加**到 **`metadata.tables` 集合属性中**
   - **`User.__mapper__` 映射器对象（`UserMapper`）：添加**到 **`_mappers` 集合属性中**

   ```python
   # Registry 内部结构（简化）
   class Registry:
       def __init__(self):
           # 1️⃣ 类名 → 模型类的映射（用于字符串解析）
           self.class_registry = WeakValueDictionary()
           # 存储示例：
           # {'User': <class '__main__.User'>, 'Order': <class '__main__.Order'>}
           
           # 2️⃣ Mapper 对象的集合
           self._mappers = set(UserMapper,OrderMapper,...)
           # 存储示例：
           # {<Mapper at 0x...; User>, <Mapper at 0x...; Order>}
           
           # 3️⃣ ⭐ 元数据对象的集合
           self.metadata = MetaData()
           # MetaData 内部存储了：
           # ...
           # "tables": {
           #     'users': Table('users', ...),  # 包含描述的列信息
           #     'orders': Table('orders', ...)
           # }
   ```

这样，整个 **ORM 模型类**以及它的**表结构、列字段映射规则**构建过程就完成了。

##### 从 Python 对象 > SQL 语句

当想要根据 `User` ORM 模型类创建表、数据更新、查询...时，会经历以下步骤：

1. 直接**引用 `User.__mapper__` ，获取到 `UserMapper` 映射器对象**

2. 从 **`UserMapper().table` 获取到 `User.__table__` 表结构对象**

3. 从 **`UserMapper().properties()` 获取到 `User` 模型类 > Column 属性列**的 **映射规则**

4. 协同工作、生成 SQL 语句：

   ​	以 **`User.__table__` 表结构 +  `UserMapper.properties()` 属性列的映射规则**，共同完成 SQL 语句的构建**（Python 对象 -> SQL 语句）**

   > [!NOTE]
   >
   > 如果是查询：通过 **`Mapper` 将查询结果（Row 行记录）**，将 **Column 列字段值反向映射到 ORM 模型对象属性**中。

5. 最后将 生成的 SQL 语句**发送给数据库**进行操作

```python
# 查询流程：
User.__mapper__  →  Mapper  →  table (表结构) + properties (映射规则) → SQL

# 结果映射：
Row 行记录对象  →  Mapper.properties (反向映射)  →  User.__mapper__.class_()  →  Python对象
```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/ORM 对象与SQL语句转换过程.png" style="zoom:60%;" />

###### 示例

```python
# 1. 定义模型类时
class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    name = Column(String)
    # ⭐ 此时：Registry 被访问（注册类、创建Mapper）

# 代码
select(User).where(User.name == 'Alice')

# 实际内部流程：
# 1. select(User)
#    → 直接使用 User.__mapper__ 获取 Mapper 映射器（属性 -> 列的映射规则）
#    → Mapper 中有 table 引用（User.__table__ 表结构对象）
#    → table 在 metadata 中

# 2. .where(User.name == 'Alice')
#    → User.name 是 Column 属性
#    → 通过 User.__mapper__.properties['name'] 获取映射信息
#    → 得到 Column 对象（包含在 table 中）

# 3. 生成 SQL
#    → 使用 Mapper 中的 table 信息构建 SELECT
#    → 使用 properties 映射关系处理列名
#    → 完全不需要通过 class_registry 查找！
```

## 工作单元模式（Unit Of Work）

### 核心概念

​	SQLAlchemy 的 **`Session()` 会话**本质上在**设计架构**上实现了一种**工作单元（Unit Of Work）模式**，即**每个 `Session()`** 都看做是一个**工作单元**，具有一个**半封闭式的 “概念空间”**，在这个 “概念空间” 中**内部维护**着以下核心机制：

- 基于**状态变更追踪机制**的 **ORM 模型操作**：

  ​	在**每个 `Session` 工作单元空间**中，通过**内部维护**的**状态管理器（InstanceState） + Identity Map（身份映射表）**实现了 **ORM 模型**的**增删改查**操作。

  - **状态管理器（InstanceState）**：

    ​	每个 **ORM 模型对象**在**进入 `Session()` 会话空间**中，经过**初始化创建（`exec(select())` 查询、`User()` 实例化）后**，都会**立即创建**并**绑定**一个**状态管理器（InstanceState）**。

    > [!NOTE]
    >
    > ​    每个 ORM 模型对象的**状态管理器（InstanceState）**，**内部**都会有一个 **`session` 属性**用于**绑定所属的 `Session()` 会话空间对象**；
    >
    > - 该 `session` 属性是 **ORM 模型对象**与**当前 `Session()` 会话空间**建立的一个 **“双向沟通桥梁”**；
    >
    > ​	状态管理器（InstanceState）用于**管理**在 **`Session()` 会话空间**中绑定的 **ORM 模型对象的 “状态”**，通过**跟踪 ORM 模型对象**的**生命周期**和**属性变化**、以此驱动**状态机**中的**状态流转过程**实现高效的**增删改**操作；
    >
    > ​    最后在 **`commit()` 提交** 或 **`flush()` 刷新**时，**基于 ORM 模型对象内部的现有 “状态”**，结合**全局注册表 `default_registry` +  ORM 模型对象专属的`Mapper` 映射器对象**，以此实时地**动态编译生成 SQL 语句**的机制（**Python 对象 -> SQL 语句**）。

    $$
    \text{ORM 模型对象状态变化} \xrightarrow{\text{InstanceState.session}} \text{工作单元（Session）收集} \xrightarrow{\text{Mapper 编译}} \text{动态生成 SQL}
    $$

    <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/状态追踪机制+动态生成SQL的概念.png" style="zoom:55%;" />

  - **Identity Map（身份映射表）**：也叫**一级缓存**；

    ​	每个 **ORM 模型对象**在**进入 `Session()` 会话空间**中，**经过（`exec(select())` 查询、`flush()`、`commit()` 插入数据）后**的**现有行记录（ORM 模型实例对象）**，会第一时间**注册到 `Identity Map` （身份映射表）中**；

    ​	用于**存储**每个 **ORM 模型对象**的**唯一实例**，保证**单 Session 内**，**同一个 ID主键的 ORM 模型对象**在 **Session 生命周期内只有一份实例**（**数据一致性**）。

    <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/Identity Map 身份映射表（一级缓存）的概念.png" style="zoom:55%;" />

- **事务边界**：

  ​	一个 **`Session()` 会话** 会**隐式创建**对应一个**事务**，**所有 ORM 模型**的**增删改查操作**都以**事务**的形式运行，并伴随着 **`Auto-Flush`（自动刷新机制）**，在**同一个事务内**的**不同增删改查穿插操作下**，实现**正确的数据查询、更新操作**，保持**数据一致性**。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/Session 工作单元机制.png" style="zoom:60%;" />

#### 为什么这么做？

**工作单元模式（Unit Of Work）**的核心机制：

​	先将**所有更新操作**都**积攒**在 Python 应用端的**内存中**，直接在内存中计算**覆盖**即可，**无需重复发送**无效的 SQL 语句，直到**遇到 `flush()`、`commit()`** 才将**所有更新的操作转化为对应的 SQL 语句批量一次性发送**给数据库执行。

##### 带来的好处

- **网络 I/O 资源节省**：

  在现代分布式或云原生架构中，Python 应用服务器与数据库服务器通常部署在不同的机器甚至不同的机房。

  > [!NOTE]
  >
  > - **如果每次修改都发 SQL**：
  >
  >   ​	你在循环里改一个对象的属性 100 次，就会产生 100 次网络请求。每次请求都要经历“网络传输 → 数据库解析 SQL → 执行 → 返回结果”，这会导致惊人的网络 I/O 延迟。
  >
  > - **积攒批量发送的好处**：
  >
  >   ​	**状态管理器（`InstanceState`）在内存中**默默**记录最终的修改状态**。
  >
  >   ​	当你执行 100 次修改后，SQLAlchemy 发现它其实只需要发送 **1 条**最终结果的 `UPDATE` 语句，或者将多条不同的记录合并成一次**批量提交（Batch Execution）**，将网络往返次数（Round-trips）直接降到最少。

- **保证并发事务的 ACID 特征与 “锁” 机制的 “有借有还”**：

  数据库的 ACID 特性（特别是原子性和隔离性）是靠**锁（Locking）**和**并发控制机制**来维系的。

  > [!NOTE]
  >
  > - **频繁发送 SQL 的坏处**：
  >
  >   ​	一旦 SQL 语句发给数据库执行，数据库就会对相应的行（或表）**加锁**。如果你的业务逻辑很长，后面还要做很多复杂的 Python 计算，那么这些数据库锁就会被**长时间持有**，导致其他并发的请求全部卡死（**死锁或高延迟**）。
  >
  > - **延迟发送的好处**：
  >
  >   ​	所有的计算、业务逻辑都在 Python 内存里高速完成。直到**最后 `flush()` 的那一刻**，才**集中**向数据库**申请锁、执行 SQL**、然后迅速 `commit()` 释放锁。**把数据库锁的持有时间压缩到最短**，极大地提升了系统的并发能力。

- **内存覆盖（History 机制）**：

  在 SQLAlchemy 中，每个 ORM 模型对象的 **`InstanceState` 状态管理器**内部有一个非常聪明的 **`history` 字典**。

  ```python
  # 假设你在代码里连续修改
  user.age = 26
  user.age = 27
  user.age = 28  # 最终结果
  ```

  在触发 `flush` 之前，数据库什么都不知道。`InstanceState` 的档案里只会记录：

  > **`History(added=[28], unchanged=NO_VALUE, deleted=[25])`** （假设原值是25）

  它自动帮你把中间的 `26` 和 `27` 蒸发（覆盖）掉了，生成 SQL 时直接就是 `SET age=28`。这种机制不仅省了网络带宽，更解放了数据库的 CPU 算力。

### 状态变更追踪机制

​	SQLAlchemy 中的 `Session()` 是 ORM 的核心，实现了一种**工作单元（Unit Of Work）**的模式，整个 `Session()` 就像是一个 **“暂存区”**。

> [!IMPORTANT]
>
> ​	本质上是通过 Session 中的**状态机**，结合 **ORM 模型对象**的**不同状态之间的流转（通过 状态管理器）**，**实时记录数据状态变更**，最后再**一次性生成 SQL 语句发送给数据库**。

#### 状态管理器（InstanceState）

在 `Session()` 中，SQLAlchemy 为每个**被 Session 追踪**的 ORM 模型对象维护了一个**状态管理器**（**`_sa_instance_state`**）。

核心作用：

1. 负责在 **`Session()` 工作单元**中，先**在内存中实时记录「ORM 模型对象（行记录）」的所有属性变更（增删改查）**
2. 在**合适的时机**（即 **`flush` 刷新、`commit()` 提交、`rollback` 回滚时**）时
3. **系统会依据这些变更记录**，**结合 Mapper 映射器 + `__table__` 表结构**对象**自动依次生成对应的 SQL 语句（`INSET\UPDATE\DELETE`...）**并**一次性批量发送**给数据库执行

##### 创建时机

核心要点：只要是**实例化映射为一个 ORM 模型**时，Session 工作单元都会**为其创建并绑定一个状态管理器（`_sa_instance_state`）**

- **`User()` ORM 模型实例化**：

  ​	此时还是空白的，还**未被 Session 追踪**，需要**调用 `session.add()` 后**，**状态从 Transient（瞬时态） → Pending（挂起态）才开始被Session 追踪**

- **`exec(select(User))` 从数据库中查询并映射为 ORM 模型实例**：

  ​	由于**有行记录**，所以直接就是 **Persistent（持久态）**，**开始被 Session 自动追踪**

```python
async with AsyncSession(engine) as session:
    # ORM 模型实例化（行记录），创建并绑定一个  _sa_instance_state 属性（状态管理器），代表这 user 模型实例的数据状态
    user = User(id=1, name='张三', age=25) # 初始化状态为 Transient（瞬时态）
	session.add(user) # 状态变更为 Pending（挂起态），准备 INSERT 插入数据
    # 1. 添加到 Session 中，开始追踪
   
    user_row = await exec(select(User).where(User.id == 1)).all()
    # 2. 直接从数据库中查询出对应的 users 表行记录，会被 Mapper 映射为 User 模型
    # 并为 user_row 创建并绑定一个  _sa_instance_state 属性（状态管理器），代表这 user_row 模型实例的数据状态
    # user_row 添加到 Session 中，直接开始追踪

	await session.commit()
```

****

##### 存储结构

- 存储**每个 ORM 模型实例对象**的**当前属性值、上一次提交的旧值（快照）、状态标识、所属 Session ...**等信息。

状态管理器内部的存储结构：

```python
# user （ORM 模型对象）的 "个人档案"（状态管理器）
user._sa_instance_state = {
    # 当前 ORM 模型的属性列值
    'dict': {           # 当前数据
        'id': 1,
        'name': '张三',
        'age': 25
    },
    
    # flush()、commit() 持久化后的值
    'committed_state': {      # 快照（上次提交时的值）
        'id': 1,
        'name': '张三',
        'age': 25
    },
    
    "session_id": session, # 当前 ORM 模型对象所属关联的 Session 对象ID 引用，用于 add()\select() 后绑定关系
    
    # 状态标识
    'modified': False,  # 是否被修改（脏数据标记）
    'pending': False,   # 是否待插入（session.add()）
    'deleted': False,   # 是否待删除（session.delete()）
    'detached': False,  # 是否已与 Session 分离（session.close / session.expunge()）
    
    # Identity Map 存储的键（flush() \ commit() 持久化后）
    'key': (User, 1)    # 在 Identity Map 身份映射表中的键
}
```

###### 核心要点说明

​	核心要点：`Session` 工作单元就是通过**更新每个 ORM 模型对象的 `_sa_instance_state` 状态管理器内容**来**自动实现每个 ORM 模型对象**的**状态变更追踪机制的**，后续的 **`flush()/commit()/rollback()`** 时**生成 SQL 语句**也是**通过查看并检测它**，再**结合 ORM 模型对象的 Mapper 映射器**。
$$
\text{ORM 模型对象状态变化} \xrightarrow{\text{InstanceState.session}} \text{工作单元（Session）收集} \xrightarrow{\text{Mapper 编译}} \text{动态生成 SQL}
$$
<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/状态追踪机制+动态生成SQL的概念.png" style="zoom:55%;" />

#### 状态管理集合

##### 基本概念

在 Session 工作单元中，还维护着 4 个内部集合，分别存储着不同状态的 ORM 模型实例：

| 状态                                      | 说明                                                         | 集合                                                         |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **`Pending`（挂起态）**                   | 调用 **`session.add()`，未持久化**，等待 INSERT              | **`new` 集合**                                               |
| **`Persistent`<br />（持久态 + 已修改）** | `user.xxx='xxx'` **已持久化**，但作出了修改<br />标记为 **“脏” 数据**，等待 UPDATE | **`dirty` 集合（新记录的副本）**<br />**`identity_map` 集合** |
| **`Deleted`（删除态）**                   | 调用 **`session.delete()`**，等待 DELETE                     | **`deleted` 集合**                                           |
| **`Persistent`<br />（持久态 + 未修改）** | 调用 **`session.add()`，并 `flush()\commit()` 持久化后的新数据** | **`identity_map` 集合**                                      |
|                                           | 调用 **`exec(selete())` 直接从数据库中查询出来的原始持久化数据** |                                                              |

> [!NOTE]
>
> 注：**`identity_map` 集合**是一个特殊独立的**缓存集合（身份映射表）**，它**不参与动态的状态流转**，只要是**“已插入” 持久化后的 ORM 模型实例**都会**存储一份副本在这个集合中**，且**状态转为 `Persistent`（持久态）**；保证**单 Session 中，同一个 主键ID 的 ORM 模型实例**在内存中**只有独一份（保证数据一致性）**，主要用于**根据 主键ID 的查询优化**。

核心作用：在 **`flush()` 刷入 或 `commit()` 提交，准备生成 SQL 语句**时，Session 会**提取每个 ORM 模型对象的 Mapper 映射器遍历以上集合**，并**生成对应的 `INSERT\UPDATE\DELETE` 语句**。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-状态管理集合的SQL语句生成过程2.png" style="zoom:70%;" />

##### Session 属性查看

SQLAlchemy 为 Session 提供了如下属性，查看**当前 Session 中的每个状态管理集合**：

| 属性名                                                 | 示例                                                         |
| ------------------------------------------------------ | ------------------------------------------------------------ |
| **`session.new` “待插入" 集合**                        | `IdentitySet([User(name='123', age=25, id=None)])`<br />**存储被实例化后，准备插入的 ORM 模型对象** |
| **`session.dirty`  ”待修改“ 集合**                     | `IdentitySet([User(name='123', age=25, id=2)])`<br />**存储被修改属性值之后的 ORM 模型对象** |
| **`session.deleted` ”待删除" 集合**                    | `IdentitySet([User(name='123', age=25, id=2)])`<br />**存储准备删除的 ORM 模型对象** |
| **`session.identity_map` "已插入" 持久化后的缓存集合** | `dict_keys([(<class '__main__.User'>, (2,), None)])`<br />**存储被已 `flush\commit` 持久化 “插入” 之后的 ORM 模型对象** |

```python
async def test():
    async with AsyncSession(engine) as session:
        data = User(name="123", age=25)
        session.add(data)  # 将数据添加到 "待插入" 集合

        print(session.new)  # 📌 "待插入" 集合
        # IdentitySet([User(name='123', age=25, id=None)])

        await session.flush()  # 将 "待插入" 集合中的数据同步到数据库

        print(session.identity_map.keys())  # "已插入" 持久化后的缓存集合
        # dict_keys([(<class '__main__.User'>, (2,), None)])

		await session.commit()

async def test2():
    data = User(name="123", age=25)
    async with AsyncSession(engine) as session:
        session.add(data)  # 将数据添加到 "待插入" 集合

        data.name = '456'  # 修改数据，标记为 “脏” 数据

        print(session.dirty)  # 📌 "待修改" 集合
        # IdentitySet([User(name='456', age=25, id=2)]) 💡 存储被修改属性值之后的 ORM 模型对象

        await session.delete(data)

        print(session.deleted)  # 📌 "待删除" 集合
        # IdentitySet([User(name='456', age=25, id=2)])

        # 删除后，identity_map 集合内对应的记录也会被删除
        await session.flush()  # 将 "待插入"、"待修改" 和 "待删除" 集合中的数据同步到数据库

        print(session.identity_map.keys())  # "已插入" 持久化后的缓存集合
        # dict_keys([])

		await session.commit()
```

##### 核心工作机制

​	根据 ORM 模型实例**不同状态之间的流转变更**，分别**设置 `_sa_instance_state` 状态管理器**中**不同的状态标识（`pending`、`modified`、`deleted`）**，紧接着分别**实时动态转移存储**到**不同的集合**中。

直到最后**执行 `flush()` 刷入、`commit()` 提交、`rollback()` 回滚**，准备生成 SQL 语句时：

1. **`<ORM 模型类>.__mapper__` Mapper 映射器**：

   提取每个 ORM 模型对象的**状态标识（`pending`、`modified`、`deleted`）**来**分别遍历对应不同的集合**

   > 如果 ORM 模型实例的状态标识是：
   >
   > - **`pending=True`（`Pending` 挂起态）**：准备**插入**一条行数据，**遍历 `new` “待插入” 集合**
   > - **`modified=True`（`Persistent` 持久态 \+ 已修改）**：准备**更新**一条行数据，**遍历 `dirty` “待修改" 集合**
   > - **`delete=True`（`Deleted` 删除态）**：准备**删除**一条行数据，**遍历 `deleted` “待删除” 集合**
   >
   > 根据 ORM 模型实例在哪个集合（`new` / `dirty` / `deleted`），决定生产 **`INSERT`、`UPDATE` 还是 `DELETE` 模版**。

2. **Mapper 映射器**根据以下**规则**生成 SQL 语句：

   1. **提取 ORM 模型实例中 `<ORM 模型实例>_sa_instance_state.dict` 实际属性数据的变更值（`dict`）**
   2. **`<ORM 模型类>.__mapper__` Mapper 映射器（属性 -> 列映射规则）**
   3. **`<ORM 模型类>.__mapper__.table`（即 `__table__` 表对象）表结构**

   三者结合**（表结构 + 列映射规则 + 实际数据变更值）**最终编译实时生成一个 SQL 语句
   $$
   \text{SQL 语句} = \text{Mapper (列映射规则)} \times \text{Table (表结构)} \times \text{InstanceState (实际属性变更值)}
   $$

3. **批量发射**：最终实时构建出编译好的 SQL 语句和参数绑定字典，打包**一次性发送**给数据库驱动执行。

4. **收尾工作**：

   1. **清空所有 `new`、`dirty`、`deleted` 集合**
   2. **除了被删除的 ORM 模型实例，其他所有 ORM 模型状态转为 `Persistent`（持久态）**
   3. **同步给 `identity_map` 集合**
      1. **追加被 `INSERT` 插入新增的 新 ORM模型实例**
      2. **删除被 `DELETE` 删除的 ORM 模型实例**

整体流程：

```css
[提取 Mapper 映射器]
       │
       ▼
[遍历 Session 内部集合] ──► 检查 new, dirty, deleted
       │
       ▼
[自动生成 SQL]  ──► 组合成最优的 INSERT / UPDATE / DELETE 批处理
       │
       ▼
[同步状态]     ──► 清空 new/dirty/deleted，将所有对象同步至 identity_map (状态归于 Persistent)
```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-内部集合与状态流转的 SQL 生成.png" style="zoom:60%;" />

##### 流程示例

```python
# 1. 实例化
user = User(name='张三')          # 状态: Transient, 集合: 无

# 2. 添加到 Session
session.add(user)                 # 状态: Pending,  集合: new

# 3. 刷出 INSERT
await session.flush()             # 状态: Persistent, 集合: identity_map
                                  # Mapper: 生成 INSERT, 回填主键

# 4. 修改属性
user.name = '李四'                # 状态: Dirty, 集合: identity_map + dirty

# 5. 提交（自动 flush + commit）
await session.commit()            # 状态: Persistent, 集合: identity_map
                                  # 属性过期 (expire_all)

# 6. 访问属性（触发重新查询）
print(user.name)                  # 状态: Persistent, 集合: identity_map
                                  # 从数据库重新加载 name

# 7. 删除
await session.delete(user)        # 状态: Deleted, 集合: deleted

# 8. 提交删除
await session.commit()            # 状态: Detached, 集合: 无
                                  # 对象从所有集合中移除
```

#### Identity Map 身份映射表（缓存机制）

##### 基本概念

​	**Identity Map（身份映射表）**也叫**一级缓存**，是 Session 空间中**独立维护**的**一个 `identity_map` 集合**，它不**参与状态机的流转**，**始终只有一个 `Persistent` 持久态**。

> [!IMPORTANT]
>
> ​	**缓存规则**：**同一个 `Session` 中，首次查询的对象会被缓存到 `Session` 的内存**中，后续**通过主键或查询获取该对象**时，**直接从缓存读取，不再执行 SQL。**
>
> ​	**缓存失效**：**`Session` 关闭（`close()`）、提交事务后对象过期（`expire_on_commit=True`）、手动调用 `session.expire()` 或 `session.invalidate()`** 会导致缓存失效。

| 称呼                        | 角度                     | 核心职责                                                     |
| :-------------------------- | :----------------------- | :----------------------------------------------------------- |
| **一级缓存 (L1 Cache)**     | 功能/位置（Session范围） | 缓存数据，减少数据库访问，提升性能                           |
| **Identity Map (身份映射)** | 设计模式/实现原理        | **保证对象唯一性**：<br />确保在同一个Session中，一个数据库记录只对应一个对象实例，维护数据一致性 |

有 2 种方式会**将 ORM 模型实例对象转移到 `identity_map` 集合中**：

- **第一次 `exec(select())` 查询出来的 ORM 模型实例（行记录）**：

  ​	从**现有的数据库表中查询出的行记录**，会被 **Mapper 映射为对应的 ORM 模型**，并**初始化状态变更追踪（状态管理器）**。

  ```python
  async def test():
      async with AsyncSession(engine) as session:
          user = await exec(select(User).where(User.id == 1)).all()
          # 映射为 ORM 模型（User），状态直接设为 Persistent 持久态（因为在表中已有记录）
  		# 存入 `identity_map` 集合中缓存，等待下次复用
  ```

- **初始化 `add()` 添加并持久化的 ORM 模型实例（行记录）**：

  ​	第一次**经过 `session.add()` → `session.flush()` / `session.commit()` 持久化过程后**的 **ORM 模型实例**。

  ​	会在执行成功后，**从 `new` “待插入" 集合中转移到 `identity_map` 集合**，并**初始化状态变更追踪（状态管理器）**。

  ```python
  async def test():
      async with AsyncSession(engine) as session:
          # 初次添加 2 条行记录
          user = User(id=1, name='Jack')
          session.add(user)
          
          user2 = User(id=2, name='Jack')
          session.add(user2)
          
          # 生成 INSERT INTO... SQL 语句持久化存储
          await session.flush() # 将 user 模型实例（行记录）刷入到数据库中持久化存储
          
          # user 和 user2 两个都在数据库中存入，并带有主键，所以都会存入到 Identity Map 身份映射表中
          # 状态直接设为 Persistent 持久态（因为在表中已有记录）
          # 此时 identity_map 集合中有 2 条记录，这相当于是一个缓存
          '''
          identity_map: [
          	ORM 模型类的已有行记录
          	(<class '__main__.User'>, (2,): <user ... at ...>), 主键 ID : 行记录实体（ORM 模型实例对象）,
          	(<class '__main__.User'>, (3,): <user ... at ...>),
          	...
          ]
          '''
  
  		await session.commit()
  ```

简而言之，只有**在数据库表中有真实行记录**的 **ORM 模型**，才会**在 Session 工作单元中第一次使用它**时被**立即注入到 `identity_map` 集合中**。

##### 核心作用（`get()` 查询优化）

​	**`identity_map` 集合**是一个**字典**，**保存**了**所有在 Session 工作单元中使用过（已数据库持久化）**的 **ORM 模型实例（行记录）**。

​	用于**存储**每个 **ORM 模型对象**的**唯一实例**，保证**单 Session 内**，**同一个 ID主键的 ORM 模型对象**在 **Session 生命周期内只有一份实例**（**数据一致性**）。

- 存储结构：**Key 是 `(模型类, 主键ID)`，Value 是 `ORM实例对象`**

###### 核心缓存机制

> [!NOTE]
>
> Session 中的**所有 ORM 模型实例**先在 Python 客户应用端的内存中**缓存**下来，**后续**如果要**根据 主键ID 查询（`session.get()`）某些 ORM 模型实例**时，**先去 `session.identity_map` 集合中查找**：
>
> - **命中缓存：**如果**有**，代表该 ORM 模型实例**已经在当前 Session 中使用过，且自动追踪状态**，则**直接提取复用**
> - **缓存失效**：如果**没有**，代表**从未在当前 Session 使用过，没有自动追踪记录**
>   - 则**立即生成一段 SELECT .... 查询语句**，发送给数据库执行
>   - 获取到**返回结果后**，根据 **Mapper** 再**映射为对应的 ORM 模型**
>   - **直接设为 `Persistent` 持久态（因为在表中已有记录）**
>   - **存入** `identity_map` 集合中**缓存**，等待下次**复用**
>
> 核心要点：它通常**不能跨 Session 共享**，并且**只对通过主键（ID）获取对象的操作有效**，对于复杂的条件查询，可能会再次访问数据库。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/Identity Map 身份映射表（一级缓存）的概念.png" style="zoom:55%;" />

```python
# 第一次查询：从数据库加载
user1 = session.get(User, 1)  # 发送 SELECT 语句

# 第二次查询：直接从 Session 缓存返回
user2 = session.get(User, 1)  # ❌ 不发送 SQL，直接从 identity_map 返回

print(user1 is user2)  # True（同一个对象实例）
```

> 注意：**`session.exec(select())`、`session.execute(select())` 必定会发送 SQL 语句。 **
>
> 机制：无论 Identity Map（缓存）里有没有，都会向数据库发送一条 `SELECT`。但当数据返回时，**如果发现该 ID 已在 Identity Map 中**，它会**丢弃新查出的数据**，**依然返回 Identity Map 中的同一个对象实例**（确保单 Session 内唯一性）。

示例：

```python
async def test():
    async with AsyncSession(engine) as session:
        # 初次添加 2 条行记录
        user = User(id=1, name='Jack')
        session.add(user)
        
        user2 = User(id=2, name='Jack')
        session.add(user2)
        
        # 生成 INSERT INTO... SQL 语句持久化存储
        await session.flush() # 将 user 模型实例（行记录）刷入到数据库中持久化存储
        
        # user 和 user2 两个都在数据库中存入，并带有主键，所以都会存入到 Identity Map 身份映射表中
        # 此时 identity_map 集合中有 2 条记录，这相当于是一个缓存
        print(session.identity_map.all_states())
        '''
        identity_map: {
        	ORM 模型类的已有行记录
        	(User, 1): <user ... at ...>, 主键 ID : 行记录实体（ORM 模型实例对象）,
        	(User, 2): <user ... at ...>,
        	...
        }
        '''
        
        # 查询主键为 1 的 user 表行记录
        # （第一次查询：执行 SQL，缓存对象）
        user_row = await session.get(User, 1)
        # 会先去 identity_map 集合中查询，发现有 id=1 的行记录，优先提取
        # 如果没有，则再次生成一条 SELECT... 语句去数据库中查询，并映射为 User 模型实例，以此提升查询性能
        
        # 第二次查询：从缓存读取，不执行 SQL
        user_row2 = await session.get(User, 1)
        print(user_row is user_row2)  # 输出：True（同一对象）

		await session.commit()
```

##### 核心结论

| **查询方式**                           | **是否优先查找 Identity Map（不发 SQL）** | **行为特征**                                                 |
| -------------------------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| **`session.get(User, 1)`**             | **是** ✅                                  | **真正的缓存优化。** 如果 Map 里有，直接返回内存对象，**完全不向数据库发送 SQL 语句**。 |
| **`session.execute(select(User)...)`** | **否** ❌                                  | **必定发送 SQL。** 无论 Map 里有没有，都会向数据库发送一条 `SELECT`。但当数据返回时，如果发现该 ID 已在 Map 中，它会丢弃新查出的数据，**依然返回 Map 中的同一个对象实例**（确保单 Session 内唯一性）。 |

> ⚠️ **注意：** 只有 `session.get()` 才能触发“不查数据库、直接读内存缓存”的终极优化。使用 `select()` 依然会产生网络/数据库开销。

#### 状态机节点流转

​	状态管理器（InstanceState）用于**管理**在 **`Session()` 会话空间**中绑定的 **ORM 模型对象的 “状态”**，通过**跟踪 ORM 模型对象**的**生命周期**和**属性变化**、以此驱动**状态机**中的**状态流转过程**实现高效的**增删改**操作；

​    最后在 **`commit()` 提交** 或 **`flush()` 刷新**时，**基于 ORM 模型对象内部的现有 “状态”**，结合**全局注册表 `default_registry` +  ORM 模型对象专属的 `Mapper` 映射器对象**，以此实时地**动态编译生成 SQL 语句**的机制，最后在**批量一次性发送**给数据库去执行。（**Python 对象 -> SQL 语句**）。

##### 核心架构

```css
				┌──────────────────────────────────────┐
                │        Session() 会话空间             │
                │                                      │
                │    ┌────────────────────────────┐    │
                │    │   Identity Map (一级缓存)   │    │
                │    └─────────────▲──────────────┘    │
                │                  │ 注册/查询          │
                │                  │                   │
  ┌───────────┐ │    ┌─────────────┴──────────────┐    │
  │  ORM 模型 │ │    │      InstanceState          │    │
  │   对象    │◄┼───►│       (状态管理器)           │    │
  └───────────┘ │    │                            │    │
                │    │  - 属性快照与变更追踪        │    │
                │    │  - session 属性 (双向桥梁) ◄────┼── 建立反向绑定
                │    └─────────────┬──────────────┘    │
                └──────────────────┼───────────────────┘
                                   │ commit() / flush() 触发
                                   ▼
                ┌──────────────────────────────────────┐
                │        SQL 动态编译引擎               │
                │                                      │
                │   ┌──────────────────────────────┐   │
                │   │  全局注册表 (default_registry)│   │
                │   └──────────────┬───────────────┘   │
                │                  │ 结合映射规则       │
                │                  ▼                   │
                │   ┌──────────────────────────────┐   │
                │   │     对象专属 Mapper 映射器    │    │
                │   └──────────────┬───────────────┘   │
                └──────────────────┼───────────────────┘
                                   │ 编译翻译
                                   ▼
                        【 动态生成的 SQL 语句 】
                        (例如: UPDATE / INSERT...)
```

****

一个 ORM 模型对象在 Session 空间中会经历以下 5 种**生命周期状态**：

##### `Transient` 瞬时态（初始化）

> [!NOTE]
>
> **核心含义**：使用 **`<ORM 模型对象>()` 实例化创建**一个 **ORM 模型对象实例（行记录）**，该对象即处于 **`Transient`（瞬时态）**。

###### 关键特性

> [!IMPORTANT]
>
> ​	**无论**是**在哪里 `<ORM 模型对象>()` 实例化**，SQLAlchemy 会**立即**为 ORM 模型对象 **初始化创建并绑定一个 `_sa_instance_state` 状态管理器**。
>
> ​	在**未被 `session.add()` 追踪之前**，此时它还**只是一个有点特殊（自带状态记录）的 Python 对象**。

**Session 引用**的依托：**只是 ORM 模型对象的 `_sa_instance_state` 状态管理器**

- **状态机更新**：
  1. **属性值 `dict` （当前数据）**：**初始化 `<ORM 模型对象>(...)` 实例值**

```python
async def work():
    user = User(name='张三', age=25) # 创建并绑定一个 _sa_instance_state 状态管理器，还只是一个普通 Python 对象
    
    async with AsyncSession(engine) as session:
        session.add(user) # Session 开始追踪 user._sa_instance_state 状态管理器

        
# user （ORM 模型对象）的 "个人档案"（状态管理器）
user._sa_instance_state = {
    # 当前 ORM 模型的属性列值
    'dict': {           # ✅️ 当前数据
        'id': None,		# ❌️ 还没有被插入，如果是自增列，主键为 None
        'name': '张三',
        'age': 25
    }
}
```

###### **当前状态特点**

- **无 Session 关联**：它只是一个**普通的 Python 对象**，**不在任何 `Session` 的状态管理集合中**
- **数据库无记录**：数据库中此时并**不存在这条数据**
- **无变更追踪**：此时修改对象的属性，**Session 无法感知**，也不会触发任何数据库行为

###### **后续操作**

- **`session.add(<ORM 模型对象>)`：**

  **注册到 Session 工作单元中，开始被 Session 追踪它的属性变化（`Transient` 瞬时态 → `Pending` 挂起态）**，并在**下一次 `commit` 或 `flush` 时将其同步到数据库**。

###### 示例

> **属性值 `dict` （当前数据）** 为**初始化 `User(id=1, name='张三', age=25)` 实例值**

```python
class User(SQLModel, table=True):
    __tablename__: str = "user"

    id: int = Field(default=None, primary_key=True)
    name: str
    age: int

async def work():
    async with AsyncSession(engine) as session:
        # 1. 实例化，此时 user 处于 Transient 瞬时态，还未被 Session 追踪
        user = User(name='张三', age=25) 
        # 2. 为 user 初始化创建并绑定一个 _sa_instance_state 状态管理器
        
        # user （ORM 模型对象）的 "个人档案"（状态管理器）
        user._sa_instance_state = {
            # 当前 ORM 模型的属性列值
            'dict': {           # ✅️ 当前数据
                'id': 1,	# 自增列
                'name': '张三',
                'age': 25
            }
        }
        
        # 3. 状态流转
        session.add(user)  # Transient 瞬时态 → Pending 挂起态
        # 注册到 Session 工作单元中，开始被 Session 追踪

		await session.commit()
```

****

##### `Pending` 挂起态（待插入）

> [!NOTE]
>
> 核心含义：ORM 模型对象**已被 `sessoin.add()` 注册到 `Session` 工作单元中**，**开始被 Session 追踪属性变更**，但**尚未**同步到数据库。
>
> - **`Transient` 瞬时态 → `Pending` 挂起态（中转站）→ `Persistent` 持久态**

###### Session 内部动作

- **状态机（`_sa_instance_state`）更新**：
  1. **设置 `session_id` （所属 Session 空间）**：为**当前 Session 工作单元对象的 ID**，与之**建立绑定关联关系**

  2. **设置 `pending=True`：从 `Transient` 瞬时态 → `Pending` 挂起态**


- **加入追踪集合**：

  ​    ORM 模型对象被**放入 `session.new` "待插入" 集合中**；表示要**准备 `INSERT` 插入一条数据**，还**尚未**添加到数据库

> ```python
> class User(SQLModel, table=True):
>  ...
> 
> async def work():
>  async with AsyncSession(engine) as session:
>        user = User(name='张三', age=25) # Transient 瞬时态
>        session.add(user) # Pending 挂起态
>        # 添加到当前 Session 中，标记为 “待插入”，后续 flush()/commit()会生成 INSERT SQL 语句
> 
> 	print(session.new) # IdentitySet([User(name='张三', age=25, id=None)])
> 
> 	await session.commit()
> ```
>
> ```python
> from sqlalchemy import inspect
> # 查看 user 模型的状态管理器
> state = inspect(user)
> print(state.pending)  # True：user 模型实例是否准备插入
> 
> # user （ORM 模型对象）的 "个人档案"（状态管理器）
> user._sa_instance_state = {
>      # 当前 ORM 模型的属性列值
>      'dict': {           # 当前数据
>          'id': 1,
>          'name': '张三',
>          'age': 25
>      },
> 
>      "session_id": session, # ✅️当前 ORM 模型对象所属关联的 Session 对象ID 引用
> 
>      # 状态标识
>      'pending': True,   # ✅️准备插入数据
> }
> ```

###### 当前状态特点

- **有 Session 关联**：受当前 Session **追踪**，**属性值变更**会被 Session **感知**
- **数据库无记录**：数据库**尚未**插入该行（ORM 模型实例）
- **主键未生成（若自增）**：若为数据库自增（Identity），则主键ID为 `None`，若为手动指定的 `id`，则主键 ID有值

###### 后续操作

1. **`flush()` 刷入、`commit()` 提交**：**从 `Pending` 挂起态（待插入） → `Persistent` 持久态（已插入、未修改）**

   - Session **遍历 `new` “待插入” 集合**，**提取**出 **`pending=True`** 的 ORM 模型对象
   - Mapper 映射器依据**（表结构 + 列映射规则 + 实际数据变更值）**生成 `INSERT` SQL语句：

   ```sql
   # 最后生成以下 SQL语句
   BEGIN; # flush()
   
   -- 一个或多个 INSERT INTO user(id,name,age) VALUES(1,'张三',25)... SQL 语句
   
   COMMIT; -- 若执行 commit();
   ```

   一次性发送给数据库去执行。

   > [!NOTE]
   >
   > `INSERT` 插入成功后 Session 内部动作：
   >
   > - **清空 `new` “待插入" 集合**
   >
   > - **状态机（`_sa_instance_state`）更新**：**从 `Pending` 挂起态 → `Persistent` 持久态**
   >
   >   1. **设置 `pending=False`**
   >   2. 设置 **`key=<ORM 模型对象>(...)`**
   >   3. 设置 **`committed_state` 快照**：表示**已有行记录（上一次 `flush()` / `commit()` 的 `dict` 当前属性值）**
   >   4. **生成主键ID**
   >
   > - **加入追踪集合**：
   >
   >   ​	ORM 模型对象被**从 `new` “待插入” 集合 转移到 `identity_map` "已插入" 缓存集合中**，**缓存唯一单例**，表示**已添加**到数据库
   >
   >   ```python
   >   async def work():
   >       async with AsyncSession(engine) as session:
   >           data = User(name="张三", age=25)
   >           session.add(data)  # ✅️ 1. 将数据添加到 "待插入" 集合
   >               
   >           print(session.new)  # 📌 "待插入" 集合
   >           # IdentitySet([User(name='张三', age=25, id=None)])
   >               
   >           await session.flush()  # ✅️ 2. 生成 SQL 语句，将 user 模型实例数据刷入到数据库中
   >               
   >           print(session.identity_map.keys())  # ✅️ 3. 转移到 "已插入" 持久化后的缓存集合
   >           # dict_keys([(<class '__main__.User'>, (1,), None)])
   >               
   >           print(session.new)  # ✅️ 4. 清空 “待插入” 集合
   >           # IdentitySet([])
   >               
   >   		await session.commit()
   >   ```
   >
   >   ```python
   >   from sqlalchemy import inspect
   >   # 查看 user 模型的状态管理器
   >   state = inspect(user)
   >   print(state.pending)  # False：user 模型实例是否已经被插入
   >               
   >   # user （ORM 模型对象）的 "个人档案"（状态管理器）
   >   user._sa_instance_state = {
   >       # 当前 ORM 模型的属性列值
   >       'dict': {           # 当前数据
   >           'id': 1,
   >           'name': '张三',
   >           'age': 25
   >       },
   >               
   >       # flush()、commit() 持久化后的值
   >       'committed_state': {      # ✅️ 记录快照（上次 flush / commit 提交时的 dict 当前属性值）
   >           'id': 1,
   >           'name': '张三',
   >           'age': 25
   >       },
   >               
   >       "session_id": session, # 与当前 Session 工作单元进行绑定
   >               
   >       # 状态标识
   >       'pending': False,   # ❌️插入成功后修改
   >               
   >       # Identity Map 存储的键（flush() \ commit() 持久化后）
   >       'key': (User, 1)    # ✅️在 Identity Map 身份映射表中的键
   >   }
   >   ```

2. **`rollback()` 回滚**：**重置回 `flush()` 刷入之前的状态**，**清空 `new` “待插入” 集合**，**退回到 `Transient` 瞬时态（初始化）**

   > [!NOTE]
   >
   > 核心原理：
   >
   > ​	在当前事务中，如果一个 ORM 模型对象**最初是以 `Pending` 状态（即 `add()` 新增）**加入 Session 的，一旦**发生 `rollback()`，对应在数据库中被刷入的 `INSERT` 语句就会被撤销**。
   >
   > ​	由于它在**事务开始前并不存在于数据库**，Session 会执行 **`expunge(data)`** 将其**彻底驱逐**，因此它会退回到最初的 **Transient（瞬时态）**。

   ```python
   async def work2():
       async with AsyncSession(engine) as session:
           data = User(name="张三", age=25) #  Transient 瞬时态 
           session.add(data)  # 1. 将数据添加到 "待插入" 集合，Pending 挂起态
   
           print(session.new)  # 📌 "待插入" 集合
           # IdentitySet([User(name='张三', age=25, id=None)])
   
           await session.flush()  # 2. 生成 SQL 语句，将 user 模型实例数据刷入到数据库中
           # user 状态：Persisten 持久态
   
           await session.rollback()  # ✅️ 3. 回滚，退回到 flush() 之前的原始状态
           # user 状态：撤销 INSERT 语句，从 Pending 挂起态 直接退回到 Transient 瞬时态（未 add() 添加时）
   
           print(session.new)  # ✅️ 4. 清空 “待插入” 集合
           # IdentitySet([])
   
   		await session.commit()
   ```

3. **`expunge(<ORM 模型实例>)` 移除**：将 ORM 模型实例**从当前 Session 工作单元中移除追踪**

   - **`add()` 后，未 `flush/commit` 持久化，数据库中尚未有行记录：从 `Pending`（挂起态） 回退到 `Transient`（瞬时态）**

     > 注：**从当前 Session 的 `new` “待插入” 缓存集合中移除**。

     ```python
     async def work3():
         async with AsyncSession(engine) as session:
             user = User(name="张三", age=25)  # Transient 瞬时态
             session.add(user)  # Transient 瞬时态 → Pending 挂起态
             # ✅️ 1. 将数据添加到 "待插入" 集合
     
             print(session.new)  # 📌 "待插入" 集合
             # IdentitySet([User(name='张三', age=25, id=None)])
     
             session.expunge(user)
             # ✅️ 2. 将 user 从当前 Session 中移除，Pending 挂起态 回退到 Transient 瞬时态
     
             print(session.new)  # ✅️ 3. 从 new “待插入” 集合中移除 user
             # IdentitySet([])
     
     		await session.commit()
     ```

   - **已持久化，数据库中有行记录（`flush/commit`后、`exec()` 查询）**：**从 `Persistent`（持久态）→ `Detached`（游离态）**

     > 注：**从当前 Session 的 `identity_map` “已插入” 缓存集合中移除**。

     ```python
     async def work3():
         async with AsyncSession(engine) as session:
             user = User(name="张三", age=25)  # Transient 瞬时态
             session.add(user)  # Transient 瞬时态 → Pending 挂起态
             # ✅️ 1. 将 user 数据添加到 "待插入" 集合
     
             print(session.new)  # 📌 "待插入" 集合
             # IdentitySet([User(name='张三', age=25, id=None)])
     
             await session.flush()  # ✅️ 2. 生成 SQL 语句，将 user 模型实例数据刷入到数据库中
             # user 状态：Pending 挂起态 → Persistent 持久态
     
             print(session.new)  # ✅️ 3. 清空 “待插入” 集合
             # IdentitySet([])
     
             print(session.identity_map.keys())  # ✅️ 4. 转移到 "已插入" 持久化后的缓存集合
             # dict_keys([(<class '__main__.User'>, (1,), None)])
     
             session.expunge(user)
             # ✅️ 5. 将 user 从当前 Session 中移除，Persistent 持久态 → Detached 游离态
     
             print(session.identity_map.keys())  # ✅️ 6. 从 identity_map “已插入” 集合中删除
             # dict_keys([])
     
     		await session.commit()
     ```

##### `Persistent` 持久态（已插入）

> [!NOTE]
>
> 核心含义：任何**在数据库中有对应的真实行记录**的 **ORM 模型对象**，都会被设定为 **`Persistent`（持久态）**。
>
> 有 2 种方式：
>
> 1. **新建**：**`add()` → `flush()` / `commit()`**，**真实入库后得到带追踪**的 ORM 模型对象
>
>    > **`Transient` 瞬时态 → `Pending` 挂起态 → `Persistent` 持久态**
>
> 2. **查询**：**`exec(select())` 直接查出已有记录，自动 Mapper 映射为 ORM 模型对象**并加入 Session 追踪
>
>    > **直接设为 `Persistent` 持久态**

###### Session 内部动作

- **清空 `new` “待插入" 集合**

- **状态机（`_sa_instance_state`）更新**：**从 `Pending` 挂起态 → `Persistent` 持久态**

  > 1. **设置 `pending=False`**
  >
  > 2. **快照备份（`committed_state`）**：
  >
  >    ​	**基于 `dict`（当前数据）**创建一份 “干净快照” **保存到 `committed_state` 属性中**，表示**已有行记录**（**上一次 `flush()` / `commit()` 提交的更新值**）；
  >
  >    ​	后续通过 `<ORM 模型对象>.xxx=yy` **修改属性值**时，**比对是否有被修改过（“脏数据检查”）**，从而生成 UPDATE 语句。
  >
  > 3. **生成主键ID**
  >
  > 4. **设置 `key` 属性为 `(ORM 模型类, 主键ID)`： `identity_map` 集合中所存入的唯一实例**

- **移入身份映射表（Identity Map）**：

  ​	ORM 模型对象被**从 `new` “待插入” 集合 转移到 `identity_map` "已插入" 缓存集合中**，**缓存唯一单例**，表示**已添加**到数据库；

  ​	-- 以 **`(ORM 模型类, 主键ID): <ORM 模型实例>`** 的字典形式存储

  ​	确保**在单Session 中，同一个主键ID 的数据库行记录在内存中只有一个 Python 实例**；

  > 作用：后续使用 **`get()` 查询**时，会**优先去 `identity_map` 集合中查看是否有缓存的记录**，如果有则提取，没有再通过 Mapper 生成对应的 SELECT 语句去数据库中查询，提升查询性能优化。

> ```python
> async def work4():
>  async with AsyncSession(engine) as session:
>      user = User(name="张三", age=25)  # Transient 瞬时态
>      session.add(user)  # Transient 瞬时态 → Pending 挂起态
>      # ✅️ 1. 将 user 数据添加到 "待插入" 集合
> 
>      # 创建一个新的 User 对象，此时处于 Transient(瞬时态) 状态
>      print(session.new)  # 📌 "待插入" 集合
>      # IdentitySet([User(name='张三', age=25, id=None)])
> 
>      await session.flush()  # ✅️ 2. 生成 SQL 语句，将 user 模型实例数据刷入到数据库中
>      # user 状态：Pending 挂起态 → Persistent 持久态
> 
>      print(session.new)  # ✅️ 3. 清空 “待插入” 集合
>      # IdentitySet([])
> 
>      # Pending 挂起态 → Persistent 持久态
>      print(session.identity_map.keys())  # ✅️ 4. 转移到 "已插入" 持久化后的缓存集合
>      # dict_keys([(<class '__main__.User'>, (3,), None)])
> 
>      # 根据主键ID查询，优先去 identity_map 中查找，如果存在，则直接返回，不存在则从数据库中查询
>      print('缓存记录', await session.get(User, user.id))
>      # name='张三' age=25 id=6
> 
>      await session.commit()
> 
>  	# --------------------------
>      # 只要查询成功且有数据，被解析为 ORM 模型后，必然会被加入到 identity_map 集合中
>      result = await session.execute(select(User).where(User.id == 2))
>      user_row = result.scalars().all()
> 
>      print(session.identity_map.keys())  # 查看"已插入" 持久化后的缓存集合
>      # dict_keys([(<class '__main__.User'>, (3,), None), (<class '__main__.User'>, (2,), None)])
> ```
>
> ```python
> from sqlalchemy import inspect
> # 查看 user 模型的状态管理器
> state = inspect(user)
> print(state.pending)  # False：user 模型实例是否已经被插入
> 
> # user （ORM 模型对象）的 "个人档案"（状态管理器）
> user._sa_instance_state = {
>  # 当前 ORM 模型的属性列值
>  'dict': {           # 当前数据
>      'id': 1,
>      'name': '张三',
>      'age': 25
>  },
> 
>  # flush()、commit() 持久化后的值
>  'committed_state': {      # ✅️ 记录快照（上次 flush / commit 提交时的 dict 当前属性值）
>      'id': 1,
>      'name': '张三',
>      'age': 25
>  },
> 
>  "session_id": session, # 与当前 Session 工作单元进行绑定
> 
>  # 状态标识
>  'pending': False,   # ❌️插入成功后修改
> 
>  # Identity Map 存储的键（flush() \ commit() 持久化后）
>  'key': (User, 1)    # ✅️在 Identity Map 身份映射表中的键
> }
> ```

###### 当前状态特点

- **有 Session 关联**：处于全方位追踪下
- **数据库有记录**：且内存数据与数据库数据（在未修改前）保持一致
- **主键必定存在**：即使是自增主键，此时也已被赋值

###### 后续操作

- **`<ORM 模型对象>.xxx=yy` 修改属性**：

  ​	标记为 **"Dirty"（脏数据）**，放入 **`dirty` “待修改” 集合**中，下次 **`flush()\commit()`** 时触发 `UPDATE`

- **`session.delete(obj)`**：

  ​	标记为 **“待删除”**，放入 **`deleted` “待删除” 集合**中，下次**`flush()\commit()`** 时触发 `DELETE`，随后流转为 **Transient** 或 **Detached**

- **`session.close()` 或 `session.expunge(obj)`**：**与当前 Session 断开关联**，流转为 **Detached（游离态）**

##### `Persistent` 持久态（已插入、已修改）

> [!NOTE]
>
> 核心定义：**通过 `<ORM 模型对象>.xxx=xxx` 修改属性**后，（**状态管理器**）**会被标记为 “脏数据”**；
>
> **状态变更：从 `Persistent` 持久态（已插入、未修改）| `Pending` 挂起态 → `Persistent` 持久态（已插入、已修改）**

###### 生成 UPDATE 语句的机制

ORM 模型对象的属性修改机制，涉及到 `identity_map` 和 `dirty` 集合：

- **`identity_map`（身份映射表）—— 数据库的“索引”**
  - **作用**：维护**主键**到**对象实例**的映射关系。它的核心目的是**保证唯一性**——确保同一个Session中，数据库的同一行记录只对应一个Python对象。
  - **用于判断**：当`session.add(obj)`时，ORM去`identity_map`里根据主键查一下。
    - **找到了**，说明是**已有记录**，后续走 UPDATE
    - **没找到**，说明是**新记录**，后续走 INSERT
  - **本质**：它是一个**静态的查找字典**。
- **`dirty` 集合（脏对象集合）—— 变更的“待办清单”**
  - **作用**：维护当前Session中**所有属性发生过变化**且**尚未持久化**的对象引用
  - **用于判断**：当 `session.flush()` 被调用时，ORM**只遍历这个`dirty`集合**，而不会去扫全量 `identity_map`
  - **本质**：它是一个**动态的变更追踪集合**

简而言之，在 `flush()`、`commit()` 时，**先检测 `identity_map` 缓存集合中是否有该 ORM 模型对象**，**没有在代表在数据库中没有对应真实的行记录**，则**生成 INSERT 语句**；反之，则生成 UPDATE 语句。

```python
async def work5():
    # 对尚未持久化的 ORM 模型对象修改属性后，使用新值生成 INSERT 语句
    async with AsyncSession(engine) as session:
        # 这是一个新的对象，在数据库中还没有持久化的真实行记录
        user = User(name="Tom", age=25)
        session.add(user)

        user.name = 'Jack'

        print(session.dirty)  # "待修改" 集合
        # IdentitySet([])

        print(session.identity_map)  # "已插入" 集合
        # IdentitySet([User(name='Tom', age=25, id=1)])

        await session.flush()
        # SQLAlchemy 发现 identity_map 集合中没有该实例，表示这是一个要准备插入的数据，则生成 INSERT 语句

        
    # 对持久化的 ORM 模型对象修改属性，使用新值生成 UPDATE 语句
    async with AsyncSession(engine) as session:
        # 这是一个从数据库中查询出来的对象，在数据库中已经持久化的真实行记录
        result = await session.exec(select(User).where(User.name == "Tom"))
        user = result.first()

        user.name = 'Jack'

        print(session.dirty)  # "待修改" 集合
        # IdentitySet([User(name='Tom', age=25, id=1)])

        print(session.identity_map)  # "已插入" 集合
        # IdentitySet([User(name='Tom', age=25, id=1)])

        await session.flush()
        # SQLAlchemy 发现 identity_map 集合中有该实例，表示这是一个已经插入的数据，则生成 UPDATE 语句
```

这也是为什么 ORM 模型对象修改之后还是 `Persistent` 持久态，因为它本身就是**对现有行记录进行修改**。

> [!IMPORTANT]
>
> 还有一个特点就是：
>
> ​	ORM 模型对象**本质上也是一个 Python 对象**，所以**修改它的属性并不依赖于某个 Session**，而是**在 Session 中 `flush()`、`commit()` 提交持久化**时，**针对于它的状态管理器内部的 `dict` 和 `committed_state` 进行新旧值对比**；
>
> ​	Session 本质上就是一个**管理连接**的**工作单元（Unit Of Work）**，它只**负责与数据库连接通信**，以及**增删改查操作时的性能优化**。
>
> ```python
> async def work9():
>  # 在实例化的时候，就已经创建并绑定了它的状态管理器（_sa_instance_state），可以在任何 Session 中使用
>  user = User(name="张三", age=25)  # 初始化值是 {'name': '张三', 'age': 25}
> 
>  # ✅️ 1. 将 user 添加到该 Session（事务） 中，开始追踪状态变化
>  async with AsyncSession(engine) as session:
>      user.name = '王五'  # ⚠️ 这个 Session 中修改了 user 的 name 属性
> 
>  # ✅️ 2. user 会携带它的状态管理器（已有状态），在另一个 Session（事务） 中继续追踪状态变化
>  async with AsyncSession(engine) as session:
>      print(user.name)  # '⚠️ 王五'：user 的 name 属性被另一个 Session 修改了
> ```

###### **属性拦截机制**（修改通知）

1. 当使用 **`<ORM 模型对象>.xxx=xxx` 修改属性**时，会**触发** ORM 模型对象的 **`__set__`** 魔术方法进行**拦截代理**

2. **通知 Session** ：

   ​	**所有更改同步到（状态管理器）的 `dict` 属性（当前数据）**中，并**设置 `modified=True`** **标记为 “待修改” 的 “脏数据”**

3. **创建一份新数据副本**，**放入到 `dirty` “待修改” 集合中**

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-属性拦截机制.png" style="zoom:60%;" />

> Session 内部动作
>
> - **状态机（`_sa_instance_state`）更新**：
>   - **设置 `modified=True`：标记为 “待修改” 的 “脏数据”**
>   - **同步新数据到 `dict` 属性中**
> - **创建一个新数据副本到 `dirty` “待修改” 集合**（同时**还处于 `identity_map` 缓存集合中**）
>
> ```python
> async def work5():
>     async with AsyncSession(engine) as session:
>         user = User(name="张三", age=25)  # Transient 瞬时态
>         session.add(user)  # Transient 瞬时态 → Pending 挂起态
> 
>         # 修改属性
>         # 1. 同步到 Session 和 状态管理器的 dict 属性
>         # 2. 设置 user.<状态管理器>.modified=True，标记为 “脏数据”
>         user.name = '李四'
>         user.age = 15
> 
>         print(session.dirty)  # 📌 "待修改" 集合
>         # IdentitySet([User(name='李四', age=15, id=1)])
> 
>         await session.flush()  # user 状态：Pending 挂起态 → Persistent 持久态（已插入）
> 
>         print(session.identity_map.keys())  # 查看"已插入" 持久化后的缓存集合
>         # dict_keys([(<class '__main__.User'>, (11,), None)])
> 
>         await session.commit()
> ```
>
> ```python
> from sqlalchemy import inspect
> # 查看 user 模型的状态管理器
> state = inspect(user)
> print(state.modified)  # True：user 模型实例是否准备修改
> 
> # user （ORM 模型对象）的 "个人档案"（状态管理器）
> user._sa_instance_state = {
>     # 当前 ORM 模型的属性列值
>     'dict': {           # ✅️ 当前数据（已修改）
>         'id': 11,
>         'name': '李四',
>         'age': 15
>     },
> 
>     # flush()、commit() 持久化后的值
>     'committed_state': {      # 💡记录快照（上次 flush / commit 提交时的 dict 当前属性值）
>         'id': 11,
>         'name': '张三',
>         'age': 25
>     },
> 
>     # 状态标识
>     'modified': True,   # ✅️ 标记为 待修改的 “脏数据”
>     # 后续 flush() \ commit() 时
>     # 检测到 modified=True，就会拿 dict 当前修改值 与 committed_state 原始快照进行比对（脏数据检查）
> }
> ```

###### 脏数据检查（`flush()` | `commit()`）

当使用 **`flush` 刷入、`commit()` 提交后**，准备**提交修改数据**时：

> Session **遍历 `session.dirty` “待修改” 集合**：
>
> - **提取**出 **`modified=True`** 的 **ORM 模型对象**，开始进行 **“脏数据检查”**：
>
>   根据它们的**状态管理器**的 **`dict`（当前数据） 和 `committed_state`（上一次原始快照）进行新旧值对比**

之后再使用 Mapper 映射器依据**（表结构 + 列映射规则 + 实际数据变更值）**生成 `UPDATE` SQL语句：

```sql
# 最后生成以下 SQL语句
BEGIN; # flush()

-- 一个或多个 UPDATE user SET name = '李四', age = 15... SQL 语句

COMMIT; -- 若执行 commit();
```

一次性发送给数据库去执行。

###### 整体流程

```css
[触发 flush() / commit()]
          │
          ▼
遍历 session.dirty 集合中的所有对象
          │
          ▼
检查每个对象的 _sa_instance_state
          │
          ├─► modified == False ──► 跳过（无需同步）
          │
          └─► modified == True  ──► 开始“脏检查” (Dirty Check)
                                        │
                                        ▼
                     对比 dict (新) 与 committed_state (旧/快照)
                                        │
                         ┌──────────────┴──────────────┐
                         ▼                             ▼
                     【有差异】                     【无差异】
                  生成 UPDATE 语句                  释放状态
               (仅更新变化列: name, age)          modified = False
```

###### 后续动作

> [!NOTE]
>
> `UPDATE` 修改成功后 Session 内部动作：
>
> - **移除并清空 `dirty` “待修改" 集合**
>
> - **状态机（`_sa_instance_state`）更新**：**从 `Persistent` 持久态（未修改） → `Persistent` 持久态（已修改）**
>
>   1. **设置 `modified=False`**
>   2. 设置 **`committed_state` 快照**：表示**上一次 `flush()` / `commit()` 的 `dict` 当前属性值**
>
>   ```python
>   async def work5():
>       async with AsyncSession(engine) as session:
>           user = User(name="张三", age=25)  # Transient 瞬时态
>           session.add(user)  # Transient 瞬时态 → Pending 待定态
>               
>           await session.flush()  # user 状态：Pending 待定态 → Persistent 持久态（已插入）
>               
>           user.name = '李四'
>           user.age = 15
>               
>           print(session.dirty)  # 📌 "待修改" 集合
>           # IdentitySet([User(name='李四', age=15, id=12)])
>               
>           await session.flush()  # ✅️ 1. 生成 UPDATE ... SQL 语句，将修改数据刷入到数据库中
>               
>           print(session.dirty)  # ✅️ 2. 清空 “待修改” 集合
>           # IdentitySet([])
>               
>           print(session.identity_map.keys())  # ✅️ 3. 还处于 "已插入" 持久化后的缓存集合中
>           # dict_keys([(<class '__main__.User'>, (12,), None)])
>               
>           await session.commit() # 更新生效，不写会 ROLLBACK;
>   ```
>
>   ```python
>   from sqlalchemy import inspect
>   # 查看 user 模型的状态管理器
>   state = inspect(user)
>   print(state.modified)  # True：user 模型实例是否准备修改
>               
>   # user （ORM 模型对象）的 "个人档案"（状态管理器）
>   user._sa_instance_state = {
>       # 当前 ORM 模型的属性列值
>       'dict': {           # 当前数据
>           'id': 1,
>           'name': '张三',
>           'age': 25
>       },
>               
>       # flush()、commit() 持久化后的值
>       'committed_state': {      # ✅️ 记录快照（上次 flush / commit 提交时的 dict 当前属性值）
>           'id': 1,
>           'name': '张三',
>           'age': 25
>       },
>               
>       "session_id": session, # 与当前 Session 工作单元进行绑定
>               
>       # 状态标识
>       'modified': False,   # ❌️修改成功后修改
>               
>       # Identity Map 存储的键（flush() \ commit() 持久化后）
>       'key': (User, 1)    # ✅️在 Identity Map 身份映射表中的键
>   }
>   ```

##### `Deleted` 删除态（待删除）

> [!NOTE]
>
> ​	核心定义：通过 **`session.delete(<ORM 模型对象>)` 调用**之后，标记为 **"待删除"**，表示要**删除**这个 ORM 模型对象**在数据库中对应的行记录**。
>
> > [!WARNING]
> >
> > 注意：
> >
> > ​	**要准备 `delete()` 删除的 ORM 模型对象必须要先 `flush()`、`commit()` 插入数据持久化后，才能进行删除**；
> >
> > ​	或者要么就是**直接对从 `exec(select())` 数据库中查出来的数据**进行**删除**。

###### Session 内部动作

- **状态机（`_sa_instance_state`）更新**：

  1. **设置 `deleted=True`：从 `Persistent` 持久态 → `Deleted` 删除态**

- **加入追踪集合**：

  ​    ORM 模型对象**从 `identity_map` 集合中 →（移除、转移）→  `deleted` “待删除” 集合**中；表示要**准备 `DELETE` 删除一条行记录数据**。

> ⚠️注意点：被**删除后的 ORM 模型对象依然能操作属性**，但是**不会被 Session 追踪记录，不会影响到数据库**。

```python
async def work6():
    async with AsyncSession(engine) as session:
        user = User(name="张三", age=25)  # Transient 瞬时态
        session.add(user)  # Transient 瞬时态 → Pending 挂起态

        # 必须要先 flush() 插入后，转为 Persistent 持久态，才能进行删除
        await session.flush()  # user 状态：Pending 挂起态 → Persistent 持久态（已插入）
	
    	# ----------------
        print(session.identity_map.keys())  # 查看 "已插入" 持久化后的缓存集合
        # dict_keys([(<class '__main__.User'>, (14,), None)])

        await session.delete(user)  # ✅️ 1. user 标记为 "待删除"

        # Persistent 持久态 → Deleted 删除态
        print(session.deleted)  # 📌 "待删除" 集合
        # IdentitySet([User(name='张三', age=25, id=14)])
        
        await session.commit()
        
        # user.name = '王五' # 这是 Python 层面的，依然能操作，但是不会影响到数据库，需要额外注意！
```

```python
from sqlalchemy import inspect
# 查看 user 模型的状态管理器
state = inspect(user)
print(state.deleted)  # True：user 模型实例是否已经被删除

# user （ORM 模型对象）的 "个人档案"（状态管理器）
user._sa_instance_state = {
    ...
    
    # 状态标识
    'deleted': True,   # ✅️ 标记为 “待删除”
    
    ...
}
```

###### 删除过程

当使用 **`flush` 刷入、`commit()` 提交后**，准备**删除一条数据**时：

1. Session **遍历 `session.deleted` “待删除” 集合**
2. **提取**出 **`deleted=True`** 的 **ORM 模型对象** 以及它的**主键ID**

之后再使用 Mapper 映射器依据**（表结构 + 列映射规则 + 实际数据变更值）**生成 `DELETE` SQL语句：

```sql
# 最后生成以下 SQL语句
BEGIN; # flush()

-- 一个或多个 DELETE FROM user WHERE id = ?... SQL 语句

COMMIT; -- 若执行 commit();
```

一次性发送给数据库去执行。

> [!NOTE]
>
> `DELETE` 修改成功后 Session 内部动作：
>
> - **移除并清空 `deleted` “待删除" 集合**
>
> - **从 `identity_map` 集合中移除**，**不再追踪**
>
> - **ORM 模型对象本身**：仍然存在于内存中，但状态变为 **`Detached`（游离态）**，但**后续不可通过 `add()/merge()` 再次绑定**
>
>   ```python
>   async def work6():
>       async with AsyncSession(engine) as session:
>           user = User(name="张三", age=25)  # Transient 瞬时态
>           session.add(user)  # Transient 瞬时态 → Pending 挂起态
>               
>           # 必须要先 flush() 插入后，转为 Persistent 持久态，才能进行删除
>           await session.flush()  # user 状态：Pending 挂起态 → Persistent 持久态（已插入）
>               
>       	# ----------------
>           print(session.identity_map.keys())  # 查看 "已插入" 持久化后的缓存集合
>           # dict_keys([(<class '__main__.User'>, (14,), None)])
>               
>           await session.delete(user)  # ✅️ 1. user 标记为 "待删除"
>           # Persistent 持久态 → Deleted 删除态
>               
>           print(session.deleted)  # 📌 "待删除" 集合
>           # IdentitySet([User(name='张三', age=25, id=14)])
>               
>           # ✅️ 2. 生成 DELETE ... SQL 语句，将要删除的数据刷入到数据库中
>           await session.flush()
>               
>   		# -------------------
>           print(session.deleted)  # ✅️ 3. 清空 “待删除” 集合
>           # IdentitySet([])
>               
>           print(session.identity_map.keys())  # ✅️ 4. 从 identity_map “已插入” 集合中移除
>           # dict_keys([])
>               
>           await session.commit()
>               
>           state = inspect(user) # 查看 user 的状态管理器
>           print(user.detached) # True 游离态
>               
>           # session.add(user) # ❌️ 报错：Instance '<User at 0x206d76801b0>' has been deleted.
>   ```

##### `Detached` 游离态（已分离）

> [!NOTE]
>
> 当 Session 调用以下方法时：
>
> - **`session.close()`（关闭 Session）**
> - **`session.expunge(<ORM 模型对象>)`（显式分离某个 ORM 模型对象）**
>
> 位于**该 Session中，在数据库中有对应行记录（`Persistent` 持久态）**的 **ORM 模型对象**就会**转为 `Detached` 游离态**
>
> 核心含义：该 ORM 模型对象**没有与任何 Session 产生关联，不再被追踪**，但**保留**了它的**状态管理器 `_sa_instance_state`**，后续可通过 **`session.merge()` 重新绑定到另一个 Session** 中，**基于现有记录再次被 Session 追踪**。
>
> > [!IMPORTANT]
> >
> > 状态流转：
> >
> > - **新 `add()` 数据**：**`Transient` 瞬时态 → `Pending` 挂起态（中转站）→ `Persistent` 持久态 → `Detached` 游离态** 
> > - **`exec()` 已有数据**：**`Persistent` 持久态 → `Detached` 游离态**

###### Session 内部动作

- **状态机（`_sa_instance_state`）更新**：
  1. **设置 `detached=True`：从 `Persistent` 持久态 → `Detached` 游离态**
  2. **清空 `session_id`：断开与当前 Session 的关联**
  3. **清空 `key`：断开与 `identity_map` 缓存集合的关联** 
  4. **保留主键ID、`dict`、`committed_state`** ...等**一些历史记录的属性**
- **从 `identity_map` 缓存集合中彻底移除**

> ⚠️注意点：**修改 `Detached` 态对象的属性，不会影响 Session，也不会生成任何 SQL，因为 Session 已经彻底“遗忘”了这个对象。**

> 分为 2 种情况：
>
> - **`session.close()`（Session 释放/断开连接）**
>
>   ```python
>   async def work15():
>       # 在外部创建的 user 实例，默认处于 Transient 瞬时态，方便被其他 Session 共享引用
>       user = User(name="张三", age=25)
>   
>       async with AsyncSession(engine) as session:
>           # 将 user 添加到该 Session 中，开始追踪状态变化
>           session.add(user)  # Transient 瞬时态 → Pending 待定态
>   
>           # 必须先 flush 、commit() 插入、持久化后，才能进行分离操作，否则就是一个普通的 Python 对象
>           await session.flush()
>   
>           await session.close()
>           # ✅️ 1. Session 断开/释放数据库连接
>           # user 状态： Persistent 持久态 → Detached 游离态
>   
>           # 清空 identity_map 集合（session.__dict__ 缓存中的，离开 with 代码块就会被释放）
>           print(session.identity_map.keys())  # dict_keys([])
>   
>           # ⚠️ 后续再操作 user，无法再追踪 user 状态变化
>           user.name = "李四"
>           print(user)  # name='李四' age=25 id=110123 （更新了状态管理器的值）
>   
>           print(session.dirty)  # ❌️ 对象从 dirty 集合中移除，修改不会被持久化到数据库
>           # IdentitySet([])
>   
>           await session.commit()  # ❌️ 不会再发送 COMMIT;，所以 user 的更新不会影响到数据库
>   
>           # await session.refresh(user)  # ❌️ 会报错，因为已经无法追踪 user 状态变化了
>   
>           print(user)  # ⚠️ name='李四' age=25 id=110123 （还是当前内存中状态管理器的值）
>   ```
>
> - **`session.expunge(<ORM 模型对象>)`（显式分离某个 ORM 模型对象）**
>
>   ```python
>   async def work7():
>       async with AsyncSession(engine) as session:
>           # 直接从数据库中查询，Mapper 映射为 对应 ORM 模型对象，直接设为 Persistent 持久态
>           result = await session.execute(select(User).where(User.id == 13))
>           user = result.scalars().first()
>               
>           print(user.model_dump())  # {'name': '李四', 'age': 15, 'id': 13}
>               
>           print(session.identity_map.keys())  # 查看 "已插入" 持久化后的缓存集合
>           # dict_keys([(<class '__main__.User'>, (13,), None)])
>               
>           # ✅️ 1. 将 user 从当前 Session 中移除，Persistent 持久态 → Detached 游离态
>           session.expunge(user)
>               
>           # ✅️ 2. 从 identity_map “已插入” 集合中删除
>           print(session.identity_map.keys())  # dict_keys([])
>   ```
>
> 与之绑定的状态管理器内部状态：
>
> ```python
> from sqlalchemy import inspect
> # 查看 user 模型的状态管理器
> state = inspect(user)
> print(state.detached)  # True：user 模型实例是否已经从 Session 中移除
> 
> # user （ORM 模型对象）的 "个人档案"（状态管理器）
> user._sa_instance_state = {
>     # 当前 ORM 模型的属性列值
>     'dict': {           # ✅️ 保留，当前数据
>         'id': 13,
>         'name': '李四',
>         'age': 15
>     },
> 
>     # flush()、commit() 持久化后的值
>     'committed_state': {      # ✅️ 保留，记录快照（上次 flush / commit 提交时的 dict 当前属性值）
>         'id': 1,
>         'name': '张三',
>         'age': 25
>     },
> 
>     "session_id": None, # ❌️ 断开与 Session 的关联
> 
>     # 状态标识
>     'detached': True,   # ✅️ 标记为 “已分离”
> 
>     # Identity Map 存储的键（flush() \ commit() 持久化后）
>     'key': None    # ❌️ 断开与 identity_map 集合内唯一实例的关联
> }
> ```

###### 当前状态特点

- **无 Session 关联**：它是一个自由的 Python 对象
- **数据库有记录**：数据库里有对应的行，但内存中的对象无法保证是最新的（可能被其他事务修改了）
- **无变更追踪 / 惰性加载失效**：此时修改属性不会引发数据库行为；如果尝试访问尚未加载的关联属性（Lazy Loading），会抛出经典的 `DetachedInstanceError` 异常

###### `merge()` 重新绑定

> [!NOTE]
>
> 可以理解为**一个 ORM 模型对象**在**多个 Session 工作单元之间流转**

​	可以使用 **`session.merge(<ORM 模型对象>)`** **重新将其绑定到另一个 Session 中**，基于 ORM 模型对象内部的**状态管理器（现有状态记录）继续开始被 Session 追踪**，流转回 **`Persistent`（持久态）或 `Pending`（挂起态）**。

- **`Pending`（挂起态）**：ORM 模型对象还**未被插入到数据库中持久化**，**必须使用 `session.add()` 重新追踪**
- **`Persistent`（持久态）**：ORM 模型对象**已经在数据库中持久化**

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-状态管理器形象比喻3.png" style="zoom:55%;" />

```python
async def work18():
    # 在实例化的时候，就已经创建并绑定了它的状态管理器（_sa_instance_state），可以在任何 Session 中使用
    user = User(name="张三", age=25)  # 初始化值是 {'name': '张三', 'age': 25}

    # ✅️ 1. 将 user 添加到该 Session（事务） 中，开始追踪状态变化
    async with AsyncSession(engine) as session:
        session.add(user)  # Transient 瞬时态 → Pending 待定态

        user.name = '王五'  # ⚠️ 这个 Session 中修改了 user 的 name 属性

        session.expunge(user)  # ❌️ 将 user 从该 Session 中分离出去
        # user 状态：Persistent 持久态 → Detached 游离态

    # ✅️ 2. user 会携带它的状态管理器（已有状态），在另一个 Session（事务） 中继续追踪状态变化
    async with AsyncSession(engine) as session:
        await session.merge(user)  # 将 user 模型对象合并到当前 Session 中使用
        session.add(user)  # ✅️ 重新添加到该 Session 中，开始追踪状态变化
        # 💡user 状态：Detached 游离态 → Pending 待定态

        print(user.name)  # '⚠️ 王五'：user 的 name 属性被另一个 Session 修改了

        await session.flush()  # user 状态：Pending 待定态 → Persistent 持久态（已插入）

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (26,), None)])

        await session.refresh(user)  # 数据库中生效了，最新的值

        print(user.model_dump())  # {'name': '王五', 'age': 25, 'id': 26}

        await session.commit()  # 更改生效
```

##### 核心总结

| **状态**                | **存在于 Session 中？** | **存在于数据库中？** | **核心触发动作**                                             | 后续动作                                                     |
| ----------------------- | ----------------------- | -------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **`Transient` (瞬时)**  | ❌                       | ❌                    | **`User()` 实例化（任意位置）**                              | **`session.add()` 追踪**<br />**`user.xx=yy` 修改属性**      |
| **`Pending` (挂起)**    | ✅️                       | ❌                    | **`session.add(obj)`**                                       | **`user.xx=yy` 修改属性**                                    |
| **`Persistent` (持久)** | ✅️                       | ✅️                    | **`session.commit()` 提交<br />`session.flush()` 提前刷入<br />`exec(select())` 查询返回**<br /> | **`session.refresh()` <br />修改后获取新值**<br />**`session.delete()` 删除** |
| **`Detached` (游离)**   | ❌                       | ✅️                    | **`session.close()` 释放连接 <br />`session.expunge()` 显式分离** | **`session.add()` <br />`session.merge()`<br />重新绑定**    |

#### 整体流程

###### 形象比喻

> [!NOTE]
>
> 形象比喻：
>
> - **Session 工作单元**：公司单位
> - **ORM 模型实例**：员工
>   - 入职方式：
>     - 校招：**`add()` 新增一条记录（新员工）**
>     - 社招：**`exec(select())` 直接从数据库中查询现有行记录（老员工）**
>
> - **状态管理器**：每个员工的个人工作记录档案

###### 整体流程

1. **ORM 模型开始被 Session 追踪状态变更（`add()` \ `select()`）**：

   ​	无论员工是通过校招、还是社招，只要员工入职后**（ORM 模型实例化）**就会建立个人档案（`_sa_instance_state`）。员工正式进入公司管辖后**（`add()` 或 `select()`）**，公司才能实时记录他每天的工作痕迹（**状态变更追踪机制**）。

   ****

2. **状态记录提交持久化（`flush` \ `commit`）**：

   ​	直到每次员工下班**（`flush` \ `commit`）**时，都需要将每天的工作记录上传到公司单位的云服务器上**（根据 ORM 模型的增删改操作，把状态变更记录发送到数据库中持久化）；**

   ​	后续再查询时，就从云服务器上寻找同步到当天的工作记录档案中即可**（从数据库中查询现有行记录映射为 ORM 模型）**。

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-状态管理器形象比喻1.png" style="zoom:55%;" />

   ****

3. **撤销更新/状态记录回滚（`rollback()`）：**

   ​	当公司今天运行发生异常，管理层下令今天的工作全部作废，启动回滚**（Session 内部发生异常、执行 `rollback` 回滚）**：

   - 上司责令开除新员工，退回到拿 Offer 状态（试用期没过），并让其重新做技能面试

     ​	（**`add()` 新添加的 ORM 模型实例从 `Pending` 挂起态 退化为 `Transient` 瞬时态**，ORM 模型实例 **取消被 Session 追踪，需重新 `add()` 加入，再次开启追踪**）

   - 老员工（**从数据库中查询的现有行记录，始终被 Session 追踪，除非 `delete()` 删除**）：

     - 老员工则将当天的个人工作记录全部抹除，重新开始

       **（`flush` 刷入的更新记录被回滚到原始状态，ORM 模型内部值被改回，状态不变，依然为 `Persistent` 持久态）**

     - 若某些老员工已经将个人工作记录上传到云服务器上，则没办法了，只能继续运行项目

       **（已经 `commit()` 提交的行记录无法被 `rollbak` 回滚，ORM 模型状态不变，依然为 `Persistent` 持久态）**

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-状态管理器形象比喻2.png" style="zoom:55%;" />

   ****

4. **Session 释放连接 \ 显式分离（`close()` / `expunge()`）**：

   ​	若公司单位倒闭**（`session.close()`）**，或者员工主动离职**（`session.expunge(<ORM 模型实例>)`）**，则遣散所有员工；

   ​	虽然员工已经不属于这家公司了，但是每个员工的个人工作记录档案还拿在手里的，只不过更改无法上传到云服务器上

   ​	员工失业后，可以入职到其他的公司单位去工作，新公司可以通过 `merge()` 合并接收这位**带有历史档案**的老员工，将其重新关联到新公司的会话中，**无缝重新开始追踪状态变更**。

   ​	**（Session 会话关闭后，ORM 模型状态变为 `Detached` 游离态，但它们的 `_sa_instance_state` 状态管理器依然存在，只不过状态变更无法再通过 Session 发送给数据库了；但是其他 Session 可以通过 `add()` 或 `merge()` 合并 `Detached` 游离态的 ORM 模型对象关联到另一个 Session 会话中，重新开始追踪状态变更记录）**

   <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-状态管理器形象比喻3.png" style="zoom:55%;" />

### 整体事务核心流程

```css
[ 创建 AsyncSession 实例 ]
       │
       ▼
[ session.begin() / BEGIN(implicit); 自动隐式事务开始 ]
       │
       ├─► 1. 获取数据库连接（从连接池）
       ├─► 2. 发送 BEGIN 命令到数据库
       └─► 3. 创建本地"工作区"（Identity Map 身份映射表 + ORM 模型对象状态变更追踪）
       │
       ▼
[ 执行 ORM 操作（增删改查）]
       │
       ├─► 1. 对象状态管理：
       │     • Transient（临时）→ Pending（待持久化）
       │     • Persistent（持久化）→ Dirty（已修改）
       │     • Deleted（已删除）标记
       │
       ├─► 2. 变更收集（Unit of Work）：
       │     • 记录所有待执行的 INSERT/UPDATE/DELETE
       │     • 按依赖关系排序（先插入主表，再插入子表）
       │     • 缓存在内存中，**不立即发送到数据库**
       │
       ├─► 3. 数据库层面（异步执行）：
       │     • 如果是 flush()：立即生成SQL并执行
       │     • 如果是查询（select）：立即执行，但能看到本事务的未提交变更
       │     • WAL日志写入、Undo Log生成（由数据库处理）
       │
       └─► 4. 对象状态同步：
            • 获取数据库生成的主键ID回填到对象
            • 更新对象的版本号（乐观锁）
       │
       ▼
[ flush() 或 自动flush触发 ] （可选阶段）
       │
       ├─► 1. 将内存中的变更转换为SQL语句
       ├─► 2. 批量发送到数据库（减少网络往返）
       ├─► 3. 数据库执行：WAL写入、索引更新、约束检查
       └─► 4. 如有错误 → 抛异常（可回滚）
       │
       ▼
[ commit() / 退出 session.begin() 上下文 ]
       │
       ├─► 1. 自动调用 flush()（如果还没flush）
       ├─► 2. 发送 COMMIT 命令到数据库
       ├─► 3. 数据库层面：
       │     • 强制fsync WAL到磁盘
       │     • 事务状态从Active变为Committed
       │     • 标记Undo Log为可清理
       │
       ├─► 4. 客户端收到成功响应
       ├─► 5. 对象状态变为 Detached（游离态）
       └─► 6. 清空变更追踪记录
       │
       ▼
[ 后台清理（数据库层面）]
       │
       └─► 数据库的Purge线程异步清理Undo Log
            • 当没有其他事务需要读取旧版本时
            • 物理删除Undo Log释放空间
       │
       ▼
[ 退出 async with session 上下文 ]
       │
       ├─► 1. 如果未commit → 自动rollback
       ├─► 2. 关闭数据库连接（归还连接池）
       ├─► 3. 清空Identity Map缓存
       └─► 4. 释放Session占用的内存资源
```

```python
async with AsyncSession(engine) as session:
    async with session.begin():
        # ===== 阶段1：内存操作 =====
        user = User(name="Alice")  # Transient状态
        session.add(user)          # Pending状态，在内存中
        
        # 此时：没有SQL发送到数据库
        # 数据库事务已开启（BEGIN已发送）
        # WAL日志为空（因为没SQL执行）
        
        # ===== 阶段2：查询触发flush =====
        # 查询前自动flush（默认），发送INSERT到数据库
        result = await session.exec(select(User).where(User.name == "Alice"))
        
        # 此时：SQL已执行
        # WAL已写入（数据库层面）
        # 但未COMMIT，数据对其他会话不可见
        
        # ===== 阶段3：多个变更累积 =====
        session.add(Post(title="Hello", user=user))
        session.add(Comment(content="Nice!", post=post))
        # 所有变更都在内存中排序和组织
        
        # ===== 阶段4：手动flush强制发送 =====
        await session.flush()  # 发送所有待执行的SQL
        
        # ===== 阶段5：自动提交 =====
        # 退出with块 → 自动COMMIT
        # 所有变更持久化
```

## 数据持久化操作

- 在 Session 会话空间中， Pydantic 模型同时具备 **“双重身份”**，即是 Pydantic 模型，又是 SQLAlchemy ORM 模型。

核心要点：Pydantic 负责**数据校验**，SQLAlchemy 负责**状态追踪**，而 SQLModel 把这两者**缝合**在了一起。

状态管理：

| **状态**                | **存在于 Session 中？** | **存在于数据库中？** | **核心触发动作**                                             | 后续动作                                                     |
| ----------------------- | ----------------------- | -------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **`Transient` (瞬时)**  | ❌                       | ❌                    | **`User()` 实例化（任意位置）**                              | **`session.add()` 追踪**<br />**`user.xx=yy` 修改属性**      |
| **`Pending` (挂起)**    | ✅️                       | ❌                    | **`session.add(obj)`**                                       | **`user.xx=yy` 修改属性**                                    |
| **`Persistent` (持久)** | ✅️                       | ✅️                    | **`session.commit()` 提交<br />`session.flush()` 提前刷入<br />`exec(select())` 查询返回**<br /> | **`session.refresh()` <br />修改后获取新值**<br />**`session.delete()` 删除** |
| **`Detached` (游离)**   | ❌                       | ✅️                    | **`session.close()` 释放连接 <br />`session.expunge()` 显式分离** | **`session.add()` <br />`session.merge()`<br />重新绑定**    |

核心过程：

1. 在 **`Session()` 工作单元**中，先**在内存中实时记录「ORM 模型对象（行记录）」的所有属性变更（增删改查）**
2. 在**合适的时机**（即 **`flush` 刷新、`commit()` 提交、`rollback` 回滚时**）时
3. **系统会依据这些变更记录**，**结合 Mapper 映射器 + `__table__` 表结构**对象**自动依次生成对应的 SQL 语句（`INSET\UPDATE\DELETE`...）**并**一次性批量发送**给数据库执行

### 数据更新

> [!IMPORTANT]
>
> **`Transient`（瞬时态）**：
>
> - 使用 **`<ORM 模型对象>()` 实例化创建**一个 **ORM 模型对象实例（行记录）**，该对象即处于 **`Transient`（瞬时态）**。
>
> 在**未被 `session.add()` 追踪之前**，此时它还**只是一个有点特殊（自带状态管理器）的 Python 对象**，**无任何 Session 关联**

#### `add()`、`add_all()` 插入数据（开启追踪）

##### 核心概念

​	SQLAlchemy 提供了 **`add()`、`add_all()` 方法**用于**添加 ORM 模型对象到 Session 工作单元中开始追踪状态变更**，以便后续 **`commit()` / `flush()`** 时**生成 `INSERT...` SQL 语句**插入到数据库中。

###### 核心作用

1. 将**一个或多个** ORM 模型对象（**自带状态管理器的普通 Python 对象**）**注册**到 **Session 工作单元中**
2. **开始被 Session 追踪它的（状态管理器）属性变化（`Transient` 瞬时态 → `Pending` 挂起态）**
3. 在**下一次 `commit` 或 `flush`** 时，**生成 SQL语句** 将其**同步到数据库**进行**持久化**（**`Pending` 挂起态 → `Persistent` 持久态**）

> 额外作用：**在 `flush()` 或 `commit()` 时**，会**为 ORM 模型对象的状态管理器**中生成一份**原始快照（`committed_state`）**，用于**后续修改属性时进行新旧值对比（“脏数据检查”）**。

##### 基本语法

- **`session.add(<ORM 模型对象>)`：注册单个并被 Session 追踪、生成单个 `INSERT` 插入** 
- **`session.add_all([<ORM 模型对象>,...])`：批量注册并被 Session 追踪、生成批量 `INSERT` 插入**

```python
async with AsyncSession(enine) as session:
    # 添加单个并追踪
    user = User(name="Jack", age=24) # ❌️ 未被 Session 追踪
    session.add(user) # ✅️ 已被 Session 追踪
    
    # 添加多个并追踪
    users = [	# ❌️ 未被 Session 追踪
        User(name="Jack", age=24),
        User(name="Jack", age=24),
        User(name="Jack", age=24),
    ]
    session.add(users) # ✅️ 已被 Session 追踪
    
    await session.commit() # 更新生效
```

###### 关于 主键ID 的生成

核心概念：

- 在**未 `flush()`、`commit()` 持久化之前**，如果 ORM 模型实例的**主键ID 是自增列**，则为 **None**，否则为**有值**；

- 直到**真正 `flush()`、`commit()` 持久化插入到数据库之后**，SQLAlchemy 会**自动将数据库生成的主键ID 赋值给 ORM 模型实例对应的主键属性**

> 通过 **`RETURNING` 或 `lastrowid`** 等方式**获取新生成的主键**，并**填充到 ORM 模型对象中**
>
> ```python
> INSERT INTO user_account (name, fullname) VALUES (?, ?) RETURNING id
> ```

```python
async with AsyncSession(enine) as session:
    # 添加单个并追踪
    user = User(name="Jack", age=24) # ❌️ 未被 Session 追踪
    session.add(user) # ✅️ 已被 Session 追踪
    
    print(user.id) # None ❌️ 尚未持久化（flush\commit），主键ID（自增列）还为 None
    
    # 持久化后
    # await session.flush() 	# 提前生成 BEGIN; INSERT... 语句
    await session.commit()  # 一次性生成 BEGIN; INSERT...; COMMIT; 语句
    # 生成 INSERT INTO user(id, name, age) VALUES ('Jack', 24) RETURNING user.id ✅️ 此时将生成的主键ID返回
    
    print(user.id) # 1 ✅️ Session 将数据库 RETURNING 生成并返回的主键ID 注入到 user.id 属性中
```

###### 关于 `add_all()` 批量添加

核心要点：**`session.add_all()` 会遍历 `users` 数据源列表**并逐个**通过 Mapper 映射生成 `INSERT` SQL 语句**；

> [!NOTE]
>
> ​	一旦 **`flush()` 或 `commit()` 持久化后**，SQLAlchemy 会将 `users`（列表）中的**每个元素（ORM 模型对象）逐个添加到 Session 内部的 `identity_map` （身份映射表）集合中**，并**赋予数据库生成的对应主键ID**。
>
> ​	后续还可以通过 **变量** 或 **`列表[0]` 索引** 的形式**操作具体的 ORM 模型对象属性的修改**。

不同的写法：

- **定义多个变量接收**：通过 **`变量.xxx=yyy`** 的形式**访问具体的 ORM 模型对象**，并进行**属性修改**

  注意点：若使用**多个变量来接收每个 ORM 模型**，必须**保证每个变量的名称都不一致，否则 `identity_map` 无法识别**。

  ```python
  async def work2():
      # 本质上是一个会话连接，可以开启多个事务（隐式事务）
      async with AsyncSession(bind=engine) as session:
          # 实例化 ORM 模型（❌️未被 Session 追踪）
          user = User(name="Tom", age=18)
          user2 = User(name="Tom", age=18)
          user3 = User(name="Tom", age=18)
          user4 = User(name="Tom", age=18)
          user5 = User(name="Tom", age=18)
  
          print(user.id, user2.id, user3.id, user4.id, user5.id)
          # None None None None None
  
          # ✅️批量添加并开启追踪
          # 将 Session 中所有待插入的 ORM 模型插入到数据库中（执行 INSERT 语句）
          session.add_all([user, user2, user3, user4, user5])
  
          await session.commit() # 一次性生成 BEGIN; INSERT...; COMMIT; 语句
  
          # 持久化后，SQLAlchemy 会自动为 ORM 模型赋予数据库生成的主键 ID（自增列）
          print(user.id, user2.id, user3.id, user4.id, user5.id)  # 33 34 35 36 37
          
          
          # 💡 ------- 修改属性 ------
          user.name = 'Jack' # 标记 user 模型对象为 "待修改"
          
          print(session.dirty) # "待修改" 集合
          # IdentitySet([User(name='Jack', age=18, id=33)]) # 💡 存储被修改属性值之后的 ORM 模型对象
  
          await session.commit()
  ```

- **列表形式**：通过 **`列表[0].xxx=yyy` 索引**的形式**访问具体的 ORM 模型对象**，并进行**属性修改**

  ```python
  async def work3():
      async with AsyncSession(bind=engine) as session:
          users = [
              User(name="Tom", age=18),
              User(name="Tom", age=18),
              User(name="Tom", age=18),
              User(name="Tom", age=18),
          ]
  
          # 批量添加
          session.add_all(users)
  
          # ❌️ 尚未持久化，主键ID还未生成
          for user in users:
              print(user.id)  # None None None None
  
          await session.flush()  # 提前发送 SQL语句 持久化
  
          # 💡 赋予数据库生成的主键 ID（自增列）
          for user in users:
              print(user.id)  # 1 2 3 4
  
          # 💡 将 users 列表的每个元素（ORM 模型对象）逐个添加到 “已插入“ 缓存集合中
          print(session.identity_map.keys())
          # dict_keys([(<class '__main__.User'>, (50,), None), (<class '__main__.User'>, (53,), None), (<class '__main__.User'>, (52,), None), (<class '__main__.User'>, (51,), None)])
  
          # 💡----------修改属性----------
          users[0].age = 15  # 修改具体的 ORM 模型，标记为 “待修改”
  
          print(session.dirty)  # “待修改” 集合
          # IdentitySet([User(name='Tom', age=15, id=50)])
          
          await session.commit()
  ```

##### 示例

```python
class User(SQLModel, table=True):
    ...

async def work():
    async with AsyncSession(bind=engine) as session:
        # 实例化 ORM 模型，经过 Pydantic 校验处理后，创建并绑定一个状态管理器（_sa_instance_state）
        user = User(name="Tom", age=18) # ❌️ 未被 Session 追踪（Transient 瞬时态）
        
        # 添加到 Session 中，标记为 “待插入”（Pending 挂起态）
        session.add(user) # ✅️ 开始被 Session 追踪状态
        
        print(user.id) # None 未持久化前，主键ID（自增列）还是空的
        
        # 生成 INSERT ... SQL 语句发送给数据库持久化存储（Persistent 持久态）
        await session.flush() # 或者 await session.commit()
        
        # 持久化后，SQLAlchemy 会自动为 ORM 模型赋予数据库生成的主键 ID（自增列）
        print(user.id) # 1
        

async def work2():
    # Session 本质上是一个会话连接，可以开启多个事务（exec \ execute 也会开启一个隐式事务）
    async with AsyncSession(bind=engine) as session:
        # 实例化 ORM 模型（❌️未被 Session 追踪）
        user = User(name="Tom", age=18)
        user2 = User(name="Tom", age=18)
        user3 = User(name="Tom", age=18)
        user4 = User(name="Tom", age=18)
        user5 = User(name="Tom", age=18)

        print(user.id, user2.id, user3.id, user4.id, user5.id)
        # None None None None None

        # ✅️批量添加并开启追踪
        # 将 Session 中所有待插入的 ORM 模型插入到数据库中（执行 INSERT 语句）
        session.add_all([user, user2, user3, user4, user5])

        await session.commit() # 一次性生成 BEGIN; INSERT...; COMMIT; 语句

        # 持久化后，SQLAlchemy 会自动为 ORM 模型赋予数据库生成的主键 ID（自增列）
        print(user.id, user2.id, user3.id, user4.id, user5.id)  # 33 34 35 36 37
```

###### 内部状态流转

```python
async def work():
    async with AsyncSession(bing=engine) as session:
        user = User(name="Tom", age=18) # ❌️ 未被 Session 追踪（Transient 瞬时态）
        
        session.add(user) # ✅️ 开始被 Session 追踪状态（Pending 挂起态）
        
        await session.flush() # 提前生成 BEGIN; INSERT... 语句
        # 💡持久化后，添加一份唯一实例到 Session 内部的 identity_map 集合中（Persistent 持久态）
        
        print(session.identity_map.keys())
        # dict_keys([User(id=1, name=Tom, age=18),])
        
        await session.commit() # 发送 COMMIT; 更新生效
```

#### `<ORM 模型>.xx=yy` 修改数据

> [!IMPORTANT]
>
> 核心概念：
>
> ​	**通过 `<ORM 模型实例>.xx=yy` 的形式**进行**属性更改**之后，后续再**经过被 Session 追踪之后**，执行 **`flush()` 、`commit()` 持久化**时；
>
> ​	通过**属性拦截机制**进行 **“脏数据” 比对**（**当前修改的值（`dict`）**与**上一次提交的原始快照值（`committed_state`）**，进行**新旧值差异比对**），最后生成对应的 **UPDATE** 语句。

##### 基本语法

> [!WARNING]
>
> 前提：**只有在数据库中持久化、有行记录**的 ORM 模型对象：
>
> - **`flush`、`commit()` 持久化插入数据库之后的 ORM 模型对象**
> - **`exec(select())` 直接从数据库中查询出现有行记录，并映射成对应的 ORM 模型对象**
>
> 在**经过 `<ORM 模型实例>.xxx=yyy` 修改属性后**，**才会生成 UPDATE 语句**，表示为**对数据库中的某条行记录进行修改**。
>
> 反之，**如果是一个新增的 `User()` 新记录，则是生成一个 `INSERT` 语句**。

```python
async def work6():
    # 对尚未持久化的 ORM 属性对象修改属性后
    # 必须先 flush()/commit() 插入数据，再修改属性，才能生成 UPDATE 语句
    async with AsyncSession(engine) as session:
        user = User(name="Tom", age=25)  # ❌️ 未被 Session 追踪
        session.add(user)  # ✅️ 开始被 Session 追踪

        await session.flush()  # 持久化，生成 INSERT 语句，并返回主键ID

        user.name = 'Jack'
        # 💡触发属性拦截机制，通知 Session，标记为 “脏数据”（待修改）

        await session.flush()  # 生成 UPDATE 语句，对现有行记录进行修改

        print(user)
        # ✅️ 旧值：{id: None, 'name':'Tom', age: 25}  -->  新值：{id: 1, 'name':'Jack', age: 25}
        
        await session.commit()

    # 对于已经持久化的 ORM 属性对象，修改属性后，直接生成 UPDATE 语句（对现有行记录进行修改）
    async with AsyncSession(engine) as session:
        # 这是一个从数据库中查询出来的对象，在数据库中已经持久化的真实行记录
        result = await session.exec(select(User).where(User.name == "Tom"))
        user = result.first()  # ✅️ 已被 Session 追踪

        print(user)  # 旧值：{id: 1, 'name':'Tom', age: 18}

        user.age = 75

        await session.flush()  # 生成 UPDATE 语句，对现有行记录进行修改

        print(user)
        # ✅️ 旧值：{id: None, 'name':'Tom', age: 25}  -->  新值：{id: 1, 'name':'Tom', age: 75}
        
        await session.commit()
```

###### 生成 UPDATE 语句的机制

ORM 模型对象的属性修改机制，涉及到 `identity_map` 和 `dirty` 集合：

- **`identity_map`（身份映射表）—— 数据库的“索引”**
  - **作用**：维护**主键**到**对象实例**的映射关系。它的核心目的是**保证唯一性**——确保同一个Session中，数据库的同一行记录只对应一个Python对象。
  - **用于判断**：当`session.add(obj)`时，ORM去`identity_map`里根据主键查一下。
    - **找到了**，说明是**已有记录**，后续走 UPDATE
    - **没找到**，说明是**新记录**，后续走 INSERT
  - **本质**：它是一个**静态的查找字典**。
- **`dirty` 集合（脏对象集合）—— 变更的“待办清单”**
  - **作用**：维护当前Session中**所有属性发生过变化**且**尚未持久化**的对象引用
  - **用于判断**：当 `session.flush()` 被调用时，ORM**只遍历这个`dirty`集合**，而不会去扫全量 `identity_map`
  - **本质**：它是一个**动态的变更追踪集合**

简而言之，在 `flush()`、`commit()` 时，**先检测 `identity_map` 缓存集合中是否有该 ORM 模型对象**，**没有在代表在数据库中没有对应真实的行记录**，则**生成 INSERT 语句**；反之，则生成 UPDATE 语句。

```python
async def work5():
    # 对尚未持久化的 ORM 模型对象修改属性后，使用新值生成 INSERT 语句
    async with AsyncSession(engine) as session:
        # 这是一个新的对象，在数据库中还没有持久化的真实行记录
        user = User(name="Tom", age=25)
        session.add(user)

        user.name = 'Jack'

        print(session.dirty)  # "待修改" 集合
        # IdentitySet([])

        print(session.identity_map)  # "已插入" 集合
        # IdentitySet([User(name='Tom', age=25, id=1)])

        await session.flush()
        # SQLAlchemy 发现 identity_map 集合中没有该实例，表示这是一个要准备插入的数据，则生成 INSERT 语句

        
    # 对持久化的 ORM 模型对象修改属性，使用新值生成 UPDATE 语句
    async with AsyncSession(engine) as session:
        # 这是一个从数据库中查询出来的对象，在数据库中已经持久化的真实行记录
        result = await session.exec(select(User).where(User.name == "Tom"))
        user = result.first()

        user.name = 'Jack'

        print(session.dirty)  # "待修改" 集合
        # IdentitySet([User(name='Tom', age=25, id=1)])

        print(session.identity_map)  # "已插入" 集合
        # IdentitySet([User(name='Tom', age=25, id=1)])

        await session.flush()
        # SQLAlchemy 发现 identity_map 集合中有该实例，表示这是一个已经插入的数据，则生成 UPDATE 语句
```

这也是为什么 ORM 模型对象修改之后还是 `Persistent` 持久态，因为它本身就是**对现有行记录进行修改**。

##### 细节概念

​	ORM 模型对象**本质上也是一个 Python 对象**，所以**修改它的属性并不依赖于某个 Session**，而是**在 Session 中 `flush()`、`commit()` 提交持久化**时，**针对于它的状态管理器内部的 `dict` 和 `committed_state` 进行新旧值对比**；

​	Session 本质上就是一个**管理连接**的**工作单元（Unit Of Work）**，它只**负责与数据库连接通信**，以及**增删改查操作时的性能优化**。

```python
async def work9():
    # 在实例化的时候，就已经创建并绑定了它的状态管理器（_sa_instance_state），可以在任何 Session 中使用
    user = User(name="张三", age=25)  # 初始化值是 {'name': '张三', 'age': 25}

    # ✅️ 1. 将 user 添加到该 Session（事务） 中，开始追踪状态变化
    async with AsyncSession(engine) as session:
        user.name = '王五'  # ⚠️ 这个 Session 中修改了 user 的 name 属性

    # ✅️ 2. user 会携带它的状态管理器（已有状态），在另一个 Session（事务） 中继续追踪状态变化
    async with AsyncSession(engine) as session:
        print(user.name)  # '⚠️ 王五'：user 的 name 属性被另一个 Session 修改了
```

#### `delete()` 删除数据（不再追踪）

> [!NOTE]
>
> 核心定义：通过 **`session.delete(<ORM 模型对象>)` 调用**之后，标记为 **"待删除"**，表示要**删除**这个 ORM 模型对象**在数据库中对应的行记录**。
>
> > [!WARNING]
> >
> > 注意：
> >
> > ​	**要准备 `delete()` 删除的 ORM 模型对象必须要先 `flush()`、`commit()` 插入数据持久化后，才能进行删除**；
> >
> > ​	或者要么就是**直接对从 `exec(select())` 数据库中查出来的数据**进行**删除**。
>
> 关键点：**被删除后**的 ORM 模型对象**将不再被 Session 追踪**，**任何对它的属性修改不会影响到数据库**。

##### 基本语法

```python
async def work7():
    # 尚未持久化的 ORM 属性对象，必须先 flush()/commit() 插入数据后，才能生成 DELETE 语句
    async with AsyncSession(engine) as session:
        user = User(name="Tom", age=25)  # ❌️ 未被 Session 追踪
        session.add(user)  # ✅️ 开始被 Session 追踪

        await session.flush()  # 持久化，生成 INSERT 语句，并返回主键ID

        await session.delete(user)  # 标记为 “待删除”

        await session.commit()  # 生成 DELETE 语句，删除现有行记录

    # 对于已经持久化的 ORM 属性对象，直接生成 DELETE 语句（删除现有行记录）
    async with AsyncSession(engine) as session:
        # 这是一个从数据库中查询出来的对象，在数据库中已经持久化的真实行记录
        result = await session.exec(select(User).where(User.id == 32))
        user = result.first()  # ✅️ 已被 Session 追踪

        await session.delete(user)  # 标记为 “待删除”

        await session.flush()  # 生成 DELETE 语句，删除现有行记录

        await session.commit()  # 提交事务，更新永久生效
```

##### 为什么删除后不自动清空对象？

当执行`session.delete(user)`并`commit()`后，ORM**故意不销毁或清空对象**，原因如下：

- 业务场景需要：**事务回滚**

  ```python
  # 业务代码
  user = session.query(User).first()
  session.delete(user)
  
  # 假设后续操作失败，需要回滚
  session.rollback()  # 数据库回滚，该行记录恢复
  user.name = "New Name"  # 继续修改，后续commit能正常UPDATE
  session.commit()  # ✅ 成功！因为行记录已恢复
  ```

- **避免隐式查询**

  - 如果 `delete()` 后自动访问数据库检查该行是否存在，会触发额外的SELECT查询
  - ORM的原则是**懒加载（Lazy）**，在真正需要时才去数据库确认

###### 内部状态

| 步骤 | 操作                                                         | 发生位置                                                     |
| :--- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| 1    | 执行`delete(user)`并`commit()`                               | 数据库：行被物理/逻辑删除                                    |
| 2    | 数据库删除成功<br />**从 `identity_map` 集合中移除**，**成为 `Detached` 游离态** | 内存：对象实例存活                                           |
| 3    | `user.name = 'QWERTY'`                                       | 内存：<br />修改 `user.__dict__`，触发了 `__setattr__ `拦截器 |
| 4    | 拦截器修改了 `_sa_instance_state.modified` 标记为 `True`     | 内存：更新内部状态                                           |
| 5    | **但 **`user` 对象**不会加入 `dirty` “待修改” 集合**！       | **关键点**！                                                 |

```python
async def work7():
    async with AsyncSession(engine) as session:
        # 这是一个从数据库中查询出来的对象，在数据库中已经持久化的真实行记录
        result = await session.exec(select(User).where(User.id == 58))
        user = result.first()  # ✅️ 已被 Session 追踪

        await session.delete(user)  # 标记为 “待删除”

        await session.flush()  # 生成 DELETE 语句，删除现有行记录

        await session.commit()  # 提交事务，更新永久生效

        user.name = 'QWERTY'  # ⚠️ 脏数据，但不会生成 UPDATE 语句，因为该行记录已被删除，变成了（游离态）
        state = inspect(user)
        print(state.modified)  # True
        print(state.detached)  # True
        # user 对象还在，但已不属于当前 Session，变成了游离态，但不可通过 add()/merge() 再次绑定！
        
        # session.add(user) # ❌️ 报错：Instance '<User at 0x206d76801b0>' has been deleted.        
        
        print(session.dirty)  # 而且也不会加入 "待修改" 集合中
        # IdentitySet([])

        print(session.identity_map.keys()) # 已经从 identity_map 集合中移除
        # dict_keys([])
```

### `get()`（根据 主键ID 快速查询）

> [!NOTE]
>
> 核心定义：当需要**通过 主键ID 快速查询某个 ORM 模型对象**时，可以使用 **`session.get()`** 来实现。

#### 核心缓存机制（`identity_map`）

Session 中的**所有 ORM 模型实例**先在 Python 客户应用端的内存中**缓存**下来，**后续**如果要**根据 主键ID 查询（`session.get()`）某些 ORM 模型实例**时，**先去 `session.identity_map` （身份映射缓存）集合中查找**：

- **命中缓存：**如果**有**，代表该 ORM 模型实例**已经在当前 Session 中使用过，且自动追踪状态**，则**直接提取复用**
- **缓存失效**：如果**没有**，代表**从未在当前 Session 使用过，没有自动追踪记录**
  - 则**立即生成一段 SELECT .... 查询语句**，发送给数据库执行
  - 获取到**返回结果后**，根据 **Mapper** 再**映射为对应的 ORM 模型**
  - **直接设为 `Persistent` 持久态（因为在表中已有记录）**
  - **存入** `identity_map` 集合中**缓存**，等待下次**复用**

核心要点：它通常**不能跨 Session 共享**，并且**只对通过主键（ID）获取对象的操作有效**，对于复杂的条件查询，可能会再次访问数据库。

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/Identity Map 身份映射表（一级缓存）的概念.png" style="zoom:55%;" />

```python
# 第一次查询：从数据库加载
user1 = session.get(User, 1)  # 发送 SELECT 语句

# 第二次查询：直接从 Session 缓存返回
user2 = session.get(User, 1)  # ❌ 不发送 SQL，直接从 identity_map 返回

print(user1 is user2)  # True（同一个对象实例）
```

> 注意：**`session.exec(select())`、`session.execute(select())` 必定会发送 SQL 语句。**
>
> 机制：无论 Identity Map（缓存）里有没有，都会向数据库发送一条 `SELECT`。但当数据返回时，**如果发现该 ID 已在 Identity Map 中**，它会**丢弃新查出的数据**，**依然返回 Identity Map 中的同一个对象实例**（确保单 Session 内唯一性）。

##### 核心结论

| **查询方式**                           | **是否优先查找 Identity Map（不发 SQL）** | **行为特征**                                                 |
| -------------------------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| **`session.get(User, 1)`**             | **是** ✅                                  | **真正的缓存优化。** 如果 Map 里有，直接返回内存对象，**完全不向数据库发送 SQL 语句**。 |
| **`session.execute(select(User)...)`** | **否** ❌                                  | **必定发送 SQL。** 无论 Map 里有没有，都会向数据库发送一条 `SELECT`。但当数据返回时，如果发现该 ID 已在 Map 中，它会丢弃新查出的数据，**依然返回 Map 中的同一个对象实例**（确保单 Session 内唯一性）。 |

> ⚠️ **注意：** **只有 `session.get()` 才能触发“不查数据库、直接读内存缓存”**的终极优化。使用 `select()` 依然会产生网络/数据库开销。

##### 与 `execute()` 的核心对比

核心定义：**`session.get()` 只能用于根据 主键ID 快速获取某个 ORM 模型对象**，对于**非主键ID 的复杂查询**，依然还是要**使用 `session.exec()` 或 `session.execute()`**。

| 特性             | `session.get()`           | `select().where()` |
| :--------------- | :------------------------ | :----------------- |
| **用途**         | 通过主键获取单个对象      | 灵活的条件查询     |
| **语法简洁度**   | ✅ 极简                    | ❌ 较啰嗦           |
| **身份映射缓存** | ✅ 自动使用                | ❌ 需要手动处理     |
| **性能**         | ⚡ 最快（主键索引 + 缓存） | 较慢（需解析 SQL） |
| **批量查询**     | ❌ 只能查单个              | ✅ 可查多条         |
| **复杂条件**     | ❌ 仅主键                  | ✅ 任意条件         |

- **获取同一个对象的性能对比**：

  ```python
  # 使用 session.get() - 只查询一次
  for i in range(100):
      user = session.get(User, 1)  # 第1次发SQL，后99次走缓存
  # ✅ 总共 1 次查询
  
  # 使用 select() - 查询100次
  for i in range(100):
      stmt = select(User).where(User.id == 1)
      user = session.execute(stmt).scalar_one_or_none()
  # ❌ 总共 100 次查询
  ```

- **获取不同对象**：

  ```python
  # 使用 session.get() - 每条记录一次查询（但利用缓存）
  user1 = session.get(User, 1)  # SELECT
  user2 = session.get(User, 2)  # SELECT
  user3 = session.get(User, 1)  # 走缓存
  
  # 使用 select() - 每次都查询
  user1 = session.execute(select(User).where(User.id == 1)).scalar_one()
  user2 = session.execute(select(User).where(User.id == 2)).scalar_one()
  user3 = session.execute(select(User).where(User.id == 1)).scalar_one()
  # ❌ 查询3次
  ```

- **非主键ID 的复杂查询**：

  ```python
  # ❌️ session.get() 已不能使用，会返回意料之外的结果
  user = session.get(User, name="张三")
  
  # ✅️ 应该使用 session.execute() 或 session.exec()
  result = await session.execute(select(User).where(User.name == '张三'))
  user = result.scalar_one()
  ```

**结论**：

- **获取单个对象时，优先使用 `session.get()`**
- **需要复杂条件、排序、分页时，使用 `execute(select())`、`exec(select())`**

#### 基本语法

```python
<ORM 模型对象> = session.get(
    entity,           # 模型类，如 User
    ident,            # 主键值，可以是单个值或元组（联合主键）
    options=None,     # 加载选项（如 selectinload）
    populate_existing=False,  # 是否强制刷新
    with_for_update=None,     # 是否加锁（FOR UPDATE）
    identity_token=None       # 用于分片场景
)
```

#### 基本用法

##### 简单查询（根据 主键ID）

```python
async def work():
    async with AsyncSession(engine) as session:
        # 快速查询，如果 identity_map 中没有，则再生成 SEELET 语句 去数据库查询
        user = await session.get(User, 2)
        print(user)   # 直接被映射为 ORM 模型对象
        # age=25 id=2 name='QWERTY'

        # 对比 select() -> 必定会生成 SQL 语句
        result = await session.exec(select(User).where(User.id == 2))
        # 返回的是一个元组：(User(age=25, id=2, name='QWERTY'),)，需要先经过解构才能映射为 ORM 模型对象
        user2 = result.first()[0]
        print(user2)  # age=25 id=2 name='QWERTY'

        
    async with AsyncSession(engine) as session:
        print(session.identity_map.keys())
        # dict_keys([])

        # 第一次查询：identity_map 集合中没有相关记录，发送 SQL 从数据库加载
        user1 = await session.get(User, 2)  # 发送 SELECT 语句
        # ✅️ user1 会被映射为一个 ORM 模型对象，并转为 Persistent 持久态，添加到 identity_map 集合中缓存

        print(session.identity_map.keys())
        # dict_keys([(<class 'models.user.User'>, (2,), None)])

        # 第二次查询：直接从 Session 缓存返回
        user2 = await session.get(User, 2)  # ❌ 不发送 SQL，直接从 identity_map 返回

        print(user1 is user2)  # True（同一个对象实例）
```

###### 联合主键

```python
# 联合主键传元组
class UserRole(Base):
    __tablename__ = "user_roles"
    user_id = Column(Integer, primary_key=True)
    role_id = Column(Integer, primary_key=True)

# 查询联合主键
user_role = session.get(UserRole, (1, 2))  # user_id=1, role_id=2
```

##### 过期数据刷新

```python
async def work2():
    async with AsyncSession(engine, expire_on_commit=True) as session:
        # 默认情况：如果对象已过期，会自动刷新
        user = await session.get(User, 1)  # 从数据库加载最新数据

        await session.commit()  # 事务提交后，对象变为过期状态

        user = await session.get(User, 1)  # 自动再开启一个事务并发送 SELECT 刷新数据

'''
2026-07-09 09:39:33,850 INFO sqlalchemy.engine.Engine BEGIN (implicit)
2026-07-09 09:39:33,852 INFO sqlalchemy.engine.Engine SELECT user_test.id AS user_test_id, user_test.name AS user_test_name, user_test.age AS user_test_age 
FROM user_test 
WHERE user_test.id = $1::INTEGER

2026-07-09 09:39:33,855 INFO sqlalchemy.engine.Engine COMMIT

2026-07-09 09:39:33,856 INFO sqlalchemy.engine.Engine BEGIN (implicit)
2026-07-09 09:39:33,856 INFO sqlalchemy.engine.Engine SELECT user_test.id AS user_test_id, user_test.name AS user_test_name, user_test.age AS user_test_age 
FROM user_test
WHERE user_test.id = $1::INTEGER
'''
```

##### `with_for_update` 乐观锁控制

```python
# 使用 MVCC 多版本控制并发
user = session.get(
    User, 
    1, 
    with_for_update=True  # 加行锁（SELECT ... FOR UPDATE）
)
user.balance -= 100
session.commit() # “释放锁”，后续事务可操作同一条行记录
```

###### “死锁” 示例

> [!WARNING]
>
> ❌️ **千万不要再同一个 Session 的事务中，在前面的事务未 `commit` 提交之前，又另外开启一个子事务去操作同一条 “加锁” 的行记录**。

核心原因：**外层事务在未 `commit()` 释放 行锁 之前，子事务会一直循环阻塞等待它，从而陷入 ”死锁“！**

```python
async def work4():
    async with AsyncSession(engine, expire_on_commit=False) as session:
        user = await session.get(User, 2, with_for_update=True)

        print(user.model_dump())  # 旧值：{'name': 'Tom', 'id': 2, 'age': 18}

        user.name = "Alice"
        user.age = 20
        
        # ✅️ 放在这里，commit() 后释放锁，后面的子事务才可以对同一条行记录进行操作
        # await commit()

        async with AsyncSession(engine, expire_on_commit=False) as session2:

            # ❌️ 会陷入死锁
            # user2 = await session2.get(User, 2, with_for_update=True)
            user2 = await session2.get(User, 2)

            user2.name = "Jack"
            user2.age = 25

            await session2.commit() # 这里会阻塞死等
            # 在 session 释放锁之前，session2 的 commit() 操作会被数据库阻塞，因为它需要等待锁释放才能完成更新。

        # ⚠️ 这里是核心原因；它会先执行子事务，再走到这里，但是前面的子事务反而在等这个事务 commit()
        await session.commit()

'''
2026-07-09 10:16:22,259 INFO sqlalchemy.engine.Engine BEGIN (implicit)
2026-07-09 10:16:22,262 INFO sqlalchemy.engine.Engine SELECT user_test.id AS user_test_id, user_test.name AS user_test_name, user_test.age AS user_test_age       
FROM user_test
WHERE user_test.id = $1::INTEGER FOR UPDATE
2026-07-09 10:16:22,267 INFO sqlalchemy.engine.Engine COMMIT
# 前面的锁释放了

# 后面的子事务开启
2026-07-09 10:16:22,271 INFO sqlalchemy.engine.Engine BEGIN (implicit)
2026-07-09 10:16:22,272 INFO sqlalchemy.engine.Engine SELECT user_test.id AS user_test_id, user_test.name AS user_test_name, user_test.age AS user_test_age       
FROM user_test
WHERE user_test.id = $1::INTEGER
2026-07-09 10:16:22,272 INFO sqlalchemy.engine.Engine [generated in 0.00028s] (2,)
2026-07-09 10:16:22,277 INFO sqlalchemy.engine.Engine UPDATE user_test SET name=$1::VARCHAR, age=$2::INTEGER WHERE user_test.id = $3::INTEGER
2026-07-09 10:16:22,277 INFO sqlalchemy.engine.Engine [generated in 0.00039s] ('Jack', 25, 2)
2026-07-09 10:16:22,279 INFO sqlalchemy.engine.Engine COMMIT
'''
```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/死锁示例.png" style="zoom:50%;" />

##### `populate_existing` 强制刷新（忽略缓存）

```python
async def work3():
    async with AsyncSession(engine) as session:
        # populate_existing=True，即使缓存中有，也强制从数据库重新加载
        user = await session.get(User, 1, populate_existing=True)

        await session.commit()  # 事务提交后，对象变为过期状态

        # populate_existing=True，即使缓存中有，也强制从数据库重新加载
        user = await session.get(User, 1, populate_existing=True)

    '''
    2026-07-09 10:01:32,804 INFO sqlalchemy.engine.Engine BEGIN (implicit)
    2026-07-09 10:01:32,806 INFO sqlalchemy.engine.Engine SELECT user_test.id AS user_test_id, user_test.name AS user_test_name, user_test.age AS user_test_age 
    FROM user_test 
    WHERE user_test.id = $1::INTEGER
    2026-07-09 10:01:32,809 INFO sqlalchemy.engine.Engine COMMIT
    
    2026-07-09 10:01:32,810 INFO sqlalchemy.engine.Engine BEGIN (implicit)
    2026-07-09 10:01:32,811 INFO sqlalchemy.engine.Engine SELECT user_test.id AS user_test_id, user_test.name AS user_test_name, user_test.age AS user_test_age 
    FROM user_test
    WHERE user_test.id = $1::INTEGER
    2026-07-09 10:01:32,813 INFO sqlalchemy.engine.Engine ROLLBACK
    '''
```

##### 返回字典结果给外部

> [!NOTE]
>
> 核心要点：
>
> ​	**如果要将 `get()` 查询的结果返回给外部使用，一定要调用 `get().dict()` 返回 Python 字典 或 Pydantic 模型**。
>
> ​	因为**`get()` 查询获取的是 Sesssion 中 `identity_map` 集合中的唯一实例记录，而 Session 关闭会清空 `identity_map` 集合，一旦未来访问任何需要从数据库加载的属性（如懒加载关系），就会立即报错**，进而导致**外部使用访问该 ORM 模型对象的属性会报错**。

```python
from pydantic import BaseModel

class UserOut(BaseModel):
    id: int
    name: str
    age: int

async def get_user(user_id: int) -> UserOut | None:
    async with AsyncSession(engine) as session:
        user = await session.get(User, user_id)
        if user:
            # ✅ 返回 Pydantic 模型或字典，与 Session 完全解耦
            return UserOut.model_validate(user)  # user.dict() 也可以
        return None

async def api():
    user_out = await get_user(2)
    if user_out:
        # 现在 user_out 是一个独立的 Pydantic 对象，与数据库 Session 完全无关
        # 修改它不会影响数据库，也不会触发任何查询
        user_out.name = "Alice"  # 这只是在修改一个普通的 Python 对象
        print(user_out)
```



### 事务流程控制操作

#### `flush()` 提前刷入数据、不提交事务

核心描述：**收集**当前 Session 中**所有的挂起（待插入、待修改、待删除...）更改操作**，**强制提前生成并发送 SQL 语句**到数据库中**暂时持久化**，但**不提交事务**，后续**可通过 `rollback()` 回滚到 `flush()` 之前的原始状态**。

- 核心要点：在**未执行 `commit()` 之前**，**其他事务/连接无法看到 `flush()` 刷入的数据**，它就像一个**暂时性**的**持久化操作**

> 注意：**`flush()` 会提取发送一个 `BEGIN;` 隐式开启事务，后续的 `commit()` 直接沿用前面的 `BEGIN;` 只发送一个 `COMMIT;`**

状态流转：**（`Pending` 挂起态 | `Persistent` 持久态）→ `Persistent` 持久态（可回滚的）**

##### 核心作用

| 作用                   | 说明                                                         |
| :--------------------- | :----------------------------------------------------------- |
| **发送 SQL 到数据库**  | 将 INSERT、UPDATE、DELETE 语句提取发送给数据库执行           |
| **获取数据库生成的值** | **获取自增主键、默认值、计算列等数据库生成的值**（如 `server_default`） |
| **更新对象状态**       | **刷新 ORM 对象的 `__dict__`，填充数据库生成的值（如 `id` 字段）** |
| **保持事务进行**       | **不提交事务**，数据变动仍在当前事务中，**可被 `rollback()` 撤销** |
| **触发约束检查**       | 提前暴露外键、唯一性等数据库约束冲突（在 `commit()` 前发现问题） |

###### 示例

```python
class Order(Base):
    __tablename__ = 'orders'
    id = Field(sa_type=Integer, default=None, primary_key=True)
    order_no = Field(sa_type=String, sa_column_kwargs={'server_default': 'gen_order_no()'})

order = Order()
session.add(order)

# 此时 order.id 是 None，order.order_no 是 None

session.flush()  # ✅ INSERT 执行，数据库生成主键和默认值

print(order.id)         # 1 ✅ 自增主键已填充
print(order.order_no)   # "ORD-20260108-001" ✅ 数据库默认值已填充

# 使用填充后的值做其他业务
session.commit()  # 提交事务
```

##### 执行过程

```python
async def work8():
    async with AsyncSession(engine) as session:
        user = User(name="Tom", age=25)
        session.add(user)

        await session.flush()
        # ✅️ 提前发送 BEGIN; INSERT ... 语句给数据库，并返回主键ID，但未 COMMIT; 提交事务

        # 1. 事务未提交，可 rollback() 回滚
        # 2. user.id 已被数据库自增列赋予填充
        
        # 💡只在当前事务中看到 flush() 刷入的行记录，其他事务是不可见的！

        await session.commit()
        # ✅️ 发送 COMMIT; 语句给数据库，提交事务，更新永久生效
```

###### 内部执行流程

```css
执行流程：
1. 检查 dirty 集合 → 生成 UPDATE 语句
2. 检查 new 集合 → 生成 INSERT 语句
3. 检查 deleted 集合 → 生成 DELETE 语句
4. 按顺序发送 SQL（先 INSERT，再 UPDATE，再 DELETE）
5. 数据库执行 SQL，返回结果（主键、默认值等）
6. 更新 ORM 模型对象的 __dict__，填充数据库生成的值
7. 重置 ORM 模型对象状态管理器的 committed_state 快照为当前值 __dict__ (dict)
8. 清空 dirty 集合（已持久化）
```

##### 与 `commit` 的区别

| 对比维度             | `flush()`                   | `commit()`             |
| :------------------- | :-------------------------- | :--------------------- |
| **发送 SQL**         | ✅ 发送                      | ✅ 发送                 |
| **提交事务**         | ❌ 不提交                    | ✅ 提交（COMMIT）       |
| **可回滚**           | ✅ 可以（`rollback()` 撤销） | ❌ 不可以（已永久生效） |
| **获取数据库默认值** | ✅ 可以                      | ✅ 可以                 |
| **锁持有时间**       | 持有锁，但事务未结束        | 提交后释放锁           |
| **性能影响**         | 可选择时机，批量发送        | 自动 flush + 提交      |

```python
# flush()：SQL 已发送，但未 commit，其他事务看不到本次修改
session.add(order)
session.flush()      # ✅ INSERT 已执行
# 此时另一个连接查询不到这条记录（未提交）

# commit()：SQL 已发送且提交，其他事务可以看到
session.commit()     # ✅ COMMIT，数据永久生效，其他事务可见
```

##### 自动 `flush()`（`autoflush`）

###### 触发时机（数据库交互）

> 核心要点：只要是**需要与数据库交互的时机通常都会先自动触发 `flush()` 调用**，**先获取到最新的值，才能继续下一步**。

SQLAlchemy 在特定场景下会**自动调用 `flush()`**（称为"自动刷写"），无需手动调用。

1. **`commit()` 前自动调用 `flush()`**

   > 所以 **`commit()` = `flush()`  + 提交事务**

   ```python
   session.add(user)
   session.commit()  # 🔄 自动执行 flush()，然后提交事务
   ```

2. **`exec()` 或 `execute()` 或 `get()` 查询执行前，自动调用 `flush()`**：

   ```python
   user = User(name="Alice")
   session.add(user)
   
   # 查询前自动 flush，确保查询能看到新添加的数据
   result = session.exec(select(User).where(User.name == 'Alice'))
   print(result.first()) # [User(id=1, name='Alice'),]
   # ✅ 能查到刚添加的 user（因为自动 flush 发送了 INSERT）
   ```

   **作用**：防止**"在同一个 Session 中添加了数据，但查询找不到"**的问题。

3. **`refresh()` 之前，自动调用 `flush()`**：

   ```python
   order = Order()
   session.add(order)
   session.refresh(order)  # 🔄 先自动 flush，再刷新
   # ✅ order.id 已被填充
   ```

4. **外键关联操作时，自动调用 `flush()`：确保主表有主键行记录**

   ```python
   user = User()
   order = Order(user=user)  # user 尚未持久化
   session.add(order)
   # 如果 order 有外键约束，且 user 是新建的
   # 在查询或 commit 时，会先 flush 确保 user 有主键
   ```

5. **使用 `relationship` 时，自动调用 `flush()`**：**确保关系正确**

   ```python
   user = User()
   user.orders.append(Order())  # 添加关联对象
   session.add(user)
   # 当访问 user.orders 时，可能会触发自动 flush
   # 确保关联关系正确维护
   ```

###### `Session(autoflush)` 控制配置

核心作用：Session() 提供了一个 **`autoflush` 配置**，可用于控制**是否启用自动 `flush()`**。

```python
# 默认 autoflush=True（开启自动 flush）
session = AsyncSession(engine, autoflush=True)

# 关闭自动 flush（需要手动调用 flush()）
session = AsyncSession(engine, autoflush=False)
```

- **注意**：关闭 `autoflush` 后，查询前需要手动 `flush()`，否则新添加的对象查询不到。

> [!NOTE]
>
> **关闭自动 `flush()`** 的场景：**批量操作优化，减少频繁 `flush()` 开销**
>
> ```python
> async def work12():
>  # 批量操作优化：关闭自动 flush，减少多次 flush 开销
>  async with AsyncSession(engine, autoflush=False) as session:
>      for i in range(100000):
>          session.add(User(name=f"user_{i}", age=i))
> 
>          if i % 1000 == 0:
>              await session.flush()  # 手动批量 flush()，不至于太频繁发送 INSERT 语句给数据库
> 
>      await session.commit()  # 最后提交永久生效
> ```

##### 并发事务隔离级别（其他事务不可见）

- 核心要点：在**未执行 `commit()` 之前**，**其他事务/连接无法看到 `flush()` 刷入的数据**，它就像一个**暂时性**的**持久化操作**

**`flush()` 只是发送 SQL 语句**到数据库，但**事务尚未提交**。数据库的**隔离级别决定了未提交的数据对其他事务的可见性**：

| 隔离级别                         | 未提交数据（脏读） | 说明                                                    |
| :------------------------------- | :----------------- | :------------------------------------------------------ |
| **`READ UNCOMMITTED` 读未提交**  | ✅ 可见             | 可以读到未提交的数据（极少使用）                        |
| **`READ COMMITTED` 读已提交**    | ❌ 不可见           | 只能读到已提交的数据（**PostgreSQL、SQL Server 默认**） |
| **`REPEATABLE READ` 不可重复读** | ❌ 不可见           | 只能读到已提交的数据（**MySQL InnoDB 默认**）           |
| **`SERIALIZABLE` 串行化**        | ❌ 不可见           | 最严格，只能读到已提交的数据                            |

**大多数生产数据库默认隔离级别是 `READ COMMITTED` 或 `REPEATABLE READ`**，因此**未提交的数据对其他事务不可见**。

###### 当前事务视角（可见）

- 在**当前事务中 `flush()` 刷入的数据是可见**的，因为`flush()` 发送的 SQL 在当前事务的**事务上下文**中执行，因此：

```css
事务1（session1）：
  └── BEGIN;
      └── INSERT INTO users (name) VALUES ('Alice')   ← flush() 发送
      └── SELECT * FROM users WHERE name = 'Alice'    ← 在当前事务中查询
          └── ✅ 可以看到（同一事务）

事务2（session2）：
  └── BEGIN;
      └── SELECT * FROM users WHERE name = 'Alice'    ← 在另一个事务中查询
          └── ❌ 看不到（事务1未提交）
```

```python
async def work9():
    # 使用不同的session实例
    async with AsyncSession(engine) as session_a:
        # 创建独立的session
        async with AsyncSession(engine) as session_b:
            try:
                # 事务A：插入数据
                user = User(name="Tom", age=25)
                session_a.add(user)
                await session_a.flush() # 未提交事务，所以只在 session_a 中可见。除非使用 commit()

                # 确保对象在session_a中可用
                await session_a.refresh(user)

                # 查询session_a
                a_result = await session_a.exec(select(User).where(User.id == user.id))
                print("Session A:", a_result.all())
                # [User(name='Tom', age=25, id=112)]

                # 查询session_b (独立事务)
                b_result = await session_b.exec(select(User).where(User.id == user.id))
                print("Session B:", b_result.all())
                # [] 在 session_b 中不可见

                # 注意：需要提交 session_b 才能看到新数据
                await session_b.commit()

            except Exception as e:
                await session_a.rollback()
                await session_b.rollback()
                raise e
```

#### `commit()` 提交事务

核心作用：将 Session 中**所有 ORM 模型变更 的增删改操作在数据库中永久生效**，**不可被 `rollback()` 回滚**。

- ACID 特性中**"持久性（Durability）"**的体现。一旦 `commit()` 成功，数据就永久保存，无法通过 `rollback()` 撤销。💾

核心机制：**一次性批量发送 `BEGIN; ...[INSERT,DELETE,UPDATE,SELECT...] 多个 SQL语句; COMMIT;` 语句串给数据库去执行**。

> Session 内部状态：
>
> **在 `flush` 的基础上提交事务**，并**更新所有 ORM 模型对象的状态管理器的状态**，**全量清空现有的所有 `new`、`_delete`、`dirty` 集合记录（更新生效）**，但**保留 `identity_map` 集合（身份映射表）中的唯一实例记录**。

> **最佳实践**：**除非需要立即获取 ID 或强制约束检查**，否则让 SQLAlchemy 在 `commit()` 时**自动 `flush()` 即可**，这样会更**高效**（减少 SQL 语句数量）。

###### 核心作用

| 作用                   | 说明                                              |
| :--------------------- | :------------------------------------------------ |
| **自动执行 `flush()`** | 先将所有挂起的变更发送到数据库                    |
| **提交事务（COMMIT）** | 执行 `COMMIT` 语句，使变更永久生效                |
| **释放数据库锁**       | 事务持有的行锁、表锁被释放                        |
| **对其他事务可见**     | 未提交的数据对其他人可见                          |
| **更新对象快照**       | 重置 `committed_state` 为当前数据库值             |
| **清空 `dirty` 集合**  | 所有变更已持久化，脏标记清除                      |
| **结束当前事务**       | 事务结束，开始一个新事务（如果 Session 仍在使用） |

###### 执行过程

```css
session.commit() 内部流程：

1. 检查是否有挂起的变更
   └── 如果有 → 自动调用 flush()
       ├── 遍历 dirty 集合 → 生成 UPDATE
       ├── 遍历 new 对象 → 生成 INSERT
       ├── 遍历 deleted 对象 → 生成 DELETE
       └── 发送 SQL 到数据库

2. 执行 COMMIT 语句
   └── COMMIT;

3. 数据库响应
   └── 事务提交成功，变更永久生效

4. 清理 Session 状态
   ├── 重置 dirty 集合（清空）
   ├── 重置 committed_state（快照同步为当前值）
   ├── 保持 identity_map（对象仍在缓存中，状态为 Persistent）
   └── 事务结束，新事务自动开始（如果 Session 继续使用）
```

##### 与 `flush()` 的完整对比

| 对比维度           | `flush()`                | `commit()`                 |
| :----------------- | :----------------------- | :------------------------- |
| **发送 SQL**       | ✅ 发送                   | ✅ 发送（自动 flush）       |
| **执行 COMMIT**    | ❌ 不提交                 | ✅ 提交                     |
| **事务状态**       | 事务进行中（Active）     | 事务已提交（Committed）    |
| **其他事务可见性** | ❌ 不可见                 | ✅ 可见                     |
| **数据库锁**       | 持有锁                   | 释放锁                     |
| **可回滚性**       | ✅ 可以 `rollback()` 撤销 | ❌ 不可撤销（需用备份恢复） |
| **获取默认值**     | ✅ 可以                   | ✅ 可以（通过 flush）       |
| **快照更新**       | ✅ 更新为数据库值         | ✅ 更新为数据库值           |
| **dirty 集合**     | ✅ 清空                   | ✅ 清空                     |

##### 示例

> [!IMPORTANT]
>
> 注意：
>
> - **在 `async with` 上下文管理器中，一定要显式手动 `commit()` 提交！否则会自动执行 `rollback()` 回滚。**
>
> - **在显式手动 `commit()` 提交事务之后，当前事务会关闭；但是 Session 后续还会自动开启一个新事务，继续操作**
>
>   核心原理：Session 本质上是一个**数据库连接管理，没有 `close()` 释放连接之前，可以有多个事务操作**。
>
> > **`commit()` = 自动 `flush()` + COMMIT 指令 + 释放锁 + 更新 `committed_state` 快照 + 开始新事务**

```python
async def work2():
    # 注意：在异步环境下（AsyncSession），一定要配置 expire_on_commit=False，防止 commit 提交后自动标记对象为 “过期”
    async with AsyncSession(engine, expire_on_commit=False) as session:
        # 1. 查询对象
        result = await session.execute(select(User).where(User.id == 2))
        user = result.first()[0]
        print(user)  # "Alice"

        # 2. 修改对象（内存操作）
        user.name = "Bob"
        user.age = 30

        # 此时：
        # - user 在 dirty 集合中
        # - 数据库还未更新

        # 3. commit() 提交
        await session.commit()

        # 内部执行：
        # a. flush(): 发送 UPDATE users SET name='Bob', age=30 WHERE id=1
        # b. COMMIT: 提交事务，数据永久生效
        # c. 清空 dirty 集合
        # d. 更新 committed_state 快照

        # 4. 提交后
        print(user.name)  # "Bob"
        # 其他事务现在能看到 "Bob"

        # 💡 5. 此时 Session 自动开始一个新事务
        new_user = User(name="Tom", age=18)
        session.add(new_user)  # 在新事务中
        await session.commit()  # 提交新事务

    '''
    2026-07-09 09:54:27,435 INFO sqlalchemy.engine.Engine BEGIN (implicit)
    2026-07-09 09:54:27,437 INFO sqlalchemy.engine.Engine SELECT user_test.id, user_test.name, user_test.age
    FROM user_test
    WHERE user_test.id = $1::INTEGER
    name='Bob' id=2 age=30

    2026-07-09 09:54:27,442 INFO sqlalchemy.engine.Engine COMMIT
    
    Bob
    
    2026-07-09 09:54:27,443 INFO sqlalchemy.engine.Engine BEGIN (implicit)
    2026-07-09 09:54:27,444 INFO sqlalchemy.engine.Engine INSERT INTO user_test (name, age) VALUES ($1::VARCHAR, $2::INTEGER) RETURNING user_test.id
    2026-07-09 09:54:27,448 INFO sqlalchemy.engine.Engine COMMIT
    '''
```

###### 对象后续内部状态变化

```python
from sqlalchemy import inspect

result = session.exec(select(User))
user = user.first()
user.name = "New"
state = inspect(user)

print(state.persistent)   # True（仍在 identity_map 中）
print(state.modified)     # True（有修改）

session.commit()

print(state.persistent)   # True（仍在 identity_map 中）
print(state.modified)     # False ✅（已持久化，修改已同步）
print(state.committed_state)  # {"name": "New", ...}（快照已同步）
```

#### `rollback()` 回滚事务

核心定义：用于**撤销当前事务中所有未 `commit()` 提交的变更**，它**将数据库和 ORM 对象状态回退到事务开始时**的**原始状态**。

- 实现数据库事务 **ACID** 特性中**"原子性（Atomicity）"**和**"一致性（Consistency）"**的关键机制
- 当操作失败时，它可以确保数据库不会处于部分更新的不一致状态🔄

###### 核心作用

| 作用                     | 说明                                                         |
| :----------------------- | :----------------------------------------------------------- |
| **撤销所有未提交的变更** | 回退 INSERT、UPDATE、DELETE 操作                             |
| **执行 ROLLBACK 语句**   | 数据库执行 `ROLLBACK`，**恢复事务开始前的数据**              |
| **释放数据库锁**         | 事务持有的行锁、表锁被释放                                   |
| **重置对象状态**         | **将对象状态从 `Persistent` 变为 `Detached`（或回退到旧值）** |
| **清空 `dirty` 集合**    | 所有未提交的修改被丢弃                                       |
| **清空 `identity_map`**  | **所有对象从 Session 中移除（变为 `Detached` 游离态）**      |
| **结束当前事务**         | 事务被回滚，Session 回到**干净状态**                         |
| **自动开始新事务**       | 回滚后，Session 自动开始新事务（如果继续使用）               |

###### 执行过程

```css
session.rollback() 内部流程：

1. 检查当前事务状态
   └── 如果没有活动事务 → 忽略（无操作）

2. 执行 ROLLBACK 语句
   └── ROLLBACK;

3. 数据库响应
   └── 所有未提交的变更被撤销

4. 重置 Session 状态
   ├── 清空 dirty 集合
   ├── 清空 identity_map（所有对象变为 Detached）
   ├── 重置所有对象的 committed_state（快照被丢弃）
   └── 事务结束，新事务自动开始

5. 对象状态变化
   └── 所有之前被管理的对象变为 Detached 态
       └── 再次使用需要 merge() 或重新查询
```

###### 与 `commit()` 的对比

| 对比维度                      | `commit()`                                            | `rollback()`                                                 |
| :---------------------------- | :---------------------------------------------------- | :----------------------------------------------------------- |
| **执行 SQL**                  | ✅ COMMIT                                              | ✅ ROLLBACK                                                   |
| **变更是否生效**              | ✅ 永久生效                                            | ❌ 全部撤销                                                   |
| **其他事务可见性**            | ✅ 可见                                                | ❌ 不可见                                                     |
| **数据库锁**                  | 释放锁                                                | 释放锁                                                       |
| **ORM 模型对象状态**          | `Persistent` 瞬时态（**仍在 `identity_map` 集合中**） | **`Detached` 游离态**<br />（从 `identity_map` 集合中**移除**） |
| **`dirty` "待修改" 集合**     | 清空                                                  | 清空                                                         |
| **`identity_map` 身份映射表** | 保留所有对象                                          | **清空所有对象**                                             |
| **对象是否可用**              | ✅ 可继续使用                                          | ❌ 需**重新查询或 `merge()`、`add()` 绑定关联 Session**       |

###### 示例

```python
async def work10():
    async with AsyncSession(engine) as session:
        user = User(name="Tom", age=25)
        session.add(user)

        print(session.new)  # ✅️ "待插入" 集合
        # IdentitySet([User(name='Tom', age=25, id=None)])

        await session.flush()

        print(session.identity_map.keys())  # ✅️ "已插入" 缓存集合
        # dict_keys([(<class '__main__.User'>, (116,), None)])

        await session.rollback()
        # ⚠️ 发送 ROLLBACK; 语句给数据库，回滚事务，取消所有未提交的更改

        print(session.identity_map.keys())  # ❌️ 从 "已插入" 集合中移除
        # dict_keys([])

        print(session.new)  # ❌️ 从 "待插入" 集合中移除
        # IdentitySet([])

        # user 状态：从 Persistent 持久态（已被 Session 追踪） -> Transient 瞬时态（未被 Session 追踪）
```

状态流程图：

```css
[瞬时态 Transient] 
       │ session.add()
       ▼
[待插入 Pending] ── session.new 包含
       │ session.flush()
       ▼
[持久态 Persistent] ── identity_map 包含
       │ session.rollback()
       ▼
[瞬时态 Transient] ── 所有集合清空，脱离追踪
```

#### `close()` 释放/断开连接

核心定义：SQLAlchemy 中**关闭 Session 并清理所有关联资源**的方法。它会终止当前事务、清空所有对象、释放数据库连接，让 Session 回到初始状态。

- 确保数据库连接被正确释放，防止连接泄漏和内存泄漏。在 Web 应用中，通常在每个请求结束后调用 `close()`，保证资源的正确回收。🔒

##### 核心作用

| 作用                    | 说明                                                         |
| :---------------------- | :----------------------------------------------------------- |
| **回滚当前事务**        | **如果事务未提交，自动执行 `rollback()` 回滚**               |
| **清空 `identity_map`** | **移除所有被管理的 ORM 模型对象，所有对象变为 `Detached` 游离态** |
| **清空 `dirty` 集合**   | 丢弃所有未提交的修改                                         |
| **释放数据库连接**      | 将底层数据库连接归还给连接池                                 |
| **清理 Session 状态**   | 重置所有内部状态，回到"未开始事务"状态                       |
| **对象变为游离态**      | **所有之前被 Session 管理的对象变为 `Detached`（游离态）**   |

##### 与 `rollback()`、`expunge()` 的对比

| 对比维度              | `close()`        | `rollback()`   | `expunge()`          |
| :-------------------- | :--------------- | :------------- | :------------------- |
| **回滚事务**          | ✅ 自动回滚       | ✅ 回滚         | ❌ 不回滚             |
| **清空 identity_map** | ✅ 清空           | ✅ 清空         | ❌ 移除指定对象       |
| **释放连接**          | ✅ 归还连接池     | ❌ 保持连接     | ❌ 保持连接           |
| **对象状态**          | Detached         | Detached       | Detached（指定对象） |
| **Session 可用性**    | ✅ 可重新使用     | ✅ 可继续使用   | ✅ 可继续使用         |
| **后续操作**          | 需要重新开始事务 | 自动开始新事务 | 自动开始新事务       |

#### 综合示例

```python
from sqlmodel import Session, create_engine, select
from models import Hero  # 假设已经定义好了 Hero 模型

engine = create_engine("postgresql://user:password@localhost/dbname", pool_size=10)

def create_hero_transaction():
    # 从连接池中借出一个连接并开启 Session
    with Session(engine) as session:
        try:
            hero_1 = Hero(name="Deadpond", secret_name="Dive Wilson")
            hero_2 = Hero(name="Spider-Boy", secret_name="Pedro Parker")
            
            session.add(hero_1)
            session.add(hero_2)
            
            # 显式提交事务，此时数据会真正写入数据库
            session.commit() 
            
            # 如果后面还需要使用这些对象，可以刷新它们以获取数据库生成的 ID
            session.refresh(hero_1)
            
        except Exception as e:
            # 发生异常时回滚事务，保证原子性
            session.rollback()
            print(f"Transaction failed: {e}")
            raise
    # 离开 with 块后，Session 会自动 close() 关闭，连接会安全地归还给连接池
```

### ORM 模型实例状态操作

#### `refresh()` 新值覆盖

> [!NOTE]
>
> ​	核心含义：当**调用 `refresh(<ORM 模型对象>)`** 时，**立即发送一条 `SELECT` 查询语句**，从数据库中返回**最新行记录（上一次提交的值）**；并**使用数据库最新的值，覆盖当前 ORM 模型对象内部的 `dict`（当前数据）值**，从而**保证数据一致性**。
>
> ​	简而言之，`refresh()` 是SQLAlchemy 中**从数据库重新加载对象当前状态**的方法，它的核心作用是**用数据库中的最新数据覆盖当前内存中的对象属性**。

- 由于 **`refresh()` 会执行一次 `SELECT` 查询**；频繁调用会产生额外的数据库往返开销，所以尽量少地调用它

##### 核心作用

| 作用                       | 说明                                                         |
| :------------------------- | :----------------------------------------------------------- |
| **同步数据库最新数据**     | **丢弃内存中的所有修改，还原为数据库中的当前值**             |
| **清除 `dirty` 标记**      | 刷新后，**对象的 `modified` 状态重置为 `False`（因为当前值已等于数据库值）** |
| **重置快照**               | **更新 `committed_state` 快照**，使**当前值成为 SELECT 查询出来的最新基准值** |
| **触发加载延迟属性**       | 可以强制加载 `@property` 或 `deferred` 列                    |
| **获取数据库生成的默认值** | 例如 `default`、`server_default`、`auto_increment` 等        |

- 可以理解为 **`refresh()` 是获取数据库最新值，保证数据一致性**的**安全机制**

##### 基本用法

- 通常用于**并发事务**中，**其他事务修改了同一条行记录**，则可以**在当前事务中使用 `refresh(<ORM 模型对象>)` 获取到最新的值**

```python
async def work13():
    # 事务A
    async with AsyncSession(engine) as session:
        # 获取 id=3 的行记录
        result = await session.exec(select(User).where(User.id == 3))
        user = result.first()

        print(user)  # ❌️ 未修改前：{id: 3, 'name':'Tom', age: 25}

        # 事务B 中修改并提交了同一条行记录
        async with AsyncSession(engine) as session2:
            # 获取 id=3 的行记录
            result = await session2.exec(select(User).where(User.id == 3))
            user2 = result.first()

            print(user2)  # {id: 3, 'name':'Tom', age: 25}

            user2.name = 'QWERTY'  # ⚠️ 事务B 中修改了同一条行记录

            await session2.commit()  # 提交生效

        # 🔄 事务A 立即发送一条 SELECT 语句，从数据库中重新获取最新的值并覆盖 user 当前值
        await session.refresh(user)
        print(user)  # ✅️ 修改后的新值：{id: 3, 'name':'QWERTY', age: 25}
```

###### 执行过程

```css
1. 检查对象是否在 identity_map 中
   ├── 不在 → 抛出 DetachedInstanceError ❌
   └── 在 → 继续

2. 构造 SELECT 语句
   └── SELECT * FROM table WHERE id = ?

3. 执行查询，获取数据库当前行记录

4. 用查询结果覆盖对象的 __dict__ 属性

5. 重置 committed_state 快照为当前值

6. 从 dirty 集合中移除该对象（如果有）
```

###### 仅刷新部分属性

```python
# 只刷新 name 和 age 两个字段
session.refresh(user, attribute_names=['name', 'age'])
```

这可以减少网络传输和对象覆盖范围，提高性能。

##### 典型应用场景

- **获取数据库生成的默认值**：

  如果**初次插入**的 ORM 模型对象中的**某些 Column 列添加了 `DEFAULT` 默认值约束**，且是**由数据库函数生成**；

  那么可以**在 `flush()` 或 `commit()` 持久化之后**：

  - 立即**发送一条 SELECT 语句，从数据库中重新获取插入的最新行记录**以及**对应生成的 Column 列默认值**。

  ```python
  class Order(SQLModel, table=True):
      __tablename__: str = "order_test"
      __table_args = (
          {
              "extend_existing": True,
              "comment": "订单表",
              "schema": "public"
          }
      )
  
      id: uuid.UUID = Field(
          default_factory=uuid.uuid4,
          description="订单ID",
          primary_key=True,
          sa_column_kwargs={
              "server_default": text('gen_random_uuid()'),
              "comment": "订单ID"
          }
      )
  
      create_at: datetime = Field(
          sa_type=DateTime(timezone=True),
          default_factory=datetime.now,
          description="创建时间",
          sa_column_kwargs={
              "server_default": text('CURRENT_TIMESTAMP'),
              "comment": "创建时间"
          }
      )
  
  
  async def work14():
      async with AsyncSession(engine) as session:
          order = Order()
          session.add(order)
  
          await session.flush()
  
          print(order.id)  # ✅️ 生成唯一ID
          print(order.create_at) # ❌️ 有些数据库可能要 commit() 提交后才有最新值
  ```

##### 与 `flush()` 获取默认值的对比

- `flush()` 发送 INSERT 语句后，数据库执行插入并返回结果。

  SQLAlchemy 会在 `flush()` 结束后**立即将数据库返回的值填充到 ORM 模型对象的 `__dict__` 中**。

  ```css
  1. order = Order()
     └── id = uuid.uuid4()（Python 生成）
     └── create_at = datetime.now()（Python 生成）
  
  2. session.add(order)
     └── 对象进入 Pending 状态
  
  3. await session.flush()
     ├── 发送 INSERT
     │   └── INSERT INTO order_test (id, create_at) 
     │       VALUES (gen_random_uuid(), CURRENT_TIMESTAMP)
     │       RETURNING id, create_at  ← 关键！
     └── 数据库返回生成的值
         ├── order.id = 数据库返回的 UUID（覆盖 Python 生成的）
         └── order.create_at = 数据库返回的时间戳（覆盖 Python 生成的）
  ```

其他细节上的对比：

| 对比维度                                | `flush()`                             | `refresh()`            |
| :-------------------------------------- | :------------------------------------ | :--------------------- |
| **获取 `default_factory`（Python 端）** | ✅ 立即生成                            | ❌ 不会改变             |
| **获取 `server_default`（数据库端）**   | ✅ 通过 RETURNING 获取                 | ✅ 重新 SELECT 获取     |
| **获取 Trigger 触发器生成的值**         | ⚠️ 不一定（取决于 RETURNING 是否包含） | ✅ 保证获取             |
| **获取其他并发事务修改的值**            | ❌ 不会                                | ✅ 会                   |
| **是否发送额外 SQL**                    | ✅ INSERT                              | ✅ SELECT（额外查询）   |
| **何时需要**                            | 常规插入                              | 需要**确保数据最新**时 |

#### 属性标记为 `expire` 过期

核心作用：标记 ORM 对象属性为**过期，下次访问属性时会重新查询数据库**

expire()

expire_all()

#### 从当前 Session 中分离

##### `close()`、`expunge()` 分离

> [!NOTE]
>
> 当 Session 调用以下方法时：
>
> - **`session.close()`（关闭 Session）**
> - **`session.expunge(<ORM 模型对象>)`、`session.expunge_all()`（显式分离一个或多个 ORM 模型对象）**
>
> 位于**该 Session中，在数据库中有对应行记录（`Persistent` 持久态）**的 **ORM 模型对象**就会**转为 `Detached` 游离态**
>
> 核心含义：该 ORM 模型对象**断开任何 Session 产生的关联，不再被追踪**，但**保留**了它的**状态管理器 `_sa_instance_state`**，后续可通过 **`session.add()`** 或 **`session.merge()` 重新绑定到另一个 Session** 中，**基于现有记录再次被 Session 追踪**。

> ⚠️注意点：**修改 `Detached` 态对象的属性，不会影响 Session，也不会生成任何 SQL，因为 Session 已经彻底“遗忘”了这个对象。**

###### Session 内部动作

- **状态机（`_sa_instance_state`）更新**：
  1. **设置 `detached=True`：从 `Persistent` 持久态 → `Detached` 游离态**
  2. **清空 `session_id`：断开与当前 Session 的关联**
  3. **清空 `key`：断开与 `identity_map` 缓存集合的关联** 
  4. **保留主键ID、`dict`、`committed_state`** ...等**一些历史记录的属性**
- **从 `identity_map` 缓存集合中彻底移除**

###### 核心作用

| 作用                      | 说明                                    |
| :------------------------ | :-------------------------------------- |
| **从 Session 中移除对象** | 对象从 `identity_map` 中删除            |
| **对象变为 Detached**     | 不再被 Session 管理，但对象本身仍存活   |
| **保留对象数据**          | 对象的属性值保持不变（不会丢失）        |
| **不影响数据库**          | 不会触发任何 SQL 操作（不会回滚或提交） |
| **不影响事务**            | 当前事务继续存在，不受影响              |

###### 与其他方法的对比

| 方法                | 从 Session 移除  | 回滚事务     | 释放连接 | 对象状态变化              |
| :------------------ | :--------------- | :----------- | :------- | :------------------------ |
| **`expunge()`**     | ✅ 是             | ❌ 否         | ❌ 否     | Persistent → **Detached** |
| **`expunge_all()`** | ✅ 是（所有对象） | ❌ 否         | ❌ 否     | Persistent → **Detached** |
| **`close()`**       | ✅ 是（所有对象） | ✅ 是         | ✅ 是     | Persistent → **Detached** |
| **`rollback()`**    | ✅ 是（所有对象） | ✅ 是         | ❌ 否     | Persistent → **Detached** |
| **`commit()`**      | ❌ 否             | ❌ 否（提交） | ❌ 否     | Persistent（保持）        |

###### `close()` 释放/断开连接

```python
async def work15():
    # 在外部创建的 user 实例，默认处于 Transient 瞬时态，方便被其他 Session 共享引用
    user = User(name="张三", age=25)

    async with AsyncSession(engine) as session:
        # 将 user 添加到该 Session 中，开始追踪状态变化
        session.add(user)  # Transient 瞬时态 → Pending 待定态

        # 必须先 flush 、commit() 插入、持久化后，才能进行分离操作，否则就是一个普通的 Python 对象
        await session.flush()

        await session.close()
        # ✅️ 1. Session 断开/释放数据库连接
        # user 状态： Persistent 持久态 → Detached 游离态

        # 清空 identity_map 集合（session.__dict__ 缓存中的，离开 with 代码块就会被释放）
        print(session.identity_map.keys())  # dict_keys([])

        # ⚠️ 后续再操作 user，无法再追踪 user 状态变化
        user.name = "李四"
        print(user)  # name='李四' age=25 id=110123 （更新了状态管理器的值）

        print(session.dirty)  # ❌️ 对象从 dirty 集合中移除，修改不会被持久化到数据库
        # IdentitySet([])

        await session.commit()  # ❌️ 不会再发送 COMMIT;，所以 user 的更新不会影响到数据库

        # await session.refresh(user)  # ❌️ 会报错，因为已经无法追踪 user 状态变化了

        print(user)  # ⚠️ name='李四' age=25 id=110123 （还是当前内存中状态管理器的值）
```

###### `expunge()` 显式分离单个

核心要点：该 ORM 模型对象已经**不会再被 Session 追踪状态了，直接从 `identity_map` 集合中移除**。

```python
async def work7():
    async with AsyncSession(engine) as session:
        # 直接从数据库中查询，Mapper 映射为 对应 ORM 模型对象，直接设为 Persistent 持久态
        result = await session.execute(select(User).where(User.id == 13))
        user = result.scalars().first()

        print(user.model_dump())  # {'name': '李四', 'age': 15, 'id': 13}

        print(session.identity_map.keys())  # 查看 "已插入" 持久化后的缓存集合
        # dict_keys([(<class '__main__.User'>, (13,), None)])

        # ✅️ 1. 将 user 从当前 Session 中移除，Persistent 持久态 → Detached 游离态
        session.expunge(user)

        # ✅️ 2. 从 identity_map “已插入” 集合中删除
        print(session.identity_map.keys())  # dict_keys([])
        
        # ✅️ 3. 对象数据仍存在
		print(user.name)  # ✅ 可以访问，数据保留
```

###### `expunge_all()` 显式分离所有

核心要点：将**当前 Session 中的所有 ORM 模型对象分离出去，但保留连接。**

- **`close()` 是分离所有，且释放/断开连接**

```python
async def work17():
    async with AsyncSession(engine) as session:
        result = await session.execute(select(User))
        users = result.scalars().all()  # 将所有的行记录依次映射为 ORM 模型对象（User）

        for user in users:
            print(user.model_dump())
            '''
            {'name': 'QWERTY', 'age': 25, 'id': 2}
            {'name': '张三', 'age': 25, 'id': 4}
            {'name': '张三', 'age': 25, 'id': 5}
            {'name': '张三', 'age': 25, 'id': 6}
            {'name': 'QWERTY', 'age': 25, 'id': 3}
            {'name': '张三', 'age': 25, 'id': 110118}
            {'name': '张三', 'age': 25, 'id': 110119}
            {'name': '张三', 'age': 25, 'id': 10}
            {'name': '张三', 'age': 25, 'id': 110120}
            '''

        print(session.identity_map.keys())  # 查看 "已插入" 持久化后的缓存集合
        # dict_keys([(<class '__main__.User'>, (2,), None), (<class '__main__.User'>, (4,), None), (<class '__main__.User'>, (5,), None), (<class '__main__.User'>, (6,), None), (<class '__main__.User'>, (3,), None), (<class '__main__.User'>, (110118,), None), (<class '__main__.User'>, (110119,), None), (<class '__main__.User'>, (10,), None), (<class '__main__.User'>, (110120,), None)])

        # ✅️ 1. 将所有 ORM 模型对象 从当前 Session 中移除，Persistent 持久态 → Detached 游离态
        session.expunge_all()

        # ✅️ 2. 从 identity_map “已插入” 集合中删除
        print(session.identity_map.keys())  # dict_keys([])

        # ✅️ 3. 对象数据仍存在
        print(users[0].name)  # QWERTY ✅ 可以访问，数据保留
        users[0].age = 15
```

等价于：

```python
# 依次遍历出被 Session 管理的所有 ORM 模型对象（唯一实例、保证安全）
for obj in list(session.identity_map.values()):
    session.expunge(obj)
```

##### `merge()` 合并重新绑定

> [!NOTE]
>
> 可以理解为**一个 ORM 模型对象**在**多个 Session 工作单元之间流转**，是 ORM 中**"对象与 Session 解耦"**的重要机制。🔄

​	可以使用 **`session.merge(<ORM 模型对象>)`** **重新将其绑定到另一个 Session 中**，基于 ORM 模型对象内部的**状态管理器（现有状态记录）继续开始被 Session 追踪**，流转回 **`Persistent`（持久态）或 `Pending`（挂起态）**。

- **`Pending`（挂起态）**：ORM 模型对象还**未被插入到数据库中持久化**，**必须使用 `session.add()` 重新追踪状态**
- **`Persistent`（持久态）**：ORM 模型对象**已经在数据库中持久化**

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy-状态管理器形象比喻3.png" style="zoom:55%;" />

```python
async def work18():
    # 在实例化的时候，就已经创建并绑定了它的状态管理器（_sa_instance_state），可以在任何 Session 中使用
    user = User(name="张三", age=25)  # 初始化值是 {'name': '张三', 'age': 25}

    # ✅️ 1. 将 user 添加到该 Session（事务） 中，开始追踪状态变化
    async with AsyncSession(engine) as session:
        session.add(user)  # Transient 瞬时态 → Pending 待定态

        user.name = '王五'  # ⚠️ 这个 Session 中修改了 user 的 name 属性

        session.expunge(user)  # ❌️ 将 user 从该 Session 中分离出去
        # user 状态：Persistent 持久态 → Detached 游离态

    # ✅️ 2. user 会携带它的状态管理器（已有状态），在另一个 Session（事务） 中继续追踪状态变化
    async with AsyncSession(engine) as session:
        await session.merge(user)  # 将 user 模型对象合并到当前 Session 中使用
        session.add(user)  # ✅️ 重新添加到该 Session 中，开始追踪状态变化
        # 💡user 状态：Detached 游离态 → Pending 待定态

        print(user.name)  # '⚠️ 王五'：user 的 name 属性被另一个 Session 修改了

        await session.flush()  # user 状态：Pending 待定态 → Persistent 持久态（已插入）

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (26,), None)])

        await session.refresh(user)  # 数据库中生效了，最新的值

        print(user.model_dump())  # {'name': '王五', 'age': 25, 'id': 26}

        await session.commit()  # 更改生效
```

# 基于 SQLAlchemy Core 的数据操作

核心要点：SQLAlchemy Core 方式类似于一个**命令式**的操作，由于 Session 内**除了 `add_all()` ，其他增删改操作只能针对单个 ORM 模型对象**，所以若想要**批量处理**，需要用到更**底层**的 Core 方式。

### 与 Session 的协作理念

Session 的设计理念：

- **除了 `add_all()` 可以批量插入数据**，且被 Session 追踪之外，**批量修改、删除都没有提供对应的方法**，只能**使用 Core 提供的 `delete()` 和 `update()` 结合 `execute()`** 直接**面向数据库**执行操作

| 操作类型         | 使用方式                               | Session 的职责                         |
| :--------------- | :------------------------------------- | :------------------------------------- |
| **新增单个对象** | **`session.add()` / `add_all()`**      | ✅ Session 负责**追踪和标识**新对象     |
|                  | **`execute(insert().values())`**       | ❌ **不归 Session 管**，直接发给数据库  |
| **修改单个对象** | 直接 `user.xx=yy` **修改属性**         | ✅ Session 负责**检测变更**（脏检查）   |
| **删除单个对象** | **`session.delete()`**                 | ✅ Session 负责**标记删除**并维护关系   |
| **批量新增**     | **`session.add_all()`**                | ✅ Session 负责**追踪和标识**所有新对象 |
|                  | **`execute(insert(), [...])`**         | ❌ **不归 Session 管**，直接发给数据库  |
| **批量删除**     | **`execute(delete(...))`**             | ❌ **不归 Session 管**，直接发给数据库  |
| **批量更新**     | **`execute(update(...).values(...))`** | ❌ **不归 Session 管**，直接发给数据库  |

## 数据更新

> [!NOTE]
>
> 核心要点：
>
> ​	SQLAlchemy Core 提供的 **`insert()`、`update()`、`delete()` 方式**更**灵活**，可以**使用 `where` 进行条件更新、删除**。
>
> 关键点：基于 Core 的操作中，**除了 `select()` 查询**，其他 **`insert()`、`update()`、`delete()` 增删改操作**都**不会经过 Session，直接面向数据库执行**，它只返回 **`rowcount` 本次操作影响的结果行**，所以**不会被 Session 追踪**。

### `insert()` 插入行数据

#### `insert().values()` 插入单条

```python
from sqlalchemy import insert

# 关键字参数形式：给定 ORM 模型对象对应的参数名与值，就像构造函数一样使用
result = await session.execute(insert(<ORM 模型对象>).values(<Column 列名>=<值>,...))
    
# 字典形式：一个字典代表一条行记录（ORM 模型对象）
result = await session.execute(insert(<ORM 模型对象>).values({'<Column 列名>': '<值>',...})) 
```

核心机制：**`execute()` 函数用于接收一个 `insert().values()` SQL 表达式并映射为一条 SQL 语句发送给数据库服务器执行**。

返回结果：

- **`rowcount`：查看影响结果行**

##### 示例

```python
async def work6():
    async with AsyncSession(engine) as session:
        # insert(<ORM 模型对象>).values(<Column 列1>=<值>,...)
        result = await session.execute(insert(User).values(name="Tom", age=18))
        # 返回影响的结果行
        print(result.rowcount)  # 1

        # insert(<ORM 模型对象>).values({'<Column 列名>': '<值>',...})
        result = await session.execute(insert(User).values({'name': 'Jerry', 'age': 19}))
        # 返回影响的结果行
        print(result.rowcount)  # 1

        await session.commit()
```

#### `insert()` 批量插入

```python
# 批量插入（传入字典列表，性能极高）
data = [
   {"name": "钢铁侠", "age": 40},
   {"name": "蜘蛛侠", "age": 18}
]
await session.execute(insert(<ORM 模型对象>).values(data))
```

关键点：**`execute(<SQL语句>, <插入的数据>)`，第二个参数 `data`** 是要**准备批量插入的数据（一个存有字典子元素的列表）**。

##### 示例

```python
async def work6():
    async with AsyncSession(engine) as session:
        datas = [
            {'name': 'Jerry', 'age': 19},
            {'name': 'Sarah', 'age': 14},
            {'name': 'Alan', 'age': 23},
            {'name': 'Alice', 'age': 43},
            {'name': 'Ocsy', 'age': 24},
            {'name': 'Kevin', 'age': 15},
            {'name': 'Bob', 'age': 55}
        ]

        result = await session.execute(insert(User).values(datas))
        # 返回影响的结果行
        print(result.rowcount)  # 插入了 7 行数据

        await session.commit()
```

### `update().values()` 修改行数据

#### 基本语法

```python
from sqlalchemy import update


# 关键字参数形式：给定 ORM 模型对象对应的参数名与值，就像构造函数一样使用
result = await conn.execute(update(<ORM 模型对象>).values(<Column 列名>=<新值>,...).[where(...)])
    
# 字典形式：一个字典代表一条行记录（ORM 模型对象）
result = await conn.execute(update(<ORM 模型对象>).values({'<Column 列名>': '<新值>',...}).[where(...)])
```

核心机制：**`execute()` 函数用于接收一个 `update().values()` SQL 表达式并映射为一条 SQL 语句发送给数据库服务器执行**。

返回结果：

- **`rowcount`：查看影响结果行**

#### 全部修改

关键点：**不加 `where()` 条件查询方法**，会直接**修改表中的所有行的指定 Column 列字段值**。

```python
async def work7():
    async with AsyncSession(engine) as session:
        # 不加 where() 条件 = 修改全部行
        result = await session.execute(update(User).values({'name': 'Jack'}))
        print(result.rowcount)  # 29
        

        # 不加 where() 条件 = 修改全部行
        result = await session.execute(update(User).values(name='Jack'))
        print(result.rowcount)  # 29

        await session.commit()
```

#### `where()` 条件修改指定行

关键点：**加 `where(<条件表达式>)` 条件查询方法**，根据 `<条件表达式>` **修改表中指定行的指定 Column 列字段值**。

```python
async def work8():
    async with AsyncSession(engine) as session:
        # 加了 where() 条件 = 修改指定行
        stmt = update(User).values(name="123", age=18).where(User.name == "Jack")
        result = await session.execute(stmt)
        print(result.rowcount)  # 24

        # 加了 where() 条件 = 修改指定行
        stmt = update(User).values({'name': '123', 'age': 18}).where(User.name == "Jack")
        result = await session.execute(stmt)
        print(result.rowcount)  # 24

        await session.commit()
```

### `delete()` 删除行数据

##### 基本语法

```python
from sqlalchemy import delete

await session.execute(delete(<ORM 模型对象>).[where(...)])	
```

核心机制：**`execute()` 函数用于接收一个 SQL 表达式并映射为一条 SQL 语句发送给数据库服务器执行**。

返回结果：

- **`rowcount`：查看影响结果行**

##### 逐行全部删除

关键点：**不加 `where()` 条件查询方法**，会直接**逐行删除表中的所有行记录**。

```python
async def work9():
    async with AsyncSession(engine) as session:
        # 不加 where() 条件 = 删除全部行
        result = await session.execute(delete(User))
        print(result.rowcount)  # 删除了 29 行

        await session.commit()
```

##### `where()` 条件删除

关键点：**加 `where(<条件表达式>)` 条件查询方法**，根据 `<条件表达式>` **删除表中指定行**。

```python
async def work9():
    async with AsyncSession(engine) as session:
        # 加了 where() 条件 = 删除满足条件的指定行
        result = await session.execute(delete(User).where(User.name == 'Tom'))
        print(result.rowcount)  # 删除了 5 行
        
        await session.commit()
```

## `select()` 数据查询

在 SQLModel 中，查询数据的方式有 2 种：

- **`execute()`** 由 SQLAlchemy Core 提供：功能最强大、最完善
- **`exec()`** 由 SQLModel 提供：**基于 `execute()` 之上**的，对**简单查询封装的简易写法，但不适用于复杂查询**

### `execute()` vs `exec()`

#### `execute()` 执行载体（Core）

##### 不同 `select()` 查询主体的对比

在 SQLAlchemy 中，使用 `session.execute()` 执行不同的查询主体（原生 SQL、Table 表达式、ORM 模型）时，其**返回的结果集类型**、**内部的数据结构**以及**是否会自动纳入 Session 的身份映射（Identity Map）追踪**有着明显的区别：

| **查询主体 (Executable)**                          | **返回的结果集对象**    | **遍历迭代出的元素类型**                                     |
| -------------------------------------------------- | ----------------------- | ------------------------------------------------------------ |
| **`text("SELECT...")`<br /> (原生 SQL)**           | `CursorResult`          | **`Row` 对象 (只读元组)<br />`[(1, 'Alice'), (2, 'Bob')] `** |
| **`select(User.__table__)` <br />(Core 表表达式)** | `CursorResult`          | **`Row` 对象 (只读元组)<br />`[(110178, 'Jack', 22)]`**      |
| **`select(User)`<br /> (ORM 模型对象)**            | `ChunkedIteratorResult` | **`Row` 包装的对象（只读元组）** <br />`[(User(name='Jack', age=22, id=1),)]`<br />(可通过 **`.scalars()` 取出每个元组中的 ORM 模型)** |

###### 是否会被 Session 追踪？

- **`text()` 原生 SQL** 和 **`User.__table__`**：这两种方式都只是在"**查数据**"。

  ​	得到的是数据库返回的**原始行列数据（Row 对象）**，它们只是**普通的值，和 ORM 模型类没有关系**，因此**不会被 Session 的 identity_map 记录和追踪** 。

- **`User` ORM 模型对象**：这种方式是在"**查对象**"。

  ​	把 `select()` 传给了 ORM 模型 `User`，SQLAlchemy 就会把查到的数据**自动封装成 `User` 类的实例对象**。

  ​	这些对象是有"身份"的，会被 Session **放进 `identity_map` 里进行管理**，并**开始被 Session 追踪。**

  ​	这意味着，在同一个 Session 中再次查询同一个主键的记录，得到的会是**同一个 Python 对象实例**，而不是一个新副本。

###### **`text()` 执行原生 SQL**

> 当使用 `text()` 时，SQLAlchemy 将其视为纯文本命令直接丢给驱动执行。
>
> - **返回对象**：`CursorResult`
> - **迭代结果**：`Row` 对象。可以通过 `row.name` 或 `row[1]` 访问，但它只是一个**普通的数据行**。
> - **ORM 追踪**：**不会**。Session 根本不知道这一行数据对应哪个 ORM 模型。

```python
# 执行原生 SQL
result = session.execute(text("SELECT id, name FROM users"))
res_all = result.all()

print(res_all)
# 输出结构示例: [(1, 'Alice'), (2, 'Bob')] 
# (注：2.0 中打印出来类似元组，实际是 Row 对象：[Row(id=1, name='Alice'), ...])
```

**💡 补充**：如果希望**纯 SQL 也能转化为被追踪的 ORM 对象**，需要使用 **`select(User).from_statement(text(...))`**。

###### **`User.__table__` 表达式**

> `User.__table__` 代表的是数据库中那张“表”的结构（Core 层），而不是 ORM 模型。
>
> - **返回对象**：`CursorResult`
> - **迭代结果**：`Row` 对象。包含的是表字段的值。
> - **ORM 追踪**：**不会**。因为查询的是“表”而不是“类”，Session 不会把这些散落的列数据组装成模型对象放进 `identity_map`

```python
# 执行 Core 表表达式
result = session.execute(select(User.__table__))
res_all = result.all()

print(res_all)
# 输出结构示例: [(1, 'Alice'), (2, 'Bob')] 
# 里面依然是扁平的、纯粹的列数据
```

###### **`User` ORM 模型对象**

> 这是标准且最常用的 ORM 查询方式。
>
> - **返回对象**：`ChunkedIteratorResult`
> - **迭代结果**：默认情况下，`result` 迭代出来的仍然是一个 `Row` 对象，但**行里的第一个元素是完整的 ORM 模型实例**。而**只要查询结果中包含了完整的 ORM 模型对象，SQLAlchemy 都会将它们自动添加到 `identity_map`（一级缓存/身份映射表）中**。
> - **ORM 追踪**：**是**。**`identity_map` 的触发是由“结果集的解析（Row Processing）”决定**的，所以返回的 `User` 实例会自动进入 Session 的 `identity_map`。对该对象的任何属性修改，在 `commit` 时都会被自动同步到数据库。

```python
# 执行 ORM 查询
result = session.execute(select(User))
res_all = result.all()

print(res_all)
# 输出结构示例: [(User(name='Jack', age=22, id=110178),), (User(name='Tom', age=13, id=110179),)]
# 【核心区别】你会发现每个 Row 内部包裹的是一个独立的 User 模型实例对象，形如 (User_Obj,)

# 使用 .scalars() 解构出列表中每个 ORM 模型对象
result = session.execute(select(User))
res_all = result.scalars().all()

print(res_all) 
# [User(name='Jack', age=22, id=110178), User(name='Tom', age=13, id=110179)] 
# 就是将列表中每个列表元素的元组给去掉了，而解构出元组中的元组 => ORM 模型对象
# 从 [(User,)] => [User]
```

###### 总结

| 方式                 | 适合场景                                         |
| :------------------- | :----------------------------------------------- |
| **`text()`**         | 复杂 SQL、需要数据库特有函数、性能优化           |
| **`User.__table__`** | 想用 Core API 又懒得写 SQL 时（**不推荐混用**）  |
| **`User` ORM 模型**  | **日常开发首选**，享受对象式操作和自动追踪的好处 |

> 💡 建议：**日常开发优先用 ORM 模型方式**，只有当 SQL 非常复杂、ORM 表达不出来时才考虑 `text()`。而 `User.__table__` 这种方式在 ORM 场景下基本用不上，属于混合风格的写法，不推荐使用。

#### `exec()` 执行载体（ORM）

在 SQLModel 中，有 2 种方式可以执行 `select()` 查询：

- **`execute()`**（SQLAlchemy）：

  > 执行结果：返回一个**元组（生成器），每个元组元素都是一个`Row` 原始行对象（一个 `Row` 对象 = 一条行记录）**

  后续可通过 **`scalars()`、`scalar()`** 等方法，依次解构出每条 `Row` 原始行并**自动映射为对应 ORM 模型对象**。

- **`exec()`**（SQLModel）：

  > 执行结果：返回一个 **ORM 模型实例元组（生成器）（元组中每个元素 = 一个 ORM 模型对象 = 一条行记录）**


这 2 个方法执行后都会返回一个 **`ChunkedIteratorResult`** 查询结果集对象，它是一个**可迭代的生成器**。

##### 核心缺陷（仅适合单表简单查询）

> [!IMPORTANT]
>
> SQLModel 的 `exec()` 是对 SQLAlchemy 的 `execute()` 的**封装和简化**，旨在提供更好的**类型提示**和**开发体验**，但它也仅仅主要优化了**查询单个实体（`select(Model)`）**的场景。
>
> 注意：`user = result.all()` **接收的变量名必须不一致**，**否则** Session **始终保存最后一个同名变量覆盖到 `identity_map` 集合中**。

##### 示例

- **同一 ORM 模型的单行、多行记录**：

  ```python
  async def work3():
      async with AsyncSession(bind=engine) as session:
          # 查询多个，SQLAlchemy 会自动将查询结果映射成 ORM 模型对象（User）。以 ORM 形式
          result = await session.execute(select(User))
          users = result.scalars().all()
  
          print(users)
  
          print(session.identity_map.keys())
          # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None), (<class '__main__.User'>, (110213,), None), (<class '__main__.User'>, (110214,), None), (<class '__main__.User'>, (110215,), None), (<class '__main__.User'>, (110216,), None), (<class '__main__.User'>, (110217,), None), (<class '__main__.User'>, (110218,), None), (<class '__main__.User'>, (110219,), None), (<class '__main__.User'>, (110220,), None), (<class '__main__.User'>, (110221,), None), (<class '__main__.User'>, (110222,), None), (<class '__main__.User'>, (110223,), None), (<class '__main__.User'>, (110224,), None), (<class '__main__.User'>, (110225,), None), (<class '__main__.User'>, (110226,), None)])
  
          # 查询单个，SQLAlchemy 会自动将查询结果映射成 ORM 模型对象（User）。以 ORM 形式
          result = await session.exec(select(User).where(User.id == 110212))
          user = result.all()
  
          print(user)
  
          print(session.identity_map.keys())
          # dict_keys([(<class '__main__.User'>, (110212,), None)])
  
          # 查询单个，SQLAlchemy 会自动将查询结果映射成 ORM 模型对象（User）。以 Core SQL 形式
          result = await session.exec(
              select(User).from_statement(
                  text("SELECT * FROM user_test WHERE id = 110215")
              )
          )
  
          user2 = (
              result.all()
          )  # 💡 接收的变量名必须不一致，否则 user2 的内容会覆盖前面的 user
  
          print(user2)
  
          print(session.identity_map.keys())
          # dict_keys([(<class '__main__.User'>, (110212,), None), (<class '__main__.User'>, (110215,), None)])
  ```

###### 与 `execute()` 的行为对比

| 查询场景                                                     | `session.exec()` 的行为                                      | `session.execute()` 的行为                                   | 推荐方式        |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :-------------- |
| **查询单个完整模型** 例如 `select(User)`                     | ✅ **直接返回** `ScalarResult` 或模型对象，提取数据最方便     | 返回 `Result` 对象<br />**需用 `.scalars()` 提取**           | **`exec()`**    |
| **查询多个指定字段** <br />`select(User.name, User.age)`     | ⚠️ **行为异常或报错**。<br />部分版本仅返回第一个字段的值，而非预期的元组 | ✅ **返回正常** `Row` 对象，可获取所有字段                    | **`execute()`** |
| **联表查询 (Join)** <br />`select(User, Address).join(Address)` | ⚠️ **可能无法处理**。<br />返回结果可能不完整，或直接抛出类型错误 | ✅ **返回正常** `Row` 对象，包含所有关联的模型实例            | **`execute()`** |
| **聚合/函数查询** <br />`select(func.count(User.id))`        | ⚠️ **行为取决于具体版本**。<br />部分场景下需要额外处理才能获取聚合值 | ✅ **行为明确**。<br />使用 `.scalar()` 或 `row[0]` 可稳定获取结果 | **`execute()`** |
| **返回数据类型**                                             | **不固定**：<br />根据语句（可能错误地）尝试推断，有时会丢失数据 | **固定**：<br />始终返回 `Result`，其内容为 `Row` 对象或标量值，结构清晰 | **`execute()`** |

###### 总结

1. **简单场景用 `exec()`**：当**只查询一个完整的模型**（如 `select(Hero)`）时，`exec()` 语法更简洁，是**首选**
2. **复杂场景必须用 `execute()`**：一旦查询涉及**多列、联表、聚合函数或原生SQL (`text()`)**，务必使用 `session.execute()`，以保证结果的完整性和正确性

鉴于 `execute()` 在复杂查询场景下的绝对优势，以及SQLAlchemy本身强大的功能，一个非常实用的策略是：**彻底放弃 `exec()`，在项目中统一使用 `execute()`**。这样既能避免混淆和潜在的错误，也让代码风格更一致，且能充分利用SQLAlchemy的所有特性。

### 基础查询

> [!IMPORTANT]
>
> 在 SQLAlchemy  Core 中，通过 `select()` 执行查询分为 **基本查询**、**条件筛选**、到**多表关联**；获取到的**查询结果**是**接近原生数据库的“行（Row）数据”**，而不是 SQLModel 的模型对象，由于不需要进行二次转换，所以**执行效率极快**。

> 注：**`select` 函数需要额外通过 `sqlmodel` 或 `sqlalchemy` 模块引入使用！**

```python
from sqlmodel import SQLModel, select # 额外引入
from sqlalchemy.ext.asyncio import create_async_engine

class <表类名> (SQLModel, table=True):
    ...

engine = create_async_engine(...)
```

- 可以选择**查询整张表的字段**，或者**只查询需要的几个 Column 列字段**（在大型查询中**只查特定列**可以**显著节省内存和带宽**）。

#### 单表查询

- **`select(<ORM 模型对象>)` 查询整张表的所有 Column 结果列（相当于 `SELECT * FROM <表名>;`）**

  ```python
  from sqlalchemy import select
  
  # 查询所有用户
  result = await session.execute(select(User))
  users = result.scalars().all()  # List[User]
  
  # 查询单个用户（按主键）
  result = await session.execute(select(User).where(User.id == 1))
  user = result.scalar_one_or_none()  # User | None
  
  # 查询第一个匹配
  result = await session.execute(select(User).where(User.age > 18).limit(1))
  user = result.scalars().first()  # User | None
  ```

- **`select(<ORM 模型对象>.<Column 列>,...)` 查询表的指定 Column 结果列（相当于 `SELECT x,y,z FROM <表名>;`）**

  ```python
  async def select_execute_part():
      async with engine.connect() as conn:
          # 查询语句
          statement = (
              # 只查询指定 Hero 表的 Column 列 (name, age)
              select(Hero.name, Hero.age)
          )
  
          result = await conn.execute(statement)
  
          data_list = result.all()
          print(len(data_list))  # 6
  
          for row in data_list:
              print(row)
              '''
              每一行记录（元组）：
              ('张三', 18)
              ('李四', 19)
              ('王五', 20)
              ('赵六', 21)
              ('钱七', 22)
              ('孙八', 23)
              '''
  ```

#### 多表查询（作为 `FORM` 数据源）

- **`select(<ORM 模型对象A>,<ORM 模型对象B>,...)`** 查询两张表的**并集**（相当于 **`SELECT * FROM <表名A>, <表名B>,...`**）

核心要点：当 `select()` 出现**多个 ORM 模型对象**时，表示都**作为 `FROM` 子句的 “数据源”**，**区别在于哪张表在前，在后**；

- 默认情况下，**`select()` 的 第一个ORM 模型对象** 会被 SQLAlchemy **自动推导解析为 `FORM` 子句后面紧跟着的 “主表”**。

```python
async def work1():
    async with AsyncSession(engine) as session:
        # join(): 内连接、自动将 Article 与 Auther 两张表通过 ON 连接起来，自动推断主外键关联关系
        result = await session.execute(select(Article, Author))
        
        print(select(Article, Author).compile())
        """
        SELECT * FROM article, author
        """
        
        print(
            result.all()
        )  # ⚠️：如果要获取所有列（ORM 模型对象），千万不要使用 scalars()，否则只会返回第一列
        
        """
        [
            (Article(...), Author(...)),
            (Article(...), Author(...)),
            (Article(...), Author(...)),
            (Article(...), Author(...)),
            (Article(...), Author(...)),
        ]
        """
```

##### 核心缺陷（笛卡尔积）

​	当 **`select(<表A>,<表B>)` 多表查询**时，如果**没有正确的 `where()` 连接条件**，或者**连接条件不能唯一确定匹配关系**，就会产生 **"所有行 × 所有行"** 的爆炸式重复，**每条行记录都会有重复 Column 列数据**。

​	产生类似于**笛卡尔积**的过滤效果，即**两张表之间所有可能的组合**。

如下：

> 运算过程：
>
> ![](media/笛卡尔积实例.png)
>
> 运算结果：
>
> ![](media/笛卡尔积运算.png)

而 **`select(<表A>,<表B>).where()`** 就是在 **表A * 表B** 的**所有查询行记录（乘积）中做 `where` 条件过滤。**

###### 举例

假设有 文章表、作者表：

- `Article` 文章表有 3 条记录
- `Author` 作者表有 2 条记录

执行 `select(Article, Author)` 之后，生成 `SELECT * FROM article, author`，找出两张表之间所有可能的组合（笛卡尔积）。

**结果**：3篇文章 × 2个作者 = 6条记录

```
Article1 | 张三
Article1 | 李四    ← 不匹配的数据也出现了
Article2 | 张三
Article2 | 李四
Article3 | 张三
Article3 | 李四
```

#### `select(<ORM 模型对象>.c)` 查询指定列

- **`select(<ORM 模型对象>.column)` 只查询指定 Column 列（相当于 `SELECT <Column 列1>, <Column 列2>... FROM <表名>`）**

```python
async with AsyncSession(engine) as conn:
	# 查询 <ORM 模型对象> 表的指定字段（SELECT <Column 列1>, <Column 列2>... FROM <表名>;）
    statement = select(<ORM 模型对象>.<Column 列名1>, <ORM 模型对象>.<Column 列名2>, ...)
    
    # 执行查询：result => select() 查询结果
    result = await conn.execute(statement)
```

示例：

```python
# 只查询特定字段
result = await session.execute(select(User.name, User.age))
rows = result.all()  # List[Row]，每个 Row 是 (name, age) 元组 [('Jack', 22), ('Tom', 13)]

for row in rows:
    print(f"姓名: {row.name}, 年龄: {row.age}")
    # 或使用索引: row[0], row[1]
```

#### 查询结果限制

##### `distinct()` 结果去重

在通过 `select()` 进行数据查询时，去重主要有两种场景：

1. **全列完全去重**：去除**查询结果集**中**一整行**或**选定 Column 列**的**值**完全**重复**的**若干条行数据**（SQL 中的 `DISTINCT`）。
2. **指定单列去重**：只**根据某一个 Column 列字段去重**，同时**还能获取其他字段的数据**
   - **`group_by` 分组去重**
   - PostgreSQL 特有的 **`distinct(col)`**

###### 全列完全去重

```python
select(<表类名>.<Column 列>,...)
.distinct()
```

> [!IMPORTANT]
>
> ⚠️注意：**`select()` 中千万不要尝试获取所有 Column 列（`select *`）** ，因为这样数据库会对比**整张表的所有字段**（包括 `id` 主键）。因为 **`id` 是唯一**的，所以这种情况下 **`distinct()` 将不会起任何去重作用**。**去重时请务必指定具体要查询的列**。
>
> 核心要点：数据库遵循 **“先查结果，再将结果去重”** 的机制。

```python
async def select_common():
    # 查询所有结果
    await select_execute_where(
        select(User)
        # SELECT * FROM public.users;
    )
    '''
        (1, '张三', 18, '男', '上海')
        (2, '张三', 18, '男', '上海')
        (3, '张三', 18, '男', '上海')
        (4, '钱七', 22, '男', '杭州')
        (5, '钱七', 22, '男', '杭州')
        (6, '钱七', 22, '男', '杭州')
        (7, '孙八', 23, '女', '深圳')
        (8, '周九', 24, '男', '深圳')
        (9, '吴十', 25, '女', '上海')
        (10, '吴十', 25, '女', '上海')
        (11, '吴十', 25, '女', '上海')
        (12, '赵六', 21, '女', '北京')
        (13, '黑十一', 56, '男', '北京')
        (14, '黑十一', 56, '男', '北京')
        (15, '黑十一', 56, '男', '北京')
    '''

    # distince() 去重
    await select_execute_where(
        select(User.name, User.city)   # User 这样会把所有行都查出来，去重失效
        .distinct()
        # SELECT name, city FROM users DISTINCT;
        # 去除 name，city 列值都完全重复的行
    )
    '''
    ('周九', '深圳')
    ('吴十', '上海')
    ('张三', '上海')
    ('黑十一', '北京')
    ('钱七', '杭州')
    ('赵六', '北京')
    ('孙八', '深圳')
    '''
```

###### 指定列去重，并输出所有列

定义：如果使用的是 **PostgreSQL**，它提供了一个非常强大的语法：**`DISTINCT ON (列名)`**。

核心作用：可以**根据“某一个 Column 列字段”去重**，同时**顺便把这一行的其他字段（包括 `id` 唯一主键）也查出来**。

在 SQLAlchemy 中，可以**直接给 `.distinct()` 传参**来实现：

```python
select(<表类名>.<Column 列>,...)
.distinct(<去重的参考 Column 列>)
```

> [!NOTE]
>
> 注：该语法仅在 PostgreSQL 等少数**支持 `DISTINCT ON` 的数据库中有效**。如果用的是 SQLite 或 MySQL，则需要通过子查询或窗口函数（Window Functions）来实现类似的需求。

示例：

```python
async def select_common():
    # 查询所有结果
    await select_execute_where(
        select(User)
        # SELECT * FROM public.users;
    )
    '''
        (1, '张三', 18, '男', '上海')
        (2, '张三', 18, '男', '上海')
        (3, '张三', 18, '男', '上海')
        (4, '钱七', 22, '男', '杭州')
        (5, '钱七', 22, '男', '杭州')
        (6, '钱七', 22, '男', '杭州')
        (7, '孙八', 23, '女', '深圳')
        (8, '周九', 24, '男', '深圳')
        (9, '吴十', 25, '女', '上海')
        (10, '吴十', 25, '女', '上海')
        (11, '吴十', 25, '女', '上海')
        (12, '赵六', 21, '女', '北京')
        (13, '黑十一', 56, '男', '北京')
        (14, '黑十一', 56, '男', '北京')
        (15, '黑十一', 56, '男', '北京')
    '''

    # distinct(<Column 列>)：根据指定 Column 列去重，并允许输出该行的其他列（包括 id 主键）
    # DISTINCE ON ()
    await select_execute_where(
        select(User)
        .distinct(User.city)
        # SELECT DISTINCT ON (city), * FROM users DISTINCT;
        # 根据 city 城市去重，但是要输出所有列（包括 id 主键）
    )
    '''
    (9, '吴十', 25, '女', '上海')
    (15, '黑十一', 56, '男', '北京')
    (5, '钱七', 22, '男', '杭州')
    (8, '周九', 24, '男', '深圳')
    '''
```

###### 核心区别

| 方式                             | 说明                                                         |
| -------------------------------- | ------------------------------------------------------------ |
| **`select(<列>).distinct()`**    | **会对比所有行的所有 Column 列**，**包括 `id` 唯一主键**，若**输出所有列**，则**去重失效** |
| **`select(...).distinct(<列>)`** | **只对比所有行的指定 Column 列**，**不会对比 `id` 唯一主键**，可以**输出任意列** |

##### `order_by()` 结果排序

###### 基本概念

核心作用：根据**一个或多个 Column 指定列**对**最终输出展示的 `SELECT` 查询结果**进行**排序**处理。

取值：

- **`ASC`（默认）：升序（从小到大）**
- **`DESC`：降序（从大到小）**

注：若**指定参考排序的 Column 列是 `NULL` 空值**时，则 **`NULL` 空值默认为最大值**。

> [!IMPORTANT]
>
> **`sqlalchemy` 模块**提供了 **`asc()` 和 `desc()` 两个方法**，分别代表：
>
> - **`asc(<Column 列>)`：按指定 Column 列升序（从小到大）**
> - **`desc(<Column 列>)`：按指定 Column 列降序（从大到小）**
>
> 注：也可以**不使用 `asc()`，`order_by()` 方法中规定，除了 `desc()` 是显式降序之外，其他都是升序**！

###### `asc()` 升序

```python
from sqlmodel import asc

# 升序
select()
.order_by(
	asc(<表类名>.<Column 列>,...),
    # 或者不写 asc()，效果一样，都是升序
    <表类名>.<Column 列>
)
```

示例：

```python
async def select_common13():
    # 查询所有结果
    await select_execute_where(
        select(Student)
        # SELECT * FROM public.student;
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''

    # order_by() 排序 ORDER BY
    await select_execute_where(
        select(Student)
        .order_by(asc(Student.city)) # 或者 .order_by(Student.city)
        # SELECT * FROM public.student ORDER BY city ASC;
        # 按城市字符串的 Unicode 编码值升序排序
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (14, '白十二', 57, '女', '上海', None)
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    '''
```

###### `desc()` 降序

```python
from sqlmodel import desc

# 降序
select()
.order_by(
	desc(<表类名>.<Column 列>,...)
)
```

示例：

```python
async def select_common14():
    # 查询所有结果
    await select_execute_where(
        select(Student)
        # SELECT * FROM public.student;
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''

    # order_by() 排序 ORDER BY
    await select_execute_where(
        select(Student)
        .order_by(desc(Student.age))
        # SELECT * FROM public.student ORDER BY age DESC;
        # 按年龄值降序排序
    )
    '''
    (14, '白十二', 57, '女', '上海', None)
    (13, '黑十一', 56, '男', '北京', None)
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    '''
```

###### 组合使用

```python
# 注，升序与降序可以组合一起使用，按照编写顺序决定先降序还是升序
select().order_by(desc(...), asc(...)) # 先按指定 Column 列降序，再按指定 Column 升序排序
select().order_by(asc(...), desc(...)) # 先按指定 Column 列升序，再按指定 Column 降序排序
```

示例：

```python
async def select_common15():
    # 查询所有结果
    await select_execute_where(
        select(Student)
        # SELECT * FROM public.student;
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''

    # order_by() 排序 ORDER BY
    await select_execute_where(
        select(Student)
        .order_by(asc(Student.city), desc(Student.id))
        # SELECT * FROM public.student ORDER BY city ASC, id DESC;
        # 按城市字符串的 Unicode 编码值升序排序，如果城市相同，则按 id 值降序排序
    )
    '''
    (14, '白十二', 57, '女', '上海', None)
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (13, '黑十一', 56, '男', '北京', None)
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    '''
```

##### `limit(n)` 限制结果行数

核心作用：**限制输出的查询结果为前 `n` 条行数**。

```python
select()
.limit(<只返回的前 n 行数>)
```

示例：

```python
async def select_common11():
    # 查询所有结果
    await select_execute_where(
        select(Student)
        # SELECT * FROM public.student;
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''

    # like() 模糊查询 LIKE
    await select_execute_where(
        select(Student)
        .limit(4)
        # SELECT * FROM public.student LIMIT 4;
        # 只返回前 4 行数据
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    '''
```

##### `offset(n)` 跳过指定行数

核心作用：**跳过查询结果集中的前 `n` 行记录，返回后面的行记录**。

```python
select()
.offset(<要跳过的行数>)
```

示例：

```python
async def select_common12():
    # 查询所有结果
    await select_execute_where(
        select(Student)
        # SELECT * FROM public.student;
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''

    # like() 模糊查询 LIKE
    await select_execute_where(
        select(Student)
        .offset(4)
        # SELECT * FROM public.student OFFSET 4;
        # 跳过前 4 行数据，只返回后面的所有数据
    )
    '''
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''
```

#### `.compile()` 输出原始 SQL

核心作用：**输出 `select()` 查询编译后的原始 SQL 语句**。

```python
sql = select(Pydantic_test).where(Pydantic_test.name == '张三').compile()
print(sql)

'''
SELECT pydantic_test.id, pydantic_test.name 
FROM pydantic_test
WHERE name = '张三';
'''
```

##### 内部流程解析

```python
# 1. 查询代码
select(Pydantic_test).where(Pydantic_test.name == '张三')

# 2. 内部完整流程
# Step 1: 获取专属的 Mapper 映射器（ORM 模型类属性 -> Column 表列字段的映射规则）
mapper = Pydantic_test.__mapper__  # ⭐ 直接通过类属性获取

# Step 2: 获取表结构
table = mapper.table  # 引用 User 表结构对象
# table 就是 registry.metadata.tables['users']

# Step 3: 解析属性映射
name_column = mapper.properties['name']  # 获取 age 属性的映射
# 得到 Column 对象：table.c.name

# Step 4: 构建表达式树
where_clause = name_column == '张三'  # 生成 BinaryExpression 对象

# Step 5: 编译为 SQL
compiled = select(table).where(where_clause).compile()
# 生成：SELECT pydantic_test.id, pydantic_test.name 
#      FROM pydantic_test 
#      WHERE name = '张三';

# Step 6: 执行查询
rows = session.execute(compiled)  # 返回行数据

# Step 7: 结果映射（通过 Mapper）
objects = []
for row in rows:
    obj = mapper.class_()  # 创建 User 实例
    # 通过 Mapper 将列值映射到属性
    obj.id = row.id
    obj.name = row.name
    obj.age = row.age
    objects.append(obj)
```

### 解析查询结果

#### 核心方法

| 说明                                 | 方法                                           |
| ------------------------------------ | ---------------------------------------------- |
| 获取所有**ORM 模型对象**列表         | `result.scalars().all()`                       |
| 获取所有**行数据**列表               | `result.all()`                                 |
| 获取一个**ORM 模型对象**（已知唯一） | `result.scalar_one()`                          |
| 获取一个**模型对象**（可能不存在）   | `result.scalar_one_or_none()`                  |
| 获取一个**字段值**（已知唯一）       | `result.scalar_one()`                          |
| 获取一个**字段值**（可能不存在）     | `result.scalar_one_or_none()`                  |
| 获取**聚合值**（COUNT/SUM）          | `result.scalar()`                              |
| 只取**第一行**                       | `result.first()` 或 `result.scalars().first()` |

> 注意：**`execute()`、`exec()`** 返回的**结果**是一个**生成器**，所以以上方法**只能调用一次，后续再次调用它会报错**！

#### 不同 `select()` 查询主体的结果对比

在 SQLAlchemy 中，使用 `session.execute()` 执行不同的查询主体（原生 SQL、Table 表达式、ORM 模型）时，其**返回的结果集类型**、**内部的数据结构**以及**是否会自动纳入 Session 的身份映射（Identity Map）追踪**有着明显的区别：

| **查询主体 (Executable)**                          | **返回的结果集对象**    | **遍历迭代出的元素类型**                                     |
| -------------------------------------------------- | ----------------------- | ------------------------------------------------------------ |
| **`text("SELECT...")`<br /> (原生 SQL)**           | `CursorResult`          | **`Row` 对象 (只读元组)<br />`[(1, 'Alice'), (2, 'Bob')] `** |
| **`select(User.__table__)` <br />(Core 表表达式)** | `CursorResult`          | **`Row` 对象 (只读元组)<br />`[(110178, 'Jack', 22)]`**      |
| **`select(User)`<br /> (ORM 模型对象)**            | `ChunkedIteratorResult` | **`Row` 包装的对象（只读元组）** <br />`[(User(name='Jack', age=22, id=1),)]`<br />(可通过 **`.scalars()` 取出每个元组中的 ORM 模型)** |

##### 迭代结果时触发 ORM 映射

> [!IMPORTANT]
>
> 核心要点：**`identity_map` 的触发是由“结果集的解析（Row Processing）”决定**的。
>
> **只要查询结果中包含了 ORM 模型对象，SQLAlchemy 都会将它们自动添加到 `identity_map`（一级缓存/身份映射表）中**，
>
> 一旦一个对象被添加到了 `identity_map`（身份映射表）中，就**100% 意味着它已经被当前的 Session 追踪（Tracked）了**。

简单来说：

- 只有当 **`select()` 查询出来的是完整的 SQLAlchemy 模型（一整条行记录）**，才会被**自动映射为  ORM 模型对象**，并**添加到 `identity_map` 缓存集合中，被 Session 追踪**

  如：`select(User)`

- 如果只是**查询指定列**，那么就仅仅是一个**原始数据体**而已。如 `select(User.name)`

###### 映射过程

1. SQLAlchemy 向数据库发送 SQL 并拿到所有的数据行（Rows）

2. 在**对内部的 `Result` 对象**进行**`for...in` 迭代**、**`scalars()`、`all()`.**.. 等方式解析**获取查询结果**时，会**调用 `Mapper`（映射器）**，**开始将 `Row` 行对象映射为 ORM 模型**

3. **关键点**：在**把每一行数据转化为 ORM 模型对象**时，它会**拿着主键去 `identity_map` 检查**。如果**没有**，就创建对象并**塞进 `identity_map`**

   > 注：`scalars()`、`.all()` 仅仅是一个**数据提取**的**解构工具**而已。

> 💡触发时机：在**对 `execute()`、`exec()` 返回的结果开始迭代获取、且被赋值为一个变量接收**时，就会**触发 Mapper 自动映射为 ORM 模型**，并**添加到 `identity_map` 集合中**。
>
> > [!WARNING]
> >
> > 注意：**不同的查询结果，必须要使用不同的变量名接收**，**若使用的是同一个变量接收，后者保存的 ORM 模型对象会覆盖 `identity_map` 集合中的数据。**
>
> ```python
> async def work15():
>     async with AsyncSession(bind=engine) as session:
>         result = await session.execute(select(User))
>         print(result.all())
>         # ❌️ 没有使用变量接收，不会保存到 identity_map 集合中，自然不会被 Session 追踪
> 
>         print(session.identity_map.keys())  # dict_keys([])
> 
>         # ==========================================
> 
>         result2 = await session.execute(select(User))
>         users = result2.all()
>         # ✅️ 使用变量接收，会保存到 identity_map 集合中，自然会被 Session 追踪
> 
>         print(session.identity_map.keys())
>         # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None), (<class '__main__.User'>,...])
> 
>         # ==========================================
>         result2 = await session.execute(select(User).where(User.id == 110211))
>         users = result2.all()
>         # ❌️ 使用的是同一个变量接收，后者保存的 ORM 模型对象会覆盖 identity_map 集合中的数据
> 
>         print(session.identity_map.keys())
>         # dict_keys([(<class '__main__.User'>, (110211,), None)])
> ```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQLAlchemy 查询结果映射ORM模型流程.png" style="zoom:60%;" />

###### 示例

```python
class User(SQLModel, table=True):
    ...

async def work8():
    async with AsyncSession(engine) as session:
        # ✅️ 查询一个完整的 SQLAlchemy 模型
        result = await session.exec(select(User))
        # result: 由一个个元组（包含 User 对象）组成的可迭代生成器对象

        users = result.all()
        # 等价于 result.scalars().all()，会自动 ORM 模型映射并添加到 identity_map 中
        # users: 由一个个 ORM 模型对象（User）组成的列表

        print(users)
        # [(User(name='Jack', age=22, id=110178),), (User(name='Tom', age=13, id=110179),)]

        print(session.identity_map.keys())  # ✅️ 已被自动添加到 identity_map 中
        # dict_keys([(<class '__main__.User'>, (110178,), None), (<class '__main__.User'>, (110179,), None)])

    async with AsyncSession(engine) as session:
        # ❌️ 只查询一个 SQLAlchemy 模型中的指定列
        columns = await session.exec(select(User.name, User.age))

        print(columns.all())  # ❌️ 仅仅是一个原始数据
        # [('Jack', 22), ('Tom', 13)]

        # ❌️ 不会自动 ORM 模型映射并添加到 identity_map 中
        print(session.identity_map.keys())
        # dict_keys([])
```

##### Row 行对象的属性映射机制

​	在 SQLAlchemy 中**使用 `execute()` 获取查询结果**之后，可以像 “黑盒” 一样**直接通过 `.` 操作符访问 `Row` 行对象的具体属性**，而**恰好还对应着查询结果行的 Column 列名**。

如下：

```python
async def work5():
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User))
        '''
        SELECT id, name, age FROM public.user;
        '''
        print(result.all())
        # [(User(id=1, name=Jack, age=18))]

        for user_row in result: # 💡 开始映射为 ORM 模型，并添加到 identity_map 集合中
            print(user_row, type(user_row))  # Row 元组，元组内是一个 User ORM 模型对象
            user: User = user_row[0]  # 拿到 User 对象
            # 类型声明为 SQLAlchemy ORM 模型类来接收，支持 IDE 类型代码提示

            print(user)
            print(user.id, user.name, user.age)
            # 1 Jack 18
            # ...
```

###### 核心原理

在 Python 端，SQLAlchemy 会**把 `select()` 返回行记录包装**成了一个**特殊的 Python 对象**。

这个对象不是普通的元组（Tuple），而是一个 **`Row` 对象**。它**能够知道 `Row` 行对象对应 `select()` 查询结果行中具体某个属性 的原因**可以归结为以下两个**核心机制**：

- **映射字典**：元组背后的“隐藏地图”

  当**通过 `for ..in` 迭代、`all()`、`first()`、`scalars()`.... 等方式获取 `Row` 行对象**时，看起来打印出来是 `(16, 0, ...)`，但它的内部结构其实携带了一个**字段名到索引的映射字典（Mapping）**。

  在每个 `Row` 对象内部有 2 个核心属性：

  - **`_data`：外部直接引用的 Tuple 元组**
  - **`_fields`**：**由 Mapper 映射的查询结果行记录的 Column 列**

  ```python
  # 模拟 Row 对象的内部伪代码
  class Row:
      def __init__(self):
          self._data = (User(id=1, name=Jack, age=18),), # 实际的数据流（平铺的元组）
          self._fields = {"id": 1, "name": "Jack", "age": 3} # 隐藏的地图（由 Mapper 映射查询行记录的结果列）
  ```

  这一切都是在 **`execute()` 返回结果后，自动通过 Mapper 映射器建立的模型**。

- **Python 的动态属性拦截获取（`__getattr__`）**

  当在**运行时**，通过 **`row.name` 访问 `Row` 对象实例中的某个属性**时，会**自动触发 `Row` 类的 `__getattr__` 属性访问拦截器**：

  - Python **收到拦截通知**后，会直接**去 当前 `Row` 实例对象的 `_fields` 隐藏属性**中**根据 `name` 属性名获取到对应的值**
  - 最后把结果 `'Jack'` 返回给外部 

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/Row 行对象映射原理.png" style="zoom:55%;" />

> [!NOTE]
>
> 总结：
>
> 1. 在 **`for ..in` 迭代、`all()`、`first()`、`scalars()`.... 等方式获取查询结果**的时候
> 2. Python **实时动态**地**把每一条行记录封装成 `Row` 行对象**
>    1. **每一条行记录**中的 **Column 列和值** 以 **键值对** 的形式**映射成 `Row` 行对象的 `_fields` 隐藏属性**
> 3. 最后**把每一个 `Row` 行对象中的 `_fields` 结果提取成一个 元组 `_data` 返回给外部查看**

验证：

```python
# 1. 通过属性访问（目前用的）
print(row.id)   # 1

# 2. 通过动态字典键访问（类似字典）
print(row["id"])  # 1

# 3. 查看它所有的隐藏地图（映射关系）
print(row._mapping)  # {'id': 1, 'name': 'Jack', 'age': 18}
```

#### `for x in` 迭代器逐行获取

*适合数据量极大的情况，省内存*

##### `execute(<ORM 模型对象>)` 方式

描述：返回一个 **`ChunkedIteratorResult` 对象（查询结果集）**，它是一个 **`yield` 迭代器**，可通过 **`for ... in ...` 循环逐行遍历获取**。

1. 在 `ChunkedIteratorResult` 迭代器中（查询结果集）中：
   - **生成器迭代出来的每个元素都是一个元组【`Row` 对象（行记录）】**
     - **每个元组元素**都是**一个或多个 ORM 模型对象** 或者**指定查询的一个或多个 Column 结果列**。
2. **额外创建一个变量接收 `execute()` 的查询结果**，**数据类型声明**为**指定的 ORM 模型**，这样就能有 IDE 类型代码提示了

```python
async def work5():
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User))

        for user_row in result: # 💡 开始映射为 ORM 模型，并添加到 identity_map 集合中
            print(user_row, type(user_row))  # Row 元组，元组内是一个 User ORM 模型对象
            user: User = user_row[0]  # 拿到 User 对象
            # 类型声明为 SQLAlchemy ORM 模型类来接收，支持 IDE 类型代码提示

            print(user)
            print(user.id, user.name, user.age)
            """
            (User(name='Trent', age=20, id=110226),) <class 'sqlalchemy.engine.row.Row'>
            name='Trent' age=20 id=110226
            110226 Trent 20
            ...
            """
            
		print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110226,), None), (<class '__main__.User'>, (110212,), None),...])
```

##### `exec(<ORM 模型对象>)` 方式

描述：返回一个 **`ChunkedIteratorResult` 对象（查询结果集）**，它是一个 **`yield` 迭代器**，可通过 **`for ... in ...` 循环逐行遍历获取**。

1. 在 `ChunkedIteratorResult` 迭代器中（查询结果集）中：
   - **每个迭代出来的元素都是一个 `.scalars()` 提前解构后的 ORM 模型对象（一条行记录）**

```python
async def work5():
    async with AsyncSession(bind=engine) as session:
        result = await session.exec(select(User))
        print(result)
        for user in result: # 💡 开始映射为 ORM 模型，并添加到 identity_map 集合中
            print(user, type(user))
            """
            name='Tom' age=13 id=110211 <class '__main__.User'>
            name='Jerry' age=12 id=110212 <class '__main__.User'>
            name='Jack' age=18 id=110213 <class '__main__.User'>
            name='Rose' age=18 id=110214 <class '__main__.User'>
            name='Lucy' age=20 id=110215 <class '__main__.User'>
            name='Lily' age=19 id=110216 <class '__main__.User'>
            name='Tom' age=13 id=110217 <class '__main__.User'>
            """
            
		print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None),...])
```

#### `scalar()` 解包获取第一行第一列

核心作用：**解包**获取 **`select()` 查询结果集中的第一行 -> 第一列的值**，如果**结果为空**则**返回 `None`**。

##### `execute()` 方式（Row）

核心关键点：**根据 `select()` 查询返回的不同结果，有不同的处理方式**。

> [!IMPORTANT]
>
> 核心要点：把 **`select()` 查询结果想象成一个列表，列表中包含着多个元组，元组中包含一个或多个 ORM 模型对象**。
>
> - **列表 = 查询结果**
>   - **列表元素（元组） = 行记录**
>     - **元组元素= 一个 或 多个 ORM 模型对象**
>
> 关键点：
>
> ​	`scalar()` 就像**剥洋葱**，把结果外层的**列表**和内层的**元组**全部剥掉，直接把**最核心的 ORM 模型对象 | Column 列值返回**。

###### Row 解包 → 第一个 ORM 模型对象

核心要点：当 **`select()` 查询的结果是完整的行记录（ORM 模型对象）**时，最终**得到查询结果（行记录）中的第一条行记录，即第一个 ORM 模型对象**。

> 过程：**`[(User(name='Tom', age=13, id=110211),)]` → `(User(name='Tom', age=13, id=110211),)` → `User` 对象**
>
> - **`→` = 解包**
>
> 返回结果：**得到查询结果（行记录）中的第一个 ORM 模型对象**。

```python
async def work12():
    # 获取完整行记录
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User))
        # print(result.all())
        # [(User(name='Tom', age=13, id=110211),), (User(name='Jerry', age=12, id=110212),), (User(name='Jack', age=18, id=110213),), (User(name='Rose', age=18, id=110214),)]

        # ✅️ scalar(): 获取结果集的第一行第一列的值
        # 过程：
        # -> 获取第一行，得到一个包含 ORM 模型对象的 Row 行记录对象（元组）
        #       (User(name='Tom', age=13, id=110211),)
        #   -> 获取 Row 对象（元组）中的第一个列，得到一个 ORM 模型对象
        #       User(name='Tom', age=13, id=110211)

        # 整个过程：
        # [(User(name='Tom', age=13, id=110211),)]
        #   -> (User(name='Tom', age=13, id=110211),)
        #       -> User(name='Tom', age=13, id=110211)

        # 简而言之，完整行记录 -> 获取第一个 ORM 模型对象

        first_row_column = result.scalar()
        print(first_row_column)
        # name='Tom' age=13 id=110211

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])
```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/scalar() 提取 ORM 对象过程.png" style="zoom:50%;" />

> [!IMPORTANT]
>
> 核心原因：在 Python 端，**又将 一条行记录 包装成了一个 Python 对象**。
>
> - 在 SQL 中是**二维平铺**的，在 Python 中是**多维矩阵**。
>
> > [!NOTE]
> >
> > SQL 和 Python 之间之所以存在这层“剥离”操作，本质上就是因为**关系型数据库的数据模型（二维扁平表）与面向对象编程（多维嵌套对象）之间的“阻抗失配”**。
> >
> > 1. **SQL 端：一维平铺（二维网格的单行）**
> >
> >    在 SQL 看来，哪怕只有一条数据，它也是**数据库表格里的一行（Row）**。
> >
> >    - 数据库返回的永远是一个**二维矩阵（结果集）**。
> >    - 当你查询单条记录时，SQL 给你的其实是：一个“行数=1，列数=N”的网格。
> >    - 形式上是平铺的：`[ 字段1, 字段2, 字段3 ]`。
> >
> > 2. **Python 端：多维包装（矩阵嵌套）**
> >
> >    ​	而 SQLAlchemy 作为 ORM（对象关系映射），在拿到 SQL 的平铺数据后，为了保证**类型安全**和**面向对象**的特性的，给它**套了三层娃**（也就是 **Python 矩阵/嵌套**）：
> >
> >    ```python
> >    [  ⬅️ 第一层：List/Result（最外层的“包裹容器”，代表整个查询结果集）
> >      (  ⬅️ 第二层：Row/Tuple（中间层的“行对象”，代表数据库的一行，用来支持多表联查）
> >        User(id=110211, name='Tom')  ⬅️ 第三层：ORM Model（最内层的“列/模型对象”，真正的业务实体）
> >      ),
> >    ]
> >    ```
> >
> > <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/SQL 到 Python 对象的维度映射.png" style="zoom:50%;" />
> >
> > 总结 `scalar()` 的本质：
> >
> > > 正因为 Python 端把它包成了**矩阵**，才需要 `scalar()`。
> > >
> > > `scalar()` 的调动，实际上就是“降维打击”：
> > >
> > > 1. 把最外层的 `List`（结果集）降维成里面的 `Row`（元组）。
> > > 2. 把 `Row`（元组）降维成第一列的 `User`（对象）。
> > >
> > > 这就是为什么我们不能直接像用字典一样用返回值，而必须经过一到两层提取。

###### Row 解包 → Column 列值

核心要点：当 **`select()` 查询的结果是指定 Column 列**时，最终**得到查询结果（行记录）中的第一行第一个  Column 列值**。 

> 过程：**`[(110211,)]` → `(110211,)` → `110211` 值**
>
> - **`→` = 解包**
>
> 返回结果：**得到查询结果（行记录）中的第一行第一个  Column 列值**。
>
> 应用场景：常用于 **聚合函数结果列** 的获取。
>
> ![](C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/scalar() 对应SQL.png)

```python
async def work12():
    # 获取指定列
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User.id))
        # print(result.all())
        # [(110211,), (110212,), (110213,), (110214,),]

        # ✅️ scalar(): 获取结果集的第一行第一列的值
        # 过程：
        # -> 获取第一行，得到一个包含 Colulmn 列的 Row 行记录对象（元组）
        #       (110211,)
        #   -> 获取 Row 对象（元组）中的第一列的值
        #       110211

        # 整个过程：[(110211,)] -> (110211,) -> 110211

        # 简而言之，获取指定列 -> 获取第一 Row 行记录的第一个 Column 列数据

        first_row_column = result.scalar()
        print(first_row_column)  # 110211

    # 常用于聚合函数结果列的获取
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(func.count(User.id)).group_by(User.age))
        # print(result.all())
        # [(1,), (2,), (1,), (1,), (1,), (6,), (1,), (1,), (1,), (1,)]

        # ✅️ scalar(): 获取结果集的第一行第一列的值
        # 过程：
        # -> 获取第一行，得到一个包含 Colulmn 列的 Row 行记录对象（元组）
        #       (1,)
        #   -> 获取 Row 对象（元组）中的第一列的值
        #       1

        # 整个过程：[(1,)] -> (1,) -> 1

        # 简而言之，获取指定列 -> 获取第一 Row 行记录的第一个 Column 列数据

        first_row_column = result.scalar()
        print(first_row_column)  # 1
```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/scalar() 提取第一行第一列值的过程.png" style="zoom:50%;" />

##### `exec()` ❌️不可用

注意：由于 **`exec()` 返回的结果会自动调用一层 `scalars()` 解包**，所以**不可以再链式调用 `scalar()`**。

#### `.scalar_one()` 结果仅有一行一列

核心作用：如果 `select()` 返回的查询结果集**恰好包含一行且只有一列**，返回该值；否则抛异常。

```python
stmt = select(User.name).where(User.id == 1)
result = await session.execute(stmt)
try:
    name = result.scalar_one()  # name='Tom'
    print(f"用户名: {name}") # 'Tom'
except NoResultFound:
    print("用户不存在")
except MultipleResultsFound:
    print("找到多个同名用户")
```

#### `scalars()` 解包获取所有行第一列

- 核心要点：**`scalars()` 和 `scalar()` 只是用于数据提取的解包工具**，最后返回**解包后的查询结果**。

##### `execute()` 方式（Row）

###### Row 解包 → 所有 ORM 模型对象

核心要点：当 **`select()` 查询的结果是完整的行记录（ORM 模型对象）**时，最终**得到查询结果的所有行记录，即所有 ORM 模型对象**。

> 过程：**`[(User(name='Tom', age=13, id=110211),...)]` → `(User(name='Tom', age=13, id=110211),)` → `User` 对象**
>
> - **`→` = 解包**
>
> 返回结果：**`scalars()`** 会**返回一个 `ScalarResult` 生成器对象**，包含着**查询结果（行记录）中的所有 ORM 模型对象**。
>
> - 后续可通过 **`for..in` 迭代使用、`all()` 包装成一个列表返回、`first()` 只取第一个 ORM 模型对象**

```python
async def work14():
    # 获取完整行记录
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User))
        # print(result.all())
        # [(User(name='Tom', age=13, id=110211),), (User(name='Jerry', age=12, id=110212),), (User(name='Jack', age=18, id=110213),), (User(name='Rose', age=18, id=110214),)]

        # ✅️ scalars(): 获取结果集的所有行第一列的值，得到一个 ScalarResult 对象，它是一个生成器
        # 过程：
        # -> 获取行，得到一个包含 ORM 模型对象的 Row 行记录对象（元组）
        #       (User(name='Tom', age=13, id=110211),)
        #   -> 获取 Row 对象（元组）中的第一个列，得到一个 ORM 模型对象
        #       User(name='Tom', age=13, id=110211)

        # 整个过程：
        # [(User(name='Tom', age=13, id=110211),)]
        #   -> (User(name='Tom', age=13, id=110211),)
        #       -> User(name='Tom', age=13, id=110211)

        # 简而言之，完整行记录 -> 获取所有的 ORM 模型对象

        users = result.scalars()

        print(users)  # ScalarResult 生成器（包含了所有 ORM 模型对象）
        
        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None), (<class '__main__.User'>, (110213,), None), (<class '__main__.User'>, (110214,), None),...])
		
        # ================ 后续操作 ================
        # 💡逐个迭代遍历获取 ScalarResult 生成器 中的所有 ORM 模型对象
        for user in users: 
            print(user, type(user))
            """
            name='Tom' age=13 id=110211 <class '__main__.User'>
            name='Jerry' age=12 id=110212 <class '__main__.User'>
            name='Jack' age=18 id=110213 <class '__main__.User'>
            name='Rose' age=18 id=110214 <class '__main__.User'>
            ...
            """
		
        # 💡scalars().all() 将所有 ORM 模型对象打包成一个 Python 列表返回
        print(result.scalars().all())
        # [User(name='Tom', age=13, id=110211), User(name='Jerry', age=12, id=110212), User(name='Jack', age=18, id=110213), User(name='Rose', age=18, id=110214),...]

        # 💡scalars().first() 只获取 ScalarResult 生成器中的第一个 ORM 模型对象
        print(result.scalars().first())
        # name='Tom' age=13 id=110211
```

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/scalars() 提取 ORM 对象过程.png" style="zoom:60%;" />

###### Row 解包 → 所有 Column 列值

核心要点：当 **`select()` 查询的结果是指定 Column 列**时，最终**得到查询结果（行记录）中的所有行第一个  Column 列值**。 

> 过程：**`[(110211,)]` → `(110211,)` → `110211` 值**
>
> - **`→` = 解包**
>
> 返回结果：**`scalars()`** 会**返回一个 `ScalarResult` 生成器对象**，包含着**查询结果（行记录）中的所有行第一个 Column 列值**。
>
> - 后续可通过 **`for..in` 迭代使用、`all()` 包装成一个列表返回、`first()` 只取第一个 Column 列值**
>
> 应用场景：常用于 **聚合函数结果列** 的获取。
>
> ![](C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/scalar() 对应SQL.png)

```python
async def work14():
    # 获取指定列
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User.id, User.name))
        # print(result.all())
        # [(110211, 'Tom'), (110212, 'Jerry'), (110213, 'Jack'), (110214, 'Rose'),]

        # ✅️ scalars(): 获取结果集的所有行第一列的值，得到一个 ScalarResult 对象，它是一个生成器
        # 过程：
        # -> 获取所有行第一列，得到一个包含 Colulmn 列的 Row 行记录对象（元组）
        #       (110211,)
        #   -> 获取 Row 对象（元组）中的第一列的值
        #       110211

        # 整个过程：[(110211, 'Tom')] -> (110211, 'Tom') -> 110211 获取第一列的值

        # 简而言之，获取指定列 -> 获取所有 Row 行记录的第一个 Column 列数据

        colulmns = result.scalars()

        print(colulmns)  # ScalarResult

        print(session.identity_map.keys())
        # dict_keys([])

        # ================ 后续操作 ================
        # 💡逐个迭代遍历获取 ScalarResult 生成器 中包含的所有行第一个 Column 列的值
        for column in colulmns:
            print(column, type(column))
            """
            110211 <class 'int'>
            110212 <class 'int'>
            110213 <class 'int'>
            110214 <class 'int'>
            ...
            """

        # 💡scalars().all() 将所有行第一个 Column 列的值打包成一个 Python 列表返回
        print(result.scalars().all())
        # [110211, 110212, 110213, 110214,...]

        # 💡scalars().first() 只获取 ScalarResult 生成器中的第一个 ORM 模型对象
        print(result.scalars().first())
        # 110211
```

##### `exec()` 方式（自动调用 `scalars()`）

> [!IMPORTANT]
>
> `exec()` **底层**是依然是调用的 `execute()` 方法，只不过会先自动调用一次 **`scalars()`** 进行解构，再返回给外部；
>
> 核心目的：简化了 `result.scalars().all()` 的操作，直接 `result.all()` 即可。
>
> ```python
> # SQLModel 的 Session.exec() 源码简化版
> def exec(self, statement):
> result = self.execute(statement)  # 还是调用了 SQLAlchemy 的 execute
> if 查询单个实体:
> return result.scalars()        # 帮你自动调用
> else:
> return result                  # 原样返回
> ```
>
> 所以**可以直接 `for ..in..` 迭代获取、`all()` 打包成一个列表、`first()` 只取第一个 Column 列**。

##### ❌️限制

> [!WARNING]
>
> ​	在 SQLAlchemy 中，`scalars()` 的**本质**是**遍历结果集中的每一个元组，并把每个元组的第一个元素（索引为 0 的位置）提取出来，丢弃其余的列**；
>
> ​	所以**仅适合**用于**单表 ORM 查询、只取每行第一个列**的 `select()` 查询动作。

如下：

| **原始 select() 返回的 Row 结构**                      | **经过 scalars() 后的结构** | **适用场景**                                                 |
| ------------------------------------------------------ | --------------------------- | ------------------------------------------------------------ |
| `[(<User 1>,), (<User 2>,)]`                           | `[<User 1>, <User 2>]`      | **最完美场景**：**单表 ORM 查询，直接拿到模型对象列表**      |
| `[('Alice', 25), ('Bob', 30)]`                         | `['Alice', 'Bob']`          | **数据丢失**：<br />只会拿到名字，年龄（第二列）直接被丢弃了 |
| `[(Count,)]`<br />（如 `select(func.count(User.id))`） | `[Count]`                   | **常用场景**：聚合函数查询，直接拿到数字                     |

###### 不适用的场景

- **多表连接查询**：`select(User, Order)` 会返回 2 个列，如果都想要，必须使用 `all()`
- **返回并获取多个列**：`select(User.id, User.name)` 会返回 2 个列，如果都想要，必须使用 `all()`
- ...

以上这种**查询结果的元组中存在多个列**的情况下，必须使用 **`all()` 、`mappings()`** 等方法来**完整获取查询结果**。

#### 获取所有行的所有列（字典映射）

##### `_mapping` 属性

> [!NOTE]
>
> **`Row()._mapping` 属性**：
>
> ​	以 **Dict 字典**的形式，映射并查看**每一条 `Row` 对象（结果行记录）的返回结果**，方便通过 **`row.xxx` 操作符根据 Column 列字段名获取字段值**。

```python
async def work():
    async with AsyncSession(engine) as session:
        # 查询 ORM 模型
        result = await session.execute(select(User))

        for user in result:
            print(user._mapping)
            """
            {'User': User(id=110211, name='Tom', age=13)}
            {'User': User(id=110212, name='Jerry', age=12)}
            {'User': User(id=110213, name='Jack', age=18)}
            {'User': User(id=110214, name='Rose', age=18)}
            {'User': User(id=110215, name='Lucy', age=20)}
            {'User': User(id=110216, name='Lily', age=19)}
            """

        # 查询指定列
        result2 = await session.execute(select(User.id, User.name))
        for user in result2:
            print(user._mapping)
            """
            {'id': 110211, 'name': 'Tom'}
            {'id': 110212, 'name': 'Jerry'}
            {'id': 110213, 'name': 'Jack'}
            {'id': 110214, 'name': 'Rose'}
            {'id': 110215, 'name': 'Lucy'}
            """
```

##### `mappings()` 方法

核心作用：以 **Dict 字典**形式，**映射**并**获取 `select()` 查询结果集**中**每一行记录的所有列**。 *`scalars()` 只获取每一行的第一列*

返回结果：返回一个 **`MappingResult` 对象**，它是一个**生成器，可使用 `for ..in` 迭代获取**，每次**迭代产出的每一个元素都是一条行记录（Dict 字典）**。

- 关键点：**`mappings()` 等价于 `_mapping` 属性**

###### 不同查询体

- 当**每一列都是 ORM 模型对象**时：代表**一张表的一条行记录**，以 **`{'表类名': <ORM 模型对象>}`** 的形式**展示**

  ```python
  async def work2():
      async with AsyncSession(engine) as session:
          # join(): 内连接、自动将 Article 与 Auther 两张表通过 ON 连接起来，自动推断主外键关联关系
          result = await session.execute(
              select(Article, Author).where(Article.author_id == Author.auth_id)
          )
          print(select(Article, Author).compile())
          """
          SELECT * FROM article, author
          """
          # print(
          #     result.all()
          # )  # ⚠️：如果要获取所有列（ORM 模型对象），千万不要使用 scalars()，否则只会返回第一列
          """
          [
              (Article(...), Author(...)),
              (Article(...), Author(...)),
              (Article(...), Author(...)),
              (Article(...), Author(...)),
              (Article(...), Author(...)),
          ]
          """
  
          # 💡mappings(): 以字典形式映射并获取 result 查询结果行中的每一列 ORM 模型对象
          mappings = result.mappings()
          print(mappings)  # <sqlalchemy.engine.result.MappingResult object at xxx>
  
          for mapping in mappings:
              print(mapping)
              """
              {'Article': Article(...), 'Author': Author(...)}
              {'Article': Article(...), 'Author': Author(...)}
              {'Article': Article(...), 'Author': Author(...)}
              {'Article': Article(...), 'Author': Author(...)}
              {'Article': Article(...), 'Author': Author(...)}
              """
  ```

- 当**查询的是指定的 Colum 结果列**时：代表**一条行记录的 Colulmn 列**

  ```python
  async def work2():
      async with AsyncSession(engine) as session:
          # join(): 内连接、自动将 Article 与 Auther 两张表通过 ON 连接起来，自动推断主外键关联关系
          result = await session.execute(
              select(Author.name, Author.age, Article.title).where(
                  Article.author_id == Author.auth_id
              )
          )
          print(select(Article, Author).compile())
          """
          SELECT * FROM article, author
          """
          # print(
          #     result.all()
          # )  # ⚠️：如果要获取所有列（ORM 模型对象），千万不要使用 scalars()，否则只会返回第一列
          """
          [
              (Article(...), Author(...)),
              (Article(...), Author(...)),
              (Article(...), Author(...)),
              (Article(...), Author(...)),
              (Article(...), Author(...)),
          ]
          """
  
          # 💡mappings(): 以字典形式映射并获取 result 查询结果行中的每一列 ORM 模型对象
          mappings = result.mappings()
          print(mappings)  # <sqlalchemy.engine.result.MappingResult object at xxx>
  
          for mapping in mappings:
              print(mapping)
              print(mapping.name, mapping.age, mapping.title)
              """
              {'name': '张三', 'age': 20, 'title': '人工智能的发展趋势'}
              张三 20 人工智能的发展趋势
              
              {'name': '张三', 'age': 20, 'title': '区块链技术解析'}
              张三 20 区块链技术解析
              
              {'name': '张三', 'age': 20, 'title': '5G时代的到来'}
              张三 20 5G时代的到来
              
              {'name': '张三', 'age': 20, 'title': '数据安全与隐私保护'}
              张三 20 数据安全与隐私保护
              
              {'name': '张三', 'age': 20, 'title': '云计算的应用实践'}
              张三 20 云计算的应用实践
              """
  ```

#### `all()` 一次性打包获取全部（列表）

- 如果**没有结果，返回空列表 `[]`。**

##### `execute()` 方式（Row）

​	核心作用：**不改变**存储结构，只是将**所有 `Row` 对象（元组）装入一个列表中**返回，表示**一次性获取所有查询结果行**；列表中的**每个列表元素是一个 Tuple 元组【`Row` 对象（行记录）】**，**每个元组元素**对应一个 **Column 字段**。

- 可直接通过 **`for ... in ...` 循环逐行遍历获取**
- **额外创建一个变量接收 `conn.execute()` 的查询结果**，**数据类型声明**为**指定的 ORM 模型**，这样就能有 IDE 类型代码提示了

> [!IMPORTANT]
>
> 关键点：**`execute()` 总是会立即将查询结果映射为 ORM 对象并注册到 `identity_map`**。

```python
async def work6():
    # 获取完整行记录
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User))
        users = result.all()  # 💡 开始映射为 ORM 模型，并添加到 identity_map 集合中
        print(users)
        # [(User(name='Tom', age=13, id=110211),), (User(name='Jerry', age=12, id=110212),)]

        for user in users:
            print(user, type(user))  # Row 元组，元组内是一个 User ORM 模型对象
            user: User = user[0]  # 拿到 User 对象
            # 类型声明为 SQLAlchemy ORM 模型类来接收，支持 IDE 类型代码提示

            print(user)
            print(user.id, user.name, user.age)
            """
            (User(name='Trent', age=20, id=110226),) <class 'sqlalchemy.engine.row.Row'>
            name='Trent' age=20 id=110226
            110226 Trent 20
            """
		
        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None)])
        
    # 仅获取指定列
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User.id))
        users_id_row = result.all()
        print(users_id_row)
        # [(110211,), (110212,), (110213,), (110214,), (110215,), (110216,),]

        for id in users_id_row:
            print(id, type(id))  # Row 元组，元组内是一个 User ORM 模型对象
            # 类型声明为 SQLAlchemy ORM 模型类来接收，支持 IDE 类型代码提示
            print(id[0])

            """
            (110211,) <class 'sqlalchemy.engine.row.Row'>
            110211
            (110212,) <class 'sqlalchemy.engine.row.Row'>
            110212
            (110213,) <class 'sqlalchemy.engine.row.Row'>
            110213
            (110214,) <class 'sqlalchemy.engine.row.Row'>
            110214
            """

        print(
            session.identity_map.keys()
        )  # ❌️ 由于获取的不是一个完整的行记录，所以无法映射为 ORM 模型对象
        # dict_keys([])
```

###### `.scalars().all()` 获取解构后的所有 ORM 模型对象

> [!IMPORTANT]
>
> **`result.scalars().all()`** 的核心过程就是：
>
> 1. 先**将 `result` 中包含的所有 Python 对象（`Row` 行记录）**，原本是**一个 `(User(..),)` 的元组形式**，使用 **`scalars()` 从元组中提取出每一个 ORM 模型对象**，并**返回**一个都是 **ORM 模型对象的生成器**
>
>    > **`(User(...),)` → `User(...)`**
>
> 2. 最后再**使用 `.all()` 方法将 `scalars()` 解构提取的所有 ORM 模型对象一次性装入到一个 `[]` 列表中**返回给外部
>
>    > **原始结果 `[(User(...),), ((User(...),),]` → 解构 `User(...)` → 组合 `[User(...), User(...)]`**
>
> ```python
> async def work7():
>     async with AsyncSession(engine) as session:
>         result = await session.execute(select(User))
> 
>         # ☝result: 由一个个元组（包含 User 对象）组成的可迭代生成器对象
>         # print(result.all())
>         # [(User(name='Jack', age=22, id=110178),), (User(name='Tom', age=13, id=110179),)]
> 
>         # for row in result: # ❌️ 一定不要在前面将元素都迭代出来，否则会耗尽 result 生成器的内部值
>         #    print(row)
>         #    '''
>         #    (User(name='Jack', age=22, id=110178),)
>         #    (User(name='Tom', age=13, id=110179),)
>         #    '''
> 
>         # 将每个元组中的 Python 对象（User）提取出来，并映射为 ORM 模型对象，开始被 Session 追踪
>         # 最后返回一个包含着所有 ORM 模型对象（User）的可迭代生成器对象
>         users_orm = result.scalars()  # 🥈users_orm: 由一个个 ORM 模型对象（User）组成的可迭代生成器对象
>         for user_orm in users_orm:
>             print(user_orm.model_dump())
>             '''
>             {'name': 'Jack', 'age': 22, 'id': 110178}
>             {'name': 'Tom', 'age': 13, 'id': 110179}
>             '''
> 
>         users_orm_list = users_orm.all()  # 🥉 将可迭代生成器对象转换成列表一次性返回
>         print(users_orm_list)
>         # [User(name='Jack', age=22, id=110178), User(name='Tom', age=13, id=110179)]
> 
>         print(session.identity_map.keys())
>         # dict_keys([(<class '__main__.User'>, (110178,), None), (<class '__main__.User'>, (110179,), None)])
> ```
>
> 关键点：由于 **`execute()` 返回的结果**是一个**生成器**，所以**必须要在 `scalars()` 中进行迭代**，否则**如果先对 `result` 迭代的话后面的 `scalars()` 拿不到结果就无法映射 ORM 模型对象了。**

##### `exec()` 方式（ORM）

核心作用：**自动调用 `.scalars()`** **改变了存储结构**（**从 `[(User(),)]`元组中依次提取出 `User()` ORM 模型**），最后将**所有 ORM 模型装入一个列表中**返回，表示**一次性获取并映射所有 ORM 模型对象**。

- 可直接通过 **`for ... in ...` 循环逐行遍历获取**

> **`exec()` 的 `result.all()` 等价于 `execute()` 的 `result.scalars().all()`**

```python
async def work6():
    async with AsyncSession(bind=engine) as session:
        result = await session.exec(select(User))
        users = result.all() # 💡 开始映射为 ORM 模型，并添加到 identity_map 集合中
        print(users)
        # [User(name='Tom', age=13, id=110211), User(name='Jerry', age=12, id=110212)]
        
        for user in users:
            print(user, type(user))
            """
            name='Tom' age=13 id=110211 <class '__main__.User'>
            name='Jerry' age=12 id=110212 <class '__main__.User'>
            name='Jack' age=18 id=110213 <class '__main__.User'>
            name='Rose' age=18 id=110214 <class '__main__.User'>
            name='Lucy' age=20 id=110215 <class '__main__.User'>
            name='Lily' age=19 id=110216 <class '__main__.User'>
            name='Tom' age=13 id=110217 <class '__main__.User'>
            """

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None)])
```

> [!NOTE]
>
> `exec()` **底层**是依然是调用的 `execute()` 方法，只不过会先自动调用一次 **`scalars()`** 进行解构，再返回给外部；
>
> 核心目的：简化了 `result.scalars().all()` 的操作，直接 `result.all()` 即可。
>
> ```python
> # SQLModel 的 Session.exec() 源码简化版
> def exec(self, statement):
> result = self.execute(statement)  # 还是调用了 SQLAlchemy 的 execute
> if 查询单个实体:
> return result.scalars()        # 帮你自动调用
> else:
> return result                  # 原样返回
> ```

#### `first()` 仅获取第一行记录

##### `execute()` 方式（Row）

核心作用：**获取查询结果的第一行记录**，返回一个**元组**，**元组中的元素对应一个 ORM 模型对象**。

- 注：要想**获取元组中的 ORM 模型对象**，需**通过 `scalars()` 解构之后，再调用 `first()` 获取**

```python
async def work6():
    # 完整行记录
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User))
        # print(result.all())  # 💡原始结果，Row 元组，元组内是一个 User ORM 模型对象
        # [(User(name='Tom', age=13, id=110211),), (User(name='Jerry', age=12, id=110212),)]

        users = (
            result.first()
        )  # ✅️ 获取第一个 `Row` 结果行（元组），元组内是一个 User ORM 模型对象
        print(users)
        # (User(name='Tom', age=13, id=110211),)

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])

	# 仅获取指定列
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User.id))
        # print(result.all())  # 💡原始结果，Row 元组，元组内是一个 User ORM 模型对象
        # [(110211,), (110212,), (110213,), (110214,), (110215,)]

        users = (
            result.first()
        )  # ✅️ 获取第一个 `Row` 结果行（元组），元组内是一个 Column 列值
        print(users)
        # (110211,)

        print(session.identity_map.keys()) # ❌️ 由于获取的不是一个完整的行记录，所以无法映射为 ORM 模型对象
        # dict_keys([])
```

###### `.scalars().first()` 获取解构后的第一个 ORM 模型对象

> [!IMPORTANT]
>
> **`result.scalars().first()`** 的核心过程就是：
>
> 1. 先**将 `result` 中包含的所有 Python 对象（`Row` 行记录）**，原本是**一个 `(User(..),)` 的元组形式**，使用 **`scalars()` 从元组中提取出每一个 ORM 模型对象**，并**返回**一个都是 **ORM 模型对象的生成器**
>
>    > **原始结果 `(User(...),)` → 解构 `User(...)` → 组合 `[User(...), User(...)]`**
>
> 2. 最后再**使用 `.first()` 方法只提取 `scalars()` 解构后的第一个 ORM 模型对象**返回给外部
>
>    > `first()`：**从 `[User(...),User(...),]` 中提取第一个 `User(...)`**
>
> ```python
> async def work7():
>     async with AsyncSession(bind=engine) as session:
>         result = await session.execute(select(User))
>         # print(result.all())  # ☝result: 由一个个元组（包含 User 对象）组成的可迭代生成器对象
>         # [(User(name='Tom', age=13, id=110211),), (User(name='Jerry', age=12, id=110212),)]
> 
>         # users = (
>         #     result.scalars()
>         # )  
>         # 💡1.依次迭代 result 生成器中的每个 Row 行元素（元组）
>         #    2.提取出元组中的 User ORM 模型对象，最后返回一个都是 ORM 模型对象的生成
> 
>         # for user in users:
>         #     print(user, type(user))
>         #     """
>         #     name='Tom' age=13 id=110211 <class '__main__.User'>
>         #     name='Jerry' age=12 id=110212 <class '__main__.User'>
>         #     name='Jack' age=18 id=110213 <class '__main__.User'>
>         #     name='Rose' age=18 id=110214 <class '__main__.User'>
>         #     """
> 		# ❌️ 一定不要在前面将元素都迭代出来，否则会耗尽 result 生成器的内部值
> 
> 
>         first_user = result.scalars().first()
>         print(first_user)
>         # name='Tom' age=13 id=110211
> 
>         print(session.identity_map.keys())
>         # dict_keys([(<class '__main__.User'>, (110211,), None)])
> ```
>
> 关键点：由于 **`execute()` 返回的结果**是一个**生成器**，所以**必须要在 `scalars()` 中进行迭代**，否则**如果先对 `result` 迭代的话后面的 `scalars()` 拿不到结果就无法映射 ORM 模型对象了。**

##### `exec()` 方式（ORM）

核心作用：**自动调用 `.scalars()`** **改变了存储结构**（**从 `[(User(),)]`元组中依次提取出 `User()` ORM 模型**），最后将**只获取并映射第一个 `User()` ORM 模型对象**返回。

> **`exec()` 的 `result.first()` 等价于 `execute()` 的 `result.scalars().first()`**

```python
async def work8():
    # 获取完整行记录
    async with AsyncSession(bind=engine) as session:
        result = await session.exec(select(User))
        # print(result.all())  # 自动调用了 scalars() 方法，后组成的 ORM 模型对象列表
        # [User(name='Tom', age=13, id=110211), User(name='Jerry', age=12, id=110212),]

        users = result.first()  # ✅️ 获取第一个 ORM 模型对象
        print(users)
        # (User(name='Tom', age=13, id=110211),)

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])

    # 仅获取指定列
    async with AsyncSession(bind=engine) as session:
        result = await session.exec(select(User.id))
        # print(result.all())  # 自动调用了 scalars() 方法，后组成的 ORM 模型对象列表
        # [110211, 110212, 110213, 110214, 110215, 110216, 110217, 110218,]

        users = result.first()  # ✅️ 获取第一个行记录（Column 列）
        print(users)
        # 110211

        print(session.identity_map.keys()) # ❌️ 由于获取的不是一个完整的行记录，所以无法映射为 ORM 模型对象
        # dict_keys([])
```

#### `one()` 限制结果仅有一行并获取

核心作用：**希望 `select()` 的查询结果集只有一条行记录**，若**超过 1 行** 或 **`None` 空结果**，则**抛出异常**。

##### `execute()` 方式（Row）

```python
async def work10():
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User).where(User.id == 110211))
        # print(result.all())
        # [(User(name='Tom', age=13, id=110211),)]

        try:
            # ✅️ one()：如果返回的结果集只有一条行记录，则返回，否则抛出异常
            row = result.one()
            # 解构后获取
            # row = result.scalars().one() # User(name='Tom', age=13, id=110211)
            
            print(row, type(row))  
            # (User(name='Tom', age=13, id=110211),) <class 'sqlalchemy.engine.row.Row'>
            print(f"用户: {row[0].name}")  # 用户: Tom
        except NoResultFound:
            print("没有找到用户")
        except MultipleResultsFound:
            print("找到多个用户")

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])
	
    # 等价于 len(result.all()) > 1
	async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User).where(User.id == 110211))

        try:
            rows = result.all()
            # [(User(name='Tom', age=13, id=110211),)]

            if len(rows) > 1:
                raise MultipleResultsFound(f"找到多个用户: {rows}")
            elif len(rows) == 0:
                raise NoResultFound("没有找到用户")
        except NoResultFound:
            print("没有找到用户")
        except MultipleResultsFound:
            print("找到多个用户")

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])
```

**异常**：

- `sqlalchemy.exc.NoResultFound`：**没有结果**时抛出
- `sqlalchemy.exc.MultipleResultsFound`：**超过一行**时抛出

##### `exec()` 方式（ORM）

> **`exec()` 的 `result.one()` 等价于 `execute()` 的 `result.scalars().one()`**

```python
async def work10():
    async with AsyncSession(bind=engine) as session:
        result = await session.exec(select(User).where(User.id == 110211))
        # print(result.all())  # 自动调用了 scalars() 方法，后组成的 ORM 模型对象列表
        # [User(name='Tom', age=13, id=110211),]

        try:
            # ✅️ one()：如果返回的结果集只有一条行记录，则返回，否则抛出异常
            user = result.one()  # 等价于 result.scalars().one()
            
			print(user, type(user))  # name='Tom', age=13, id=110211  <class '__main__.User'>
        except NoResultFound:
            print("没有找到用户")
        except MultipleResultsFound:
            print("找到多个用户")

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])
```

#### `one_or_none()` 最多包含一行

核心作用：**希望 `select()` 查询结果最多只有一行**，若**没有结果**则**返回 `None`**，若**超过 1 行**则**抛出异常**。

> [!NOTE]
>
> **`one()` 与 `one_or_none()`** 的**区别**在于：
>
> - **`select()` 查询没有结果时：**
>   - **`one()`：抛出 `NoResultFound` 异常**、更严格
>   - **`one_or_none()`：返回 None**、更安全

##### `execute()` 方式（Row）

```python
async def work11():
    async with AsyncSession(bind=engine) as session:
        result = await session.execute(select(User).where(User.id == 110211))
        # print(result.all())
        # [(User(name='Tom', age=13, id=110211),)]

        try:
            # ✅️ one_or_none()：如果返回的结果集只有一条行记录，则返回
            # 若没有结果返回 None，若超过 1 行则抛出异常
            row = result.one_or_none()

            print(
                row, type(row)
            )  # (User(name='Tom', age=13, id=110211),) <class 'sqlalchemy.engine.row.Row'>

            if row is None:
                print("用户不存在")
            else:
                print(f"用户: {row[0].name}")  # 用户: Tom

        except MultipleResultsFound:
            print("找到多个用户")

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])
```

##### `exec()` 方式（ORM）

> **`exec()` 的 `result.one_or_none()` 等价于 `execute()` 的 `result.scalars().one_or_none()`**

```python
async def work11():
    async with AsyncSession(bind=engine) as session:
        result = await session.exec(select(User).where(User.id == 110211))
        # print(result.all())  # 自动调用了 scalars() 方法，后组成的 ORM 模型对象列表
        # [User(name='Tom', age=13, id=110211),]

        try:
            # ✅️ one_or_none()：如果返回的结果集只有一条行记录，则返回
            # 若没有结果返回 None，若超过 1 行则抛出异常
            user = result.one_or_none()

            print(
                user, type(user)
            )  # name='Tom', age=13, id=110211 <class '__main__.User'>

            if user is None:
                print("用户不存在")
            else:
                print(f"用户: {user.name}")  # 用户: Tom
        except MultipleResultsFound:
            print("找到多个用户")

        print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None)])
```

### `func` 函数

在 SQLAlchemy 中，提供了一个 `func` 模块，它是一个非常强大的工具箱，它负责**生成 SQL 端的聚合函数和内置函数**。

用一句话总结它的核心作用：**“在 Python 代码中写 SQL 函数”**。

#### `func` 的本质

`func` 并不是一个普通的 Python 函数，它是一个**魔术对象（Magic Object）**。

在 Python 端，可以用小写字母任意拼写 `func.xxx()`，SQLAlchemy 不会去检查这个函数是否存在，而是会**原封不动地把它翻译成对应的 SQL 函数**。

- 写 `func.count()` ➡️ 翻译成 SQL 的 `COUNT()`
- 写 `func.sum()` ➡️ 翻译成 SQL 的 `SUM()`
- 写 `func.now()` ➡️ 翻译成 SQL 的 `NOW()`
- 甚至瞎写一个 `func.xyz()` ➡️ 也会被翻译成 SQL 的 `XYZ()`（如果数据库不支持会报错）

通常配合 `select()` 一起使用。

```python
from sqlalchemy import func, select

select(func.count(User.age))
```

#### 聚合函数

用于统计数量、求和、计算平均值等。

```python
from sqlalchemy import func, select

async def work():
    async with AsyncSession(engine) as session:
        # 1. 统计用户总数 -> SELECT COUNT(user.id) FROM user
        result = await session.execute(select(func.count(User.id)))
        column = result.scalar() # scalar() 最适合用于获取单表查询的聚合函数的结果列（只有一个列）
        print(column)  # 16

        # 2. 计算所有用户的平均年龄 -> SELECT AVG(user.age) FROM user
        result_2 = await session.execute(select(func.avg(User.id)))
        column_2 = result_2.scalar()
        print(column_2)  # 110218.500000000000

        # 3. 计算所有用户的平均年龄，结果列值转化为整数型 -> SELECT AVG(user.age)::INTEGER FROM user
        result_3 = await session.execute(select(func.cast(func.avg(User.id), Integer)))
        column_3 = result_3.scalar()
        print(column_3)  # 110219 -> 转化为整数型（四舍五入）

        # 4. 找出最大年龄 -> SELECT MAX(user.age) FROM user
        result_4 = await session.execute(select(func.max(User.id)))
        column_4 = result_4.scalar()
        print(column_4)  # 16
```

##### `label()` 列别名

当使用 `func.count(User.id)` 查询出来后，Python 拿到的**结果列名默认是自动生成的**（比如 `count_1`），这很不直观。

- 建议使用 `.label()` 给它起一个**中文或好记的 `AS` 别名**：

###### 语法

```python
from sqlalchemy import func, select

result = select(func.count(User.id).label("<AS 别名>"))

# 后续的返回结果集对象，可直接引用 .<AS 别名> 获取 func.count() 结果列的值
result.<AS 别名>
```

###### 示例

```python
async def work():
    async with AsyncSession(engine) as session:
        statement = select(
            func.max(User.age).label("max_age"),
            func.min(User.age).label("min_age"),
            func.avg(User.age).label("avg_age"),
            func.count(User.age).label("count_age"),
        ).select_from(User)
        """
        SELECT MAX(user.age) AS max_age, MIN(user.age) AS min_age, AVG(user.age) AS avg_age, COUNT(user.age) AS count_age
        FROM user
        """

        result = await session.execute(statement)
        row = result.first()  # 获取结果的第一行，（聚合函数查询结果只有一行记录）
        print(row)  # (16, 0, 110218.500000000000, 16)

        # 查看 row 行记录对象的内部属性（由 Mapper 映射）
        print(row._mapping)
        # {'max_age': 24, 'min_age': 12, 'avg_age': Decimal('17.8125000000000000'), 'count_age': 16}
        
        # 直接使用 .label() 的别名 获取列值
        print(row.max_age)  # 16
        print(row.min_age)  # 0
        print(row.avg_age)  # 110218.500000000000
        print(row.count_age)  # 16
```

#### 时间与日期

```python
# 1. 获取数据库当前时间（常用于插入数据） -> NOW() 或 CURRENT_TIMESTAMP
new_user = User(name="Jack", created_at=func.now())

# 2. 提取日期的年份（部分数据库支持） -> EXTRACT(year FROM user.birthday)
stmt = select(User.name).where(func.extract('year', User.birthday) == 2000)
```

#### 字符串操作

```python
# 1. 将名字转为大写 -> UPPER(user.name)
stmt1 = select(func.upper(User.name))

# 2. 拼接字符串（把 姓 和 名 拼起来） -> CONCAT(first_name, last_name)
stmt2 = select(func.concat(User.first_name, ' ', User.last_name))
```

#### `cast()` 类型转换

核心作用：在底层会被直接翻译成 SQL 的 **`CAST(expression AS type)` 或 `::<类型>` 语法**，用于**将某一列的数据类型**在**数据库端转换成指定的类型**。

##### 基本语法

```python
from sqlalchemy import cast, String, Integer

select(cast(<Column 列>, <具体的数据库类型>))

# 示例： 
select(cast(User.id, String), cast(User.level, Integer))
# 映射为 SELECT id::TEXT, level::INTEGER FROM public.user;
```

##### 示例

```python
from sqlalchemy import select, cast, String

async def work_cast_str():
    async with AsyncSession(bind=engine) as session:
        # 将整型的 User.id 转换为 字符串类型，然后进行模糊匹配
        statement = select(User).where(
            cast(User.id, String).like("110%")
        )
        result = await session.execute(statement)
        print(result.scalars().all())
```

##### 避坑指南

- **不是所有转换都能成功**：如果把一个内容为 `"Tom"` 的文本列 `cast` 成为 `Integer`，运行到数据库端时会直接抛出数据库异常（如 PostgreSQL 的 `invalid input syntax for type integer`）。
- **对索引的影响**：在 `where` 条件中对大表的对象列使用 `cast()`（例如 `where(cast(User.created_at, String) == '2026-07-10')`），会导致数据库**无法命中该列的原有索引**，从而**引发全表扫描**。因此，尽量在数据写入时就保持类型正确。

### 复杂查询

#### `.where()` 条件查询

原始 SQL 常见的 **`where` 条件运算符**如下：

| **比较**                 | **<、>、<=、>=、!=、<>、!>、!<**                             |
| ------------------------ | ------------------------------------------------------------ |
| **确定范围【值区间】**   | **BETWEEN AND 【在...和..之间】，NOT BETWEEN AND 【不在...和...之间】** |
| **确定集合【元素区间】** | **IN 【在于....】，NOT IN【不在于...】**                     |
| **字符匹配**             | **LIKE【模糊匹配】、NOT LIKE【模糊匹配取反】**               |
| **空值**                 | **IS NULL、IS NOT NULL**                                     |
| **多重条件（逻辑运算）** | **AND 并、OR 或 、NOT 非/反**                                |

> 以上 SQL 运算符，在使用 SQLAlchemy Core **构建 `select().where()` 条件查询子句**时，Python 的操作符（如 `>`, `==`）会被 SQLAlchemy **自动重载为对应的 SQL 运算符**。
>
> 对于一些**特殊的 SQL 关键字（如 `BETWEEN`, `IN`, `LIKE`）**，则需要**调用特定的方法或借助 `sqlalchemy` 模块中的逻辑函数**。

> [!IMPORTANT]
>
> **引用表中的字段（列）**：**`<ORM 模型对象>.name`** （在构建表达式时，SQLModel 模型类属性会自动映射为列）

##### 基本语法结构

```python
from sqlmodel import SQLModel, select # 额外引入
from sqlalchemy.ext.asyncio import create_async_engine

class <表类名> (SQLModel, table=True):
    ...

engine = create_async_engine(...)

async def fun():
    async engine.connect() as conn:
        statement = (
            # 查询所有列（Core）
        	select(<表类名>)
            
            # 查询指定列（ORM）
        	select(<表类名>.<Column 列名1>, <表类名>.<Column 列名2>, ...)
            
            .where(
            	<表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,
            	<其他条件函数（and_(),or_(),in_(),...）>
            )
        )
        
        
   		# 执行查询：result => select() 查询结果
    	result = await conn.execute(statement)
```

##### 基础比较运算（`>,<,=...`）

**Python 中的比较符**可以**直接用在 Column 列对象上**。

- 需要特别注意的是，**SQL 中的等于（`=`）在 Python 中必须写成双等于（`==`）**。

| **SQL 运算符**   | **Python / SQLAlchemy 写法** | **示例**                 |
| ---------------- | ---------------------------- | ------------------------ |
| **`=`**          | **`==` 等于**                | `.where(Hero.age == 18)` |
| **`!=` 或 `<>`** | **`!=` 不等于**              | `.where(Hero.age != 18)` |
| **`>`**          | **`>` 大于**                 | `.where(Hero.age > 18)`  |
| **`<`**          | **`<` 小于**                 | `.where(Hero.age < 18)`  |
| **`>=`**         | **`>=` 大于等于**            | `.where(Hero.age >= 18)` |
| **`<=`**         | **`<=` 小于等于**            | `.where(Hero.age <= 18)` |

> [!WARNING]
>
> ⚠️ **关于 `!>` (不大于) 和 `!<` (不小于)**： 在标准 SQL 和 Python 中，通常**没有直接的 `!>` 和 `!<` 运算符**。
>
> 直接使用逻辑等价的 **`<=`（不大于）** 和 **`>=`（不小于）** 即可。
>
> 如果**非要用 `NOT`，可以写成 `~ (Hero.age > 18)`**。**`~` 是 `NOT` 取反**的意思。
>
> > 注：只要涉及 `NULL` 的判断，一律用 `IS NULL` 或 `IS NOT NULL`；只要是普通数值的比较，一律用 `=`、`!=` 或 `<>`。

###### 示例

```python
# Table 表数据模型（Pydantic）
class Student(SQLModel, table=True):
    __tablename__: str = "student"

    __table_args__ = (
        {"schema": "public"},  # 指定该表所属的 Schema 模式
    )

    id: int = Field(default=None, primary_key=True)  # 主键列（自增）
    name: str
    age: int
    sex: str | None = Field(default='男', max_length=2)
    skills: list[str] = Field(sa_column=Column(ARRAY(String), default=[]))

    '''
    生成的SQL：
    CREATE TABLE public.student (
            id SERIAL NOT NULL,
            name VARCHAR NOT NULL,
            age INTEGER NOT NULL,
            sex VARCHAR(2),
            city VARCHAR NOT NULL,
            skills VARCHAR[],
            PRIMARY KEY (id)
    )
    '''

# 查询公共函数
async def select_execute_where(sql):
    async with engine.connect() as conn:
        statement = (sql)

        result = await conn.execute(statement)

        for row in result.all():
            print(row)


async def select_common():
    # = 等于查询
    await select_execute_where((
        select(Student.name).where(Student.sex == '男')
        # SELECT name FROM public.student WHERE sex = '男'
    ))
    '''
    ('张三',)
    ('王五',)
    ('钱七',)
    ('周九',)
    '''

    # != 不等于查询
    await select_execute_where((
        select(Student.name).where(Student.sex != '男')
        # SELECT name FROM public.student WHERE sex != '男'
    ))
    '''
    ('李四',)
    ('赵六',)
    ('孙八',)
    ('吴十',)
    '''

    # > 大于查询
    await select_execute_where((
        select(Student.name).where(Student.age > 18)
        # SELECT name FROM public.student WHERE age > 18
    ))
    '''
    ('李四',)
    ('王五',)
    ('赵六',)
    ('钱七',)
    ('孙八',)
    ('周九',)
    ('吴十',)
    '''

    # < 小于查询
    await select_execute_where((
        select(Student).where(Student.age < 20)
        # SELECT * FROM public.student WHERE age < 20
    ))
    '''
    (1, '张三', 18, '男', ['Python', 'Java'])
    (2, '李四', 19, '女', ['C++', 'Go'])
    '''

    # >= 大于等于查询
    await select_execute_where((
        select(Student).where(Student.age >= 20)
        # SELECT * FROM public.student WHERE age >= 20
    ))
    '''
    (3, '王五', 20, '男', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', ['C#', 'Rust'])
    (6, '孙八', 23, '女', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', ['Go', 'Rust'])
    (8, '吴十', 25, '女', ['PHP', 'Ruby'])
    '''

    # <= 小于等于查询
    await select_execute_where((
        select(Student).where(Student.age <= 20)
        # SELECT * FROM public.student WHERE age <= 20
    ))
    '''
    (1, '张三', 18, '男', ['Python', 'Java'])
    (2, '李四', 19, '女', ['C++', 'Go'])
    (3, '王五', 20, '男', ['JavaScript', 'TypeScript'])
    '''
    
    # NOT 取反查询
    await select_execute_where((
        select(Student).where(~(Student.age <= 20))  # ~ 取反
        # SELECT * FROM public.student WHERE NOT (age <= 20)
    ))
    '''
    (1, '张三', 18, '男', ['Python', 'Java'])
    (2, '李四', 19, '女', ['C++', 'Go'])
    (3, '王五', 20, '男', ['JavaScript', 'TypeScript'])
    '''

if __name__ == '__main__':
    asyncio.run(select_common())
```

##### 多重条件（`AND\OR\NOT`）

> [!IMPORTANT]
>
> 当需要组合多个条件时，有两种写法：
>
> - **快捷写法**：直接在 **`.where()` 里写多个条件，用逗号 `,` 隔开，默认就是 `AND` 关系**。
> - **显式写法**：从 **`sqlmodel` 或 `sqlalchemy` 导入 `and_`, `or_`, `not_` 函数**（新版本中 **`not_` 也可以直接用 Python 的波浪号 `~` 代替**）。

###### `and_()` ...和...（`AND`）

基本语法：

```python
from sqlmodel import and_

select()
.where(
	and_(
    	<表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,  # 条件1
        <表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,  # 条件2
        ...
    ),
    ...
)

# 如果全都是 AND 关系，可以不需要 and_()，直接并排写在 where() 中即可
select()
.where(
	<表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,  # 条件1
    <表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,  # 条件2
    ...
)
```

> 关键点：**在 `and_()` 中有几个条件，就有几个 `AND`**。
>
> 注：**一个 `and_()` 就等于一个 `AND`，`and_()` 方法内都是一个个 Column 列条件**。

示例：

```python
async def select_common3():
    # and_() ...和... AND
    await select_execute_where((
        select(Student)
        .where(
            and_(
                Student.age > 20,
                Student.sex == '男'
            )
        )
        # SELECT * FROM public.student WHERE age > 20 AND sex = '男'
    ))
    '''
    (5, '钱七', 22, '男', ['C#', 'Rust'])
    (7, '周九', 24, '男', ['Go', 'Rust'])
    '''

    # and_() ...和... AND
    await select_execute_where((
        select(Student)
        .where(
            and_(
                Student.age > 20,
                Student.age < 24
            ),
            and_(
                Student.sex == '男'
            )
        )
        # SELECT * FROM public.student WHERE age > 20 AND age < 24 AND sex = '男'
    ))
    '''
    (5, '钱七', 22, '男', ['C#', 'Rust'])
    '''
    
    # 简写写法
    await select_execute_where((
        select(Student)
        .where(
            Student.age > 20,
            Student.sex == '男',
            Student.name.like('%七')
        )
        # SELECT * FROM public.student WHERE age > 20 AND sex = '男' AND name LIKE '%七'
    ))
    '''
    (5, '钱七', 22, '男', ['C#', 'Rust'])
    '''
```

###### `or_()` ...或...（`OR`）

基本语法：

```python
from sqlmodel import or_

select()
.where(
	or_(
    	<表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,  # 条件1
        <表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,  # 条件2
        ...
    ),
    ...
)
```

> 关键点：**在 `or_()` 中有几个条件，就有几个 `OR`**。
>
> 注：**一个 `or_()` 就等于一个 `OR`，`or_()` 方法内都是一个个 Column 列条件**。

示例：

```python
async def select_common4():
    # or_() ...或... OR
    await select_execute_where((
        select(Student)
        .where(
            or_(
                Student.age > 20,
                Student.sex == '男'
            )
        )
        # SELECT * FROM public.student WHERE age > 20 OR sex = '男'
    ))
    '''
    (1, '张三', 18, '男', ['Python', 'Java'])
    (3, '王五', 20, '男', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', ['C#', 'Rust'])
    (6, '孙八', 23, '女', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', ['Go', 'Rust'])
    (8, '吴十', 25, '女', ['PHP', 'Ruby'])
    '''
```

###### `not_()/~()` 非/取反（`NOT`）

语法：

```python
from sqlmodel import and_

select()
.where(
	not_(
    	
    ),
    ...
)

# not_() 也可以使用 ~() 简写形式，要么放在 and_()、or() 组合条件中，那么直接放在 Column 列字段前，表示单独添加一个 NOT
select()
.where(
	not_(<表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>)
    # 或者
    ~(<表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>)
    ...
)
```

> 注：**一个 `not_()` 或 `~()` 就等于一个 `NOT`**。
>
> 注意：**`not_()` 内只能传入一个条件**，要么**放在 `and_()、or()` 组合条件前**，那么直接**放在 Column 列字段前**，表示**单独添加一个 NOT**。

示例：

```python
async def select_common5():
    # not_() 否/取反 NOT。条件组合前加一个 NOT
    await select_execute_where((
        select(Student)
        .where(
            not_(  # NOT
                or_(  # ... OR ...，有几个条件，就有几个 OR
                    Student.age > 20,
                    Student.sex == '男'
                )
            )
            # 简写形式
            # ~(or(...))
        )
        # SELECT * FROM public.student WHERE NOT age > 20 OR sex = '男';
    ))
    '''
    (2, '李四', 19, '女', ['C++', 'Go'])
    '''

    # not_() 否/取反 NOT。单个列前加一个 NOT
    await select_execute_where((
        select(Student)
        .where(
            not_(Student.age > 20)
            # 简写形式
            # ~(Student.age > 20)
        )
        # SELECT * FROM public.student WHERE NOT age > 20;
    ))
    '''
    (1, '张三', 18, '男', ['Python', 'Java'])
    (2, '李四', 19, '女', ['C++', 'Go'])
    (3, '王五', 20, '男', ['JavaScript', 'TypeScript'])
    '''
```

###### 组合写法

```python
async def select_common6():
    # 组合写法
    await select_execute_where((
        select(Student)
        .where(
            and_(
                Student.sex == '男',
                Student.age > 20,
            ),
            or_(
                not_(Student.name.like('%七'))
                # 简写形式
                # ~(Student.name.like('%七'))
            )
        )
        # SELECT * FROM public.student WHERE sex = '男' AND age > 20 OR name NOT LIKE '%七';
    ))
    '''
    (7, '周九', 24, '男', ['Go', 'Rust'])
    '''
    
    # 组合写法2
    await select_execute_where((
        select(Student.name, Student.age)
        .where(
            ~(Student.age > 20),
            Student.sex == '男'
        )
        # SELECT name FROM public.student WHERE age < 20 AND sex = '男';
    ))
    '''
    ('张三', 18)
    ('王五', 20)
    '''
```

##### 确定范围区间（`BETWEEN ... AND`）

> [!NOTE]
>
> 对于区间判定，SQLAlchemy 提供了 **`.between(start, end)`** 方法。
>
> 如果要**取反（`NOT BETWEEN`）**，在**`.where(~(<条件表达式>))` 前加一个波浪号 `~`（代表取反/NOT）**即可。

###### `.between(start,end)` 方法

> 注意：**`.between()`** 是 **`ORM 模型对象` 中某个 Column 列字段的实例方法**，不需要额外导入。

核心含义：**`start` 表示起始区间值，`end` 表示结束区间值**。

```python
select()
.where(
	<表类名>.<Column 列名>.between(start, end)
    ...
)
```

- **`BETWEEN ... AND ...（在...和...之间）`**：

  ```python
  async def select_common2():
      # BETWEEN ... END 在 ... 和 ... 之间查询
      await select_execute_where((
          select(Student).where(Student.age.between(20, 22))
          # SELECT * FROM public.student WHERE age BETWEEN 20 AND 22
      ))
      '''
      (3, '王五', 20, '男', ['JavaScript', 'TypeScript'])
      (4, '赵六', 21, '女', ['PHP', 'Ruby'])
      (5, '钱七', 22, '男', ['C#', 'Rust'])
      '''
  ```

- **`NOT BETWEEN ... AND ...（不在 ... 和 ... 之间）`**：

  ```python
  async def select_common2():
      # NOT BETWEEN ... END 不在 ... 和 ... 之间查询
      await select_execute_where((
          select(Student).where(~(Student.age.between(20, 22)))
          # SELECT * FROM public.student WHERE age NOT BETWEEN 20 AND 22
      ))
      '''
      (1, '张三', 18, '男', ['Python', 'Java'])
      (2, '李四', 19, '女', ['C++', 'Go'])
      (6, '孙八', 23, '女', ['Swift', 'Kotlin'])
      (7, '周九', 24, '男', ['Go', 'Rust'])
      (8, '吴十', 25, '女', ['PHP', 'Ruby'])
      '''
  ```

##### 确定集合（元素区间 `IN`）

- **判定字段值是否在某个列表/集合中，使用 `.in_(列表)` 方法**。

> 注意：**后面有一个下划线**（因为 `in` 是 Python 的保留关键字）。同理，**取反使用 `.not_in(列表)`**。
>
> > **且 `in_` 和 `not_in()` 不能使用与 `List` 列表（`ARRAY` 数组）的 Column 列字段。**

注意：**`in()` 和 `not_in()`** 是 **`ORM 模型对象` 中某个 Column 列字段的实例方法**，不需要额外导入。

###### `in_()` 列值属于某个集合

```python
select()
.where(
	<表类名>.<Column 列名>.in_([<值>])
    ...
)
```

示例：

```python
async def select_common7():
    # in_() ...在...中 IN
    await select_execute_where(
        select(Student)
        .where(Student.city.in_(['北京']))
        # SELECT * FROM public.student WHERE city IN ('北京');
    )
    '''
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    '''

    # in_() ...在...中 IN
    await select_execute_where(
        select(Student)
        .where(Student.city.in_(['北京', '深圳']))
        # SELECT * FROM public.student WHERE city IN ('北京', '深圳');
    )
    '''
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    '''
```

###### `not_in()` 列值不属于某个集合

```python
select()
.where(
	<表类名>.<Column 列名>.not_in([<值>])
    ...
)
```

示例：

```python
async def select_common8():
    # not_in() ...不在...中 NOT IN
    await select_execute_where(
        select(Student)
        .where(Student.city.not_in(['北京']))
        # SELECT * FROM public.student WHERE city NOT IN ('北京');
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    '''

    # not_in() ...不在...中 NOT IN
    await select_execute_where(
        select(Student)
        .where(Student.city.not_in(['北京', '深圳']))
        # SELECT * FROM public.student WHERE city NOT IN ('北京', '深圳');
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    '''
```

##### 字符匹配（模糊查询 `LIKE`）

> [!IMPORTANT]
>
> 模糊匹配使用 **`.like()` 方法**，**通配符与 SQL 一致（`%` 代表任意多个字符，`_` 代表单个字符）**。
>
> > - **`%`**：匹配**前后的** **零个、一个或多个** 任意字符（长度不固定）
> > - **`_`**：匹配**前后的** **一个** 任意字符（长度固定为 1）
>
> - 如果想**不区分大小写**，可以使用 **`.ilike()`**。

注意：**`like()`** 是 **`ORM 模型对象` 中某个 Column 列字段的实例方法**，不需要额外导入。

###### `like()` 模糊匹配（`LIKE`）

```python
select()
.where(
	<表类名>.<Column 列名>.like('<值>')
    ...
)
```

> 注：**`like()` 是严格区分大小写的。**

示例：

```python
async def select_common10():
    # like() 模糊查询 LIKE
    await select_execute_where(
        select(Student)
        .where(Student.name.like('张%'))
        # SELECT * FROM public.student WHERE name LIKE '张%';
        # 查询出名字以张开头的所有学生
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    '''

    # like() 模糊查询 LIKE
    await select_execute_where(
        select(Student)
        .where(Student.name.like('%三'))
        # SELECT * FROM public.student WHERE name LIKE '%张';
        # 查询出名字以三结尾的所有学生
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    '''
```

###### `not_(like())` 模糊匹配取反（`NOT LIKE`）

```python
select()
.where(
	not_(<表类名>.<Column 列名>.like('<值>'))
    # 或者简写形式
	~(<表类名>.<Column 列名>.like('<值>'))
    ...
)
```

示例：

```python
async def select_common10():
    # not_(like()) 模糊查询取反 NOT LIKE
    await select_execute_where(
        select(Student)
        .where(not_(Student.name.like('张%')))
        # SELECT * FROM public.student WHERE name NOT LIKE '张%';
        # 查询出名字不以张开头的所有学生
    )
    '''
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''

    # ~(like) 模糊查询取反 NOT LIKE
    await select_execute_where(
        select(Student)
        .where(~(Student.name.like('张%')))
        # SELECT * FROM public.student WHERE name NOT LIKE '张%';
        # 查询出名字不以张开头的所有学生
    )
    '''
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''
```

###### `ilike()` 不区分大小写

```python
select()
.where(
	<表类名>.<Column 列名>.ilike('<值>')
    ...
)
```

示例：

```python
async def select_common10():
    # like() 模糊查询 LIKE
    await select_execute_where(
        select(Student)
        .where(Student.name.ilike('A%'))
        # SELECT * FROM public.student WHERE name LIKE 'A%' OR LIKE 'a%';
        # 查询出名字以A或a开头的所有学生
    )
    '''
    (24, 'Alice', 41, '男', '上海', ['Python', 'Java'])
    (32, 'alice', 34, '男', '深圳', ['Swift', 'Object-C'])
    '''
```

##### 空值判定（`IS NULL`）

> [!IMPORTANT]
>
> 在 Python 中，不能直接用 `== None`（虽然 SQLAlchemy 做了部分兼容，但不规范）。
>
> 最标准的写法是使用 **`== None`**（SQLAlchemy 会自动转为 `IS NULL`） 或 显式使用 **`.is_(None)`** 和 **`.is_not(None)`** 方法。

注意：**`is_()` 和 `is_not()`** 是 **`SQLModel` 子类实例对象中某个 Column 列字段的实例方法**，不需要额外导入。

###### `== None` & `is_(None)` 列值为空

核心含义：**`== None` 和 `is_(None)`** 是 Python 语法限制，**是 `IS NULL` 的 SQL 含义**。

```python
select()
.where(
	<表类名>.<Column 列名> == None
    # 或者
	<表类名>.<Column 列名>.is_(None)
    ...
)
```

示例：

```python
async def select_common9():
    # == None 和 is_(None) 列值为空，即列值为 NULL。相当于 IS NULL
    await select_execute_where(
        select(Student)
        .where(Student.skills == None)
        # SELECT * FROM public.student WHERE skills IS NULL;
    )
    '''
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''

    # == None 和 is_(None) 列值为空，即列值为 NULL。相当于 IS NULL
    await select_execute_where(
        select(Student)
        .where(Student.skills.is_(None))
        # SELECT * FROM public.student WHERE skills IS NULL;
    )

    '''
    (13, '黑十一', 56, '男', '北京', None)
    (14, '白十二', 57, '女', '上海', None)
    '''
```

###### `!= None` & `is_not(None)` 列值非空

核心含义：**`!= None` 和 `is_not(None)`** 是 Python 语法限制，**是 `IS NOT NULL` 的 SQL 含义**。

```python
select()
.where(
	<表类名>.<Column 列名> != None
    # 或者
	<表类名>.<Column 列名>.is_not(None)
    ...
)
```

示例：

```python
async def select_common9():
    # != None 和 is_not(None) 列值非空，即列值不为 NULL。相当于 IS NOT NULL
    await select_execute_where(
        select(Student)
        .where(Student.skills != None)
        # SELECT * FROM public.student WHERE skills IS NOT NULL;
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    '''

    # != None 和 is_not(None) 列值非空，即列值不为 NULL。相当于 IS NOT NULL
    await select_execute_where(
        select(Student)
        .where(Student.skills.is_not(None))
        # SELECT * FROM public.student WHERE skills IS NOT NULL;
    )
    '''
    (1, '张三', 18, '男', '上海', ['Python', 'Java'])
    (2, '李四', 19, '女', '北京', ['C++', 'Go'])
    (3, '王五', 20, '男', '北京', ['JavaScript', 'TypeScript'])
    (4, '赵六', 21, '女', '北京', ['PHP', 'Ruby'])
    (5, '钱七', 22, '男', '杭州', ['C#', 'Rust'])
    (6, '孙八', 23, '女', '深圳', ['Swift', 'Kotlin'])
    (7, '周九', 24, '男', '深圳', ['Go', 'Rust'])
    (8, '吴十', 25, '女', '上海', ['PHP', 'Ruby'])
    '''
```

#### `group_by()` 分组查询

##### 核心概念

核心思想：按照**某个或某些 选定 Column 列**，将 **Table 数据表**中的**所有行记录**进行**去重**、**“分组”**，最后再使用 **“聚合函数”** **对每个 “小组”** 进行**过滤、统计**。

```sql
SELECT <列名1>, <聚合函数(列名2)>
FROM <表名|视图名>
[WHERE <过滤条件>]
[GROUP BY <列名1>,... [HAVING <聚合函数(<指定列>)-过滤条件>]
```

###### 执行逻辑

1. **`WHERE` 条件过滤行**：先**把表记录中的所有行**，**根据 `WHERE` 条件**进行**过滤**

2. **`GROUP BY` 按列拆分**：

   ​	**以 `GROUP BY` 指定**的 Column **列作为单位**，将**表记录中所有 `<列名>` 为相同值**的**行记录**都拆分在一起形成**多个 “小组”**。

3. **聚合函数-计算统计**：

   ​	以 **Row 行作为单位**，对**每个 “分组” 的行记录独立执行聚合函数**（如求和、算平均值），并得到**一个结果列**。

   ⚠️注：这里的聚合结果是**用于后续 `SELECT` 结果输出时的投影展示**，它**存在于一个虚拟表中**，并**不影响 “分组”**。

   > 例如：`MAX(<列名>)` 聚合函数会**依次遍历 “分组” 中所有行记录的 `<列名>` 并进行计算判断**，直到遍历完所有行记录之后，**得出一个每个 “分组” 中所有行的 `<列名>` 最大值**，并**作为一个结果列输出**。

4. **`HAVING <聚合函数(<指定列>)-过滤条件>` 过滤分组**：

   ​	**根据 `HAVING` 给定的条件**，以 Column **指定列作为单位**，**使用聚合函数（`MAX()`...）统计计算后的结果列，过滤出符合 “聚合值条件” 的 “分组行" **。

   （例如：只看人数大于 3 人的城市，或者只看平均年龄大于 20 岁的组）

5. **结果合并、投影输出**：

   ​	将**对 `HAVING` 过滤后的 ”分组“ 进行聚合函数计算的结果列、以及其他指定聚合列、合并成一个结果集（虚拟表）**返回，并**根据 `SELECT` 筛选投影输出展示**。

###### 执行流程

> [!IMPORTANT]
>
> SQLAlchemy 表达式的链式调用顺序不影响生成的 SQL，但逻辑上数据库的执行顺序永远是： 
> **`FROM` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `ORDER BY` -> `LIMIT`**
>
> > **`FROM` 找到表** 
> >
> > ​	**→ `WHERE` 根据条件，过滤行记录** 
> >
> > ​		**→ `GROUP BY` 根据相同值的指定列，对行记录 “分组”，最终形成一个个 “分组行”，合并到一个查询结果集**
> >
> > ​			**→ `MAX()、COUNT()...` 对每个 “分组” 中的行记录进行聚合计算，得到一个结果列，放在一边**
> >
> > ​			**→ `HAVING <聚合函数(<指定列>)-过滤条件>` 使用聚合函数得到出一个结果列，并根据结果列的值过滤出符合条件的 ”分组行“** （例如：只看人数大于 3 人的城市，或者只看平均年龄大于 20 岁的组）
> >
> > ​				**→ `SELECT` 筛选出结果列投影展示**
>
> ![](C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/GROUP BY 分组查询执行逻辑.png)

###### 注意点（重点）

1. **非 `GROUP BY` 聚合列不能写在 `SELECT` 后面**：

   ​	在大多数 SQL 标准中，**`SELECT` 后面出现的列，要么必须包含在 `GROUP BY` 中，要么必须包含在聚合函数中**，绝对**不能在 `SELECT` 后面输出其他未被 `GROUP BY` 分组的 Column 列**。

   ```postgresql
   -- ❌️报错！
   SELECT department, name, COUNT(id) 
   FROM employees 
   GROUP BY department;
   
   -- ✅️正确示例
   SELECT department, <聚合函数(name)>, COUNT(id) 
   -- name 列使用聚合函数执行之后，只会配合 GROUP BY 分组分别得出一个结果行
   FROM employees 
   GROUP BY department;
   ```

   > 因为 **`name` 列并没有被分组**，所以数据库**会去列出带有 name 列的所有行记录**，但是 **`GROUP BY` 只是要列出一个结果行**，于是产生了冲突！
   >
   > 即 **`SEELCT name` 要列出所有行**，但是 **`COUNT(id)`、`department` 只有几条计算结果行，行数上无法对齐！**
   >
   > <img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/GROU BY 的分组SQL语法错误示例.png" style="zoom:50%;" />

2. **`WHERE` 和 `HAVING` 混用**：

   - **`WHERE`**：在**分组前**对**所有表记录基于条件**进行**过滤**数据（**不能包含聚合函数**）
   - **`HAVING`**：在**分组后**对**基于聚合值**进行**过滤**数据（**通常包含聚合函数**）

3. 当 **`GROUP BY` 后面跟多个 Column 列**时，SQL 会**先按第一个列分组**，然后在每个组内**再按第二个列分组**

   举例：

   ```sql
   SELECT * FROM school.student; -- 学生表的所有记录
   
   /*
   sno  | sname  | ssex | sage | sdept
   ------+--------+------+------+-------
   1001 | 张三   | 男   |   20 | CS
   1002 | 李四   | 女   |   22 | CS
   1003 | 王五   | 男   |   19 | MA
   1004 | 赵六   | 女   |   21 | MA
   1005 | 孙七   | 男   |   21 | CS
   1006 | 周八   | 女   |   20 | IS
   1007 | 吴九   | 男   |   22 | IS
   1008 | 黄石   | 男   |   20 | CS
   1009 | 迪奥   | 男   |   19 | CS
   1010 | 奥克斯 | 女   |   21 | IS
   1011 | 黑商   | 女   |   19 | CS
   1012 | 阿吉   | 男   |   23 | IS
   1013 | 阿德   | 男   |   22 | CS
   1014 | 安顿   | 男   |   21 | CS
   1016 | 青浦   | 女   |   20 | IS
   1017 | 雷士   | 男   |   20 | CS
   1018 | 阿里   | 女   |   20 | IS
   1019 | 阿飘   | 女   |   19 | CS
   1020 | 欧倩   | 女   |   20 | CS
   */
   
   
   -- 分组后：在所有分组中，先按 age 年龄分组，再按 ssex 性别分组
   SELECT sage, ssex FROM school.student GROUP BY sage, ssex ORDER BY sage;
   /*
    sage | ssex
   ------+------
      19 | 男
      19 | 女
      20 | 男
      20 | 女
      21 | 男
      21 | 女
      22 | 女
      22 | 男
      23 | 男
   */
   ```

##### `func` 聚合函数

在 SQLAlchemy 中，**聚合函数通过 `from [sqlalchemy | sqlmodel] import func` 引入**。

- **`func` 模块**是 SQLModel 专门用于**存储 SQL 中常用 “内置函数” 的一个模块**。

常用的 “聚合函数” 如下：

| 函数名                        | 作用                                                         |
| ----------------------------- | ------------------------------------------------------------ |
| **`func.count(<Column 列>)`** | 统计每个 “Group 分组” 中，**包含有 选定 Column 列**的 **总行数** |
| **`func.sum(<Column 列>)`**   | 统计每个 “Group 分组” 中，所有行记录的 **选定 Column 列**的**值总和** |
| **`func.avg(<Column 列>)`**   | 统计每个 “Group 分组” 中，所有行记录的 **选定 Column 列**的**平均值** |
| **`func.max(<Column 列>)`**   | 求出每个 “Group 分组” 中，所有行记录的 **选定 Column 列**的**最大值** |
| **`func.min(<Column 列>)`**   | 求出每个 “Group 分组” 中，所有行记录的 **选定 Column 列**的**最小值** |

> ⚠️注意：传入 “聚合函数” 统计计算的 Column 列必须使用 `group_by()` 作为分组的参考列，否则会发生查询结果集与分组结果行数不一致！

##### 基础分组查询

###### 基本语法结构

核心思想：将 **Table 数据表**中的**所有行记录**按照**某个或某些 选定 Column 列** 进行 **“分组”**，最后再使用 **“聚合函数”** **对每个 “小组”** 进行**过滤、统计**。

```python
from sqlmodel import SQLModel, select, func # 额外引入
from sqlalchemy.ext.asyncio import create_async_engine

class <表类名> (SQLModel, table=True):
    ...

engine = create_async_engine(...)

async def fun():
    async engine.connect() as conn:
        statement = (
            # 根据选定列进行分组，并将其查询出来
        	select(<表类名>.<Column 列名1>, <表类名>.<Column 列名2>, ...)
            .group_by(
            	<表类名>.<Column 列名1>,
                <表类名>.<Column 列名2>,
                ...
            )
            
        )
        
        statement = (
        	# 添加聚合函数统计列
            select(
                <表类名>.<Column 列名1>,
                func.[count|avg|sum|max|min](<表类名>.<Column 列名1>).label('别名'),
                ...
            )
            .group_by(
            	<表类名>.<Column 列名1>,
                ...
            )
        )
        
        
   		# 执行查询：result => select() 查询结果
    	result = await conn.execute(statement)
```

> 💡 **关键原则**：在 `select(...)` 中查出来的列，除了**聚合函数**（如 `count`, `sum`）以外，其余的普通列**必须**全部放进 `group_by(...)` 中。否则数据库会报错。

###### 示例

- 普通分组：

  ```python
  async def select_common2():
      # 查询所有结果
      await select_execute_where(
          select(User)
          # SELECT * FROM public.users;
      )
      '''
          (1, '张三', 18, '男', '上海')
          (2, '张三', 18, '男', '上海')
          (3, '张三', 18, '男', '上海')
          (4, '钱七', 22, '男', '杭州')
          (5, '钱七', 22, '男', '杭州')
          (6, '钱七', 22, '男', '杭州')
          (7, '孙八', 23, '女', '深圳')
          (8, '周九', 24, '男', '深圳')
          (9, '吴十', 25, '女', '上海')
          (10, '吴十', 25, '女', '上海')
          (11, '吴十', 25, '女', '上海')
          (12, '赵六', 21, '女', '北京')
          (13, '黑十一', 56, '男', '北京')
          (14, '黑十一', 56, '男', '北京')
          (15, '黑十一', 56, '男', '北京')
      '''
  
      # group_by() 分组
      await select_execute_where(
          select(User.city)
          .group_by(User.city)
          # SELECT city FROM users GROUP BY city;
          # 根据 city 列分组
      )
      '''
      ('北京')
      ('杭州')
      ('上海')
      ('深圳')
      '''
  
      # group_by() 分组
      await select_execute_where(
          select(User.age, User.city)
          .group_by(User.age, User.city)
          .order_by(User.age)
          # SELECT age FROM users GROUP BY age, city ORDER BY age;
          # 先按 age 年龄分组，后续在每个组内按 city 城市分组，最后按 age 年龄升序排序
      )
      '''
      (18, '上海')
      (21, '北京')
      (22, '杭州')
      (23, '深圳')
      (24, '深圳')
      (25, '上海')
      (56, '北京')
      '''
  ```

- 带聚合函数的分组统计列：

  ```python
  from sqlmodel import Integer, SQLModel, Field, cast, func, select
  
  async def select_common3():
      # 查询所有结果
      await select_execute_where(
          select(User)
          # SELECT * FROM public.users;
      )
      '''
          (1, '张三', 18, '男', '上海')
          (2, '张三', 18, '男', '上海')
          (3, '张三', 18, '男', '上海')
          (4, '钱七', 22, '男', '杭州')
          (5, '钱七', 22, '男', '杭州')
          (6, '钱七', 22, '男', '杭州')
          (7, '孙八', 23, '女', '深圳')
          (8, '周九', 24, '男', '深圳')
          (9, '吴十', 25, '女', '上海')
          (10, '吴十', 25, '女', '上海')
          (11, '吴十', 25, '女', '上海')
          (12, '赵六', 21, '女', '北京')
          (13, '黑十一', 56, '男', '北京')
          (14, '黑十一', 56, '男', '北京')
          (15, '黑十一', 56, '男', '北京')
      '''
  
      # group_by() 分组
      await select_execute_where(
          select(
              User.city,
              func.max(User.age).label('最大年龄'),
              func.min(User.age).label('最小年龄'),
              func.avg(User.age).label('平均年龄'),
              # 类型转换为整型
              cast(func.avg(User.age), Integer).label('平均年龄(整型)'),
              func.sum(User.age).label('总年龄'),
              func.count(User.city).label('总人数'),
          )
          .group_by(User.city)
          # SELECT city, MAX(age), MIN(age), AVG(age), SUM(age), COUNT(age) FROM users GROUP BY city;
          # 按 city 城市进行分组，统计出每个城市中人的最大年龄、最小年龄、平均年龄、总年龄、总人数
      )
      '''
      ('杭州', 22, 22, Decimal('22.0000000000000000'), 22, 66, 3)
      ('北京', 56, 21, Decimal('47.2500000000000000'), 47, 189, 4)
      ('上海', 25, 18, Decimal('21.5000000000000000'), 22, 129, 6)
      ('深圳', 24, 23, Decimal('23.5000000000000000'), 24, 47, 2)
      '''
  ```

##### `having()` 过滤分组结果

如果想对分组**后**的结果进行筛选（例如：只看人数大于 3 人的城市，或者只看平均年龄大于 20 岁的组），不能使用 `where`，必须使用 **`having`**。

- **`where`**：在**分组前**对**原始行数据**进行**过滤**（效率高，能过滤掉的尽量先用 where 过滤），**不能使用聚合函数**
- **`having`**：在**分组后**对计算出来的**聚合结果行**进行**过滤**，**只能使用聚合函数**

```python
from sqlmodel import SQLModel, select, func # 额外引入
from sqlalchemy.ext.asyncio import create_async_engine

class <表类名> (SQLModel, table=True):
    ...

engine = create_async_engine(...)

async def fun():
    async engine.connect() as conn:
        statement = (
            # 根据选定列进行分组，并将其查询出来
        	select(
            	<表类名>.<Column 列名1>,
                func.[count|avg|sum|max|min](<表类名>.<Column 列名1>).label('别名'),
                ...
            )
            .group_by( # 2. 再根据 where 过滤后的原始行记录进行 “分组”，形成一个个 “分组行”
            	<表类名>.<Column 列名1>,
                <表类名>.<Column 列名2>,
                ...
            )
            .where( # 1. 先过滤原始表的所有行记录
            	<表类名>.<Column 列名> <条件运算符（>\<\==...）> <值>,
            	<其他条件函数（and_(),or_(),in_(),...）>
            )
            .having( # 3. 最后根据 聚合统计条件 对每个 “分组行” 进行过滤，最后合并成一个结果集
            	func.[count|avg|sum|max|min](<表类名>.<Column 列名1>) <条件运算符（>\<\==...）> <值>
            )
        )
        
   		# 执行查询：result => select() 查询结果
    	result = await conn.execute(statement)
```

###### 示例

```python
async def select_common4():
    # 查询所有结果
    await select_execute_where(
        select(User)
        # SELECT * FROM public.users;
    )
    '''
        (1, '张三', 18, '男', '上海')
        (2, '张三', 18, '男', '上海')
        (3, '张三', 18, '男', '上海')
        (4, '钱七', 22, '男', '杭州')
        (5, '钱七', 22, '男', '杭州')
        (6, '钱七', 22, '男', '杭州')
        (7, '孙八', 23, '女', '深圳')
        (8, '周九', 24, '男', '深圳')
        (9, '吴十', 25, '女', '上海')
        (10, '吴十', 25, '女', '上海')
        (11, '吴十', 25, '女', '上海')
        (12, '赵六', 21, '女', '北京')
        (13, '黑十一', 56, '男', '北京')
        (14, '黑十一', 56, '男', '北京')
        (15, '黑十一', 56, '男', '北京')
    '''

    # group_by() 分组
    await select_execute_where(
        select(
            User.city,
            func.max(User.age).label('最大年龄'),
            func.min(User.age).label('最小年龄'),
            func.count(User.city).label('总人数'),
        )
        .group_by(User.city)
        .where(User.sex == '男')
        .having(
            func.max(User.age) > 20
        )
        # SELECT city, MAX(age), MIN(age), COUNT(age) FROM users
        # GROUP BY city
        # WHERE sex = '男'
        # HAVING MAX(age) > 20;

        # 在所有 sex 性别为 '男' 的表记录中，按 city 城市进行分组，统计出每个城市中人的最大年龄、最小年龄、总人数，筛选出最大年龄大于 20 的城市组
    )
    '''
    ('北京', 56, 56, 3)
    ('杭州', 22, 22, 3)
    ('深圳', 24, 24, 1)
    '''
```

#### `.subquery()` 子查询（派生表）

在 SQLAlchemy Core 的 **`select()`** 中，提供了一个 **`subquery()`** 方法。

##### 核心作用

- 将一个**完整的 `select()` 查询语句**，转换为一个 **“派生表” 或 “子查询”** **被其他主查询在 `where()` 或 `join()` 中引用**

简单来说，`subquery()` 会**将 `select()` 查询的结果打包成一个 “临时的” 虚拟表（就像 `VIEW` 视图一样）**，然后可以**像操作普通数据库表一样**去操作这个 “临时虚拟表”，比如**在更大的 `select()` 主查询中（`where()`、`join()`...）使用**。

注：**`subquery()` 返回的结果**其实底层就是一个 **`__table__` 表对象**。

> **核心用途**：用于构建需要 **中间结果** 的复杂查询，是 SQLAlchemy 表达**“嵌套查询”**或**“派生表”**的标准方法。

##### 基本语法

核心要点：`subquery()` 会**自动通过 `<ORM 模型对象>.__mapper__` 映射器 + `__table__` 表结构对象生成对应的 SQL 语句**。

- 返回某张表的**所有列**：

  ```python
  # 子查询：使用 subquery() 将 select() 的查询结果打包成一张 “虚拟表”，可提供给主查询的 where()、join() 使用
  subquery = select(User).where(User.id == 110178).subquery()
  print(subquery)  # 一条 SELECT 子查询语句
  '''
  SELECT user_test.id, user_test.name, user_test.age 
  FROM user_test
  WHERE user_test.id = :id_1
  '''
  # subquery：是一个拥有 user_test 表所有列的 “虚拟表”
  ```

- 返回某张表的**指定列**：

  ```python
  # 子查询：使用 subquery() 将 select() 的查询结果打包成一张 “虚拟表”，可提供给主查询的 where()、join() 使用
  subquery = select(User.name, User.age).where(User.id == 110178).subquery()
  print(subquery)  # 一条 SELECT 子查询语句
  '''
  SELECT user_test.name, user_test.age
  FROM user_test 
  WHERE user_test.id = :id_1
  '''
  # subquery：是一个拥有 name 和 age 2 个列的 “虚拟表”
  ```

###### Column 列的映射与引用

核心要点：**`subquery()` 会打包 `select()` 的查询结果（”虚拟表“）**，并**将 Column 列逐个映射为返回对象（`__table__` 表对象）的 `columns` 、`c` 属性**。

```python
# 指定列
subquery = select(User.name, User.age).where(User.id == 110178).subquery()
print(subquery)  # 一条 SELECT 子查询语句
"""
SELECT user_test.name 
FROM user_test 
WHERE user_test.id = :id_1
"""
print(subquery.c.name, subquery.columns.name)  # anon_1.name anon_1.name
print(subquery.c.age, subquery.columns.age)  # anon_1.age anon_1.age

print(select(User).where(User.name == subquery.c.name).compile())  # 生成的 SQL 语句
"""
SELECT user_test.id, user_test.name, user_test.age
FROM user_test, (SELECT user_test.name AS name, user_test.age AS age
FROM user_test
WHERE user_test.id = :id_1) AS anon_1
WHERE user_test.name = anon_1.name
"""
```

###### 核心优势

| **构建复杂查询**                  | 将复杂的逻辑分解为多个简单的、可读性强的步骤，再组合起来     |
| --------------------------------- | ------------------------------------------------------------ |
| **封装与复用**                    | 可以**构建一个子查询对象**，然后在**多个不同的主查询中重复使用它**，避免代码重复 |
| **作为 `JOIN` 的目标**            | 子查询可以**像普通表一样**，作为 **`join()` 的右表**，实现与**聚合或复杂计算结果的关联** |
| **作为 `FORM` 子句后的 “数据源”** | **写在 `.where()`**，等价于原生SQL中，**在 `FROM` 后面写 `(SELECT ...) AS t`，`.subquery()`** |

##### 主查询使用

> [!WARNING]
>
> 注意：**`subquery()`** 的**核心初衷**是作为一个**可能拥有多列的 “派生表”**，所以在最终生成的 SQL 语句中：
>
> - **在 Python 代码中，是在 `.where()` 里引用了子查询，但生成的 SQL 却把它放在了 `FROM` 子句中。**
>
> ```python
> async def work10():
>     async with AsyncSession(engine) as session:
>         # 1. 构建子查询：返回 Role 表所有行记录的 tag 列
>         subquery = select(Role.tag).subquery()
> 
>         # 2. 构建主查询：将子查询作为一张表 (subquery) 来使用
>         print(select(User).where(User.tag == subquery.c.tag).compile())
>         # subquery 子查询虽然是放在了 .where() 条件内，但是实际上是作为 FROM 读取的 “子表”
>         '''
>         SELECT * FROM user_test, (SELECT tag FROM Role) AS ano1 WHERE ano1.tag == user_test.tag
>         '''
> ```
>
> 这样做的目的：SQLAlchemy 的核心智能之一，它让你能够用更自然、更符合 Python 直觉的链式调用来构建查询，而不用自己操心底层 SQL 的繁琐语法细节。

###### 作为 `FROM` 数据源（`.where()`）

- **访问 “虚拟表” 的 Column 列**：

  **主查询使用**时，可以直接以 **`subquery.[columns | c].<Column 列名>`** 去**引用 “虚拟表” 返回的指定结果列**。

> [!IMPORTANT]
>
> 注：**`subquery()` 返回的结果**其实底层就是一个 **`__table__` 表对象**，它提供的 **`c`、`columns` 属性列**还可以**使用**类似于 **`or_()` OR、`and_`() AND、`in_()` IN、`~()` NOT、`like()` LIKE**.... 之类的**SQL 条件运算符函数**使用。

````python
async def work10():
    async with AsyncSession(engine) as session:
        subquery = select(User.name, User.age).subquery()
        print(subquery)  # 一条结果列为 name, age 的 SELECT 子查询语句

        # 查询 User 表中，name 与子查询（作为一张表 (subquery) 来使用）中的 name 相同的记录
        statement = select(User).where(User.name == subquery.c.name)
        result = await session.execute(statement)
        print(result.all())
        # [(User(name='Jack', age=22, id=110178),)]

    async with AsyncSession(engine) as session:
        # 按照 age 年龄段分组，统计出 User 表中超过 18 岁之后，每个年龄段的平均年龄
        subquery2 = (
            select(
                User.age, func.avg(User.age).label("avg_age")
            )  # label: 别名，必须指定，否则无法被主查询引用
            .where(User.age > 18)
            .group_by(User.age)
            .subquery()
        )
        """
        SELECT user_test.age, avg(user_test.age) AS avg_age
        FROM user_test
        WHERE user_test.age > :age_1
        GROUP BY user_test.age
        """

        # 查询 User 表中，age > 平均年龄的行记录
        statement = await session.execute(
            select(User).where(User.age > subquery2.c.avg_age)
        )
        print(select(User).where(User.age > subquery2.c.avg_age).compile())
        """
        SELECT user_test.id, user_test.name, user_test.age
        FROM user_test, (SELECT user_test.age AS age, avg(user_test.age) AS avg_age
        FROM user_test
        WHERE user_test.age > :age_1
        GROUP BY user_test.age) AS anon_1
        WHERE user_test.age > anon_1.avg_age
        """
        
        users = statement.scalars().all()
        for user in users:
            print(user.model_dump())
            """
            {'name': 'Lucy', 'age': 20, 'id': 110215}
            {'name': 'Sam', 'age': 21, 'id': 110217}
            {'name': 'Sam', 'age': 21, 'id': 110217}
            {'name': 'Bob', 'age': 24, 'id': 110219}
            {'name': 'Bob', 'age': 24, 'id': 110219}
            {'name': 'Bob', 'age': 24, 'id': 110219}
            {'name': 'Trent', 'age': 20, 'id': 110226}
            """
````

###### ====作为 `JOIN` 右表（`join()`）

> [!NOTE]
>
> **`.subquery()` 在 `join()` 中的使用，本质上是将子查询视为一张“临时表”来构建关联查询**。

核心要点是：

1. 通过 `.c.` 访问列
2. 明确且正确的 `ON` 连接条件
3. 优先用 `select()` 构建清晰的数据流

#### `.cte()` CTE 公共表表达式

#### `.from_statement()` 混合策略

​	当 **ORM 模型操作满足不了特定的复杂查询**时，可使用 **`select().from_statement()`** 方法，采取 **“ORM + 原生 SQL”** 的形式实现一些复杂的特定业务查询：

```python
# 当你需要 ORM 对象的便利性，但又想使用复杂的原生 SQL
async def get_complex_data():
    async with AsyncSession(bind=engine) as session:
        # 返回 User ORM 对象，但 SQL 是自定义的复杂查询
        result = await session.execute(
            select(User)
            .from_statement(text(
                """
                SELECT u.* FROM users u
                WHERE u.id IN (
                    SELECT user_id FROM orders 
                    WHERE amount > 1000 AND created_at > NOW() - INTERVAL '30 days'
                )
                AND u.status = 'active'
                """
            ))
        )
        users = result.scalars().all()
        
		print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None), (<class '__main__.User'>, (110213,), None), (<class '__main__.User'>, (110214,), None),...])
        
        return users  # 返回的是 User 对象列表，如果不使用 result.scalars().all()，则需使用 user.model_dump()
```

# 原始 SQL 操作

在 SQLModel（以及底层的 SQLAlchemy）中，`execute()` 是**最核心的执行机构**。

简单来说，它的作用就是**“把 SQL 指令（或 ORM 查询表达式）发送给数据库，并让数据库执行它”**。

无论是**查询、插入、更新还是删除**，最终都是**通过调用 `execute()` 来触发执行**的。

> [!IMPORTANT]
>
> 由于在 SQLModel 中，可以在**底层连接 (`Connection`)** 和 **高层会话 (`Session`)** 上同时看到 `execute()`，它们的作用和返回值略有不同。

- 在**底层 `conn.connect()` 连接**中，**`execute()`** 主要用于执行**原生 SQL 语句**或**核心表达式**。

## `execute(text())` 执行载体

### 基本语法

```python
def execute(
    statement: <原始 SQL 语句 | 表达式 | ORM 模型对象>,
    parameters: <SQL 语句的映射参数>,
)
```

### `text()` 字符串转化 SQL 语句

核心作用：**将一个纯文本的字符串，包装/标记为一个可以被数据库引擎安全执行的 SQL 语句对象**。

> [!WARNING]
>
> 如果直接把一个普通的 Python 字符串传给 `execute()`，系统会报错。所以必须用 `text()` 包裹它，告诉 SQLModel：“这是一段我已经写好的原生 SQL，请直接帮我发送给数据库。”
>
> 类似这样：
>
> ```python
> await connection.execute(f"SELECT * FROM users WHERE id = {user_id}")
> # 这样做是很危险的，不仅会报错，并且容易被执行 SQL 注入攻击！
> ```

- 需要额外**从 `sqlalchemy` 模块中引入**

```python
from sqlalchemy import text 

print(text('SELECT * FROM users;')) # 返回一个可执行的 SQL 语句 SELECT * FROM users;
```

### 核心应用场景

#### 发送原生 SQL 语句

```python
from sqlmodel import text

# ❌️错误做法（会报错）：
# await connection.execute("SELECT * FROM hero") 

# ✅️ 正确做法：
async with engine.connect() as connection:
    result = await connection.execute(text("SELECT * FROM hero"))
```

#### 绑定参数（防止 SQL 注入）

核心概念：**`text()` 方法提供了 `:`（冒号）语法**来进行**参数绑定**，类似于 Python 的 **`f""` 字符串模板**。

- **`execute()` 方法**会**在底层把参数和 SQL 语句分开处理**，确保**绝对安全，防止 SQL 注入漏洞**

> [!WARNING]
>
> ​	永远不要用 Python 的字符串拼接（如 `f"SELECT * FROM hero WHERE name = '{name}'"`）来构建 SQL，这会导致严重的 **SQL 注入漏洞**！

```python
connection = await engine.connect()

await connection.execute(
    text("SELECT ... FROM ... WHERE <Column 列> <条件表达式> :<参数名>"), {"<参数名>": <实参值>,...}
)
```

核心功能：预设 `text()` 包含的原始 SQL 语句，**在外部通过字典映射传递给绑定的 `:<参数名>`**。

示例：

```python
from sqlmodel import text

async with engine.connect() as connection:
    user_input = "Spider-Man"  # 假设这是用户输入的数据
	statement = text("SELECT * FROM hero WHERE name = :hero_name")
    # 将实际的值通过字典传给绑定的参数 :hero_name
    result = await connection.execute(statement, {"hero_name": user_input})
	print(result)  # <sqlalchemy.engine.cursor.CursorResult>
    
    # 多参数
    result = await connection.execute(
        text("SELECT * FROM users WHERE id = :id AND name = :name"),
        {
            "id": 1,
            "name": "Tom"
        }
    )
    print(result)  # <sqlalchemy.engine.cursor.CursorResult>
```

#### 执行复杂数据库命令

​	当需要执行一些 **ORM 框架无法表达**的、**特定数据库独有的高级命令**（例如**清空表、调用存储过程、视图、函数...等**），就需要使用 **`text()` 来执行对应的原始 SQL 语句**了。

例如：

- **一次性清空表**：

  ```python
  async def check_connection3():
      async with engine.connect() as connection:
          result = await connection.execute(text('DELETE FROM public.hero;'))
          print(result)
  
  # 使用底层的  Hero.__table__.drop() 也可以
  ```

- **调用 `PROCEDURE` 存储过程**：

  > [!NOTE]
  >
  > ​	核心原理：**存储过程、函数、视图**是**持久化存储在数据库服务器中**的， 在 **Python 进程端只需要连接到数据库**，并**发送对应调用的 SQL 语句给数据库服务器自己去执行**即可。

  ```sql
  -- 循环批量插入数据（自动回滚）
  SET search_path TO public;
  CREATE OR REPLACE PROCEDURE patch_insert("name" VARCHAR, age INTEGER, is_active BOOLEAN)
  LANGUAGE plpgsql
  AS $$
  DECLARE 
  	v_i INTEGER := 0;
  BEGIN
  	WHILE v_i <= 10 LOOP
  		RAISE NOTICE '循环值：%', v_i;
  		INSERT INTO public.hero(name, age, is_active) VALUES(name, age, is_active);
  		v_i := v_i + 1;
  	END LOOP;
  END $$;
  
  CALL patch_insert('Jack', 18, TRUE);
  ```

  ```python
  async def check_connection2():
      async with engine.connect() as connection:
         	# 查看当前 Schema 模式
          result = await connection.execute(text('SELECT CURRENT_SCHEMA;'))
          await analysis_result(result) # ('public',)
  
          # 调用存储过程
          result = await connection.execute(
              text('CALL patch_insert(:name, :age, :is_active);'),
              {
                  "name": "李四",
                  "age": 18,
                  "is_active": True
              }
          )
          print(result)
  
          await connection.commit() # 手动提交事务执行，否则无法执行调用存储过程的 SQL 语句
  
          
  async def analysis_result(result: CursorResult):
      print(result)  # <sqlalchemy.engine.cursor.CursorResult>
      for row in result:
          print(row)
  ```

### 解析返回结果集

核心概念：在 **`engine.connect()` 底层连接**中，使用 **`connection.execute()` 方法**执行 **`text(原始 SQL 语句)`** 后，会**返回一个 `CursorResult` 对象（返回结果集）**。

> [!NOTE]
>
> **`CursorResult` 对象**：
>
> - 类似于一个 **`生成器（Generator）`** 的形式来**存储返回结果集**，可以通过 **`for` 循环遍历 `CursorResult` 对象（结果集）**，**逐个**获取**每一条行记录**
>
> 内部存储：**`CursorResult` 对象**内部**包含**的是**一个个 `Row` 行对象（行记录）**，它既像**元组**，又像**字典**，还像**对象**。

获取 `execute()` 的查询执行结果，主要有以下形式：

##### `for x in` 生成器逐行获取

*适合数据量极大的情况，省内存*

> [!NOTE]
>
> 在 **`CursorResult` 迭代器中（查询结果集）**中，可以使用 **`for ... x in` 逐个获取 `Row` 行对象结果**：
>
> - **每一条 `Row` 对象（行记录）**都是一个 **Tuple 元组** 的形式，**元组中的每个元素对应一个 Column 列字段值**

```python
result = connection.execute(text("SELECT id, name FROM hero"))
for row in result:
    print(row[0])       # 1. 可以通过索引访问（像元组）
    print(row.name)     # 2. 可以通过列名属性访问（像对象）
    print(row["name"])  # 3. 可以通过映射键访问（像字典，旧版本语法，新版推荐前两者）
```

> [!IMPORTANT]
>
> **`CursorResult` 对象**根据**不同的操作（增删改查）**，会**添加额外不同的属性查看影响结果**：
>
> - **`SELECT` 查询**：
>
>   - **`Row()._mapping` 属性**：以 **Dict 字典**的形式**映射出每一条 `Row` 对象（结果行记录）的 Column 列存储结构**。
>
>     ​	作用：查看**每一条 `Row` 对象（行记录）对应的 Column 列字段名**，方便通过 **`row.xxx` 操作符根据 Column 列字段名获取字段值**。
>
>   ```python
>   async def test_result():
>       async with engine.connect() as connection:
>           result = await connection.execute(text('SELECT * FROM users;'))
>           pprint(result)  # <sqlalchemy.engine.cursor.CursorResult>
>   
>           # 逐行迭代 result 查询结果，并将每一行记录都赋值给 row 变量
>           for row in result:
>               pprint(row)  # 一条行记录（元组）
>               '''
>               -- 每一条都是行记录，都是元组
>               (1, '张三', 18, '男', '上海')
>               (2, '张三', 18, '男', '上海')
>               (3, '张三', 18, '男', '上海')
>               (4, '钱七', 22, '男', '杭州')
>               '''
>   
>           for row in result:
>               pprint(row._mapping)  # Python 形式的存储格式（字典）
>               print(row.id, row.name, row.age, row.sex, row.city)
>               '''
>               {'id': 1, 'name': '张三', 'age': 18, 'sex': '男', 'city': '上海'}
>               1 张三 18 男 上海
>               {'id': 2, 'name': '张三', 'age': 18, 'sex': '男', 'city': '上海'}
>               2 张三 18 男 上海
>               {'id': 3, 'name': '张三', 'age': 18, 'sex': '男', 'city': '上海'}
>               3 张三 18 男 上海
>               {'id': 4, 'name': '钱七', 'age': 22, 'sex': '男', 'city': '杭州'}
>               4 钱七 22 男 杭州
>               {'id': 5, 'name': '钱七', 'age': 22, 'sex': '男', 'city': '杭州'}
>               5 钱七 22 男 杭州
>               '''
>   ```
>
> - **`INSERT/UPDATE/DELETE` 增删改**：
>
>   - **`result.rowcount` 属性：本次 SQL 操作影响了多少行**
>
>   ```python
>   async def test_result2():
>       async with engine.connect() as connection:
>           # 增删改
>           result = await connection.execute(
>               text(
>                   'INSERT INTO users (name, age, sex, city) VALUES (:name, :age, :sex, :city);'),
>               {
>                   "name": "张三",
>                   "age": 18,
>                   "sex": "男",
>                   "city": "上海"
>               }
>           )
>           pprint(result)  # <sqlalchemy.engine.cursor.CursorResult>
>           pprint(result.rowcount)  # 1 影响了多少行数据
>   ```

##### `all()` 列表一次性获取

核心作用：**一次性获取所有查询结果行**，返回一个**列表**。

内部结构：

- 列表中的**列表元素是一个 Tuple 元组（一个元组 = 一条结果行记录）**，Tuple **元组中的每个元素**对应一个 **Column 字段值**。

  > **把数据想象成一张表格：**
  >
  > - **整个列表** = 整张表格（所有行记录）
  > - **列表里的每一个元组** = 表格里的**一条结果行记录**
  > - **元组里的每一个值** = 这一行里**某一 Column 列值**
  >
  > ```python
  > 数据 = [
  >     ("张三", 25, "北京"), # --> 一条结果行记录
  >     ("李四", 30, "上海"),
  >     ("王五", 28, "广州")
  > ]
  > ```

> [!IMPORTANT]
>
> 注意：
>
> - **只有 `SELECT` 查询返回的结果集才有 `all()` 方法**，增删改操作没有 `all()` 方法
> - **`all()`** 本质上也是一个生成器，所以**只能调用一次，后续再次调用它会报错**！

- 可直接通过 **`for ... in ...` 循环逐行遍历获取**

```python
async def test_result3():
    async with engine.connect() as connection:
        result = await connection.execute(text('SELECT * FROM users;'))

        row_all_list = result.all()
        # 一次性获取所有查询结果行记录，以列表形式返回
        print(row_all_list)
        '''
        [(1, '张三', 18, '男', '上海'), (2, '张三', 18, '男', '上海'), (3, '张三', 18, '男', '上海'), (4, '钱七', 22, '男', '杭州'), (5, '钱七', 22, '男', '杭州'),...]
        '''

        for row in row_all_list:
            print(row)
            '''
            (1, '张三', 18, '男', '上海')
            (2, '张三', 18, '男', '上海')
            (3, '张三', 18, '男', '上海')
            (4, '钱七', 22, '男', '杭州')
            (5, '钱七', 22, '男', '杭州')
            ...
            '''
            print(row._mapping)
            # {'id': 1, 'name': '张三', 'age': 18, 'sex': '男', 'city': '上海'}...
```

##### `first()` 仅获取第一行记录

核心作用：**获取查询结果的第一行（`Row` 对象）**，返回一个**元组**，**元组中的每个元素对应一个 Column 字段**。然后**自动关闭结果集**。如果没有任何数据，返回 `None`。

> [!IMPORTANT]
>
> 注意：**`first()`** 本质上也是一个生成器，所以**只能调用一次，后续再次调用它会报错**！

```python
async def test_result4():
    async with engine.connect() as connection:
        result = await connection.execute(text('SELECT * FROM users;'))

        row_first = result.first()
        # 只获取查询结果的第一行记录，只能调用一次，后续调用将会报错！
		
        print(row_first)
        '''
        (1, '张三', 18, '男', '上海')
        '''

        print(row_first._mapping)
        # {'id': 1, 'name': '张三', 'age': 18, 'sex': '男', 'city': '上海'}

        print(row_first.id, row_first.name, row_first.age,
              row_first.sex, row_first.city)
        # 1 张三 18 男 上海

        for row in row_first:
            print(row)
            '''
            1
            张三
            18
            男
            上
            ...
            '''
            # {'id': 1, 'name': '张三', 'age': 18, 'sex': '男', 'city': '上海'}...
```

### 总结

1. **翻译与传输**：将写的 `select(Hero)` 表达式或 `text("SELECT...")` 翻译成数据库懂的 SQL，并通过驱动程序发给数据库
2. **安全防护**：当配合参数（如 `{"age": 18}`）使用时，`execute()` 会自动进行**参数化查询（Parameterized Query）**，从而彻底**防止 SQL 注入攻击**
3. **返回结果网关**：获取数据库返回数据的入口，后续所有的 `.all()`, `.first()` 都要基于它来调用

# SQLAlchemy 数据操作的 3 种方式

​	在 SQLAlchemy 中，根据**不同性能消耗、不同抽象层次、不同应用场景**，从 **“底层完全控制”** 到 **“高层自动化”**，分为了以下 3 种数据操作方式：

- **原生 SQL 操作**（手动控制）：**直接发送 SQL 语句，无需转化 AST 编译**
- **基于 SQLAlchemy Core（核心）操作**（半自动化）：需**经过 AST 编译成 SQL 语句**
- **基于 ORM（对象映射器） 操作**（完全自动化）：需先**经过 Python 对象映射 -> AST 编译 -> SQL 语句**

## 核心区别对比

根据 8 个维度，理解 3 种数据操作方式的核心区别：

| 对比维度         | **原生 SQL (Raw SQL)**                                       | **SQLAlchemy Core**                                          | **SQLAlchemy ORM**                                           |
| :--------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **核心定位**     | 最直接的数据库操作语言                                       | 数据库模式的“构建器”<br />SQL 的“编译器”                     | 业务对象的“管理器”<br />实现对象与数据库的映射               |
| **编程范式**     | **纯文本字符串命令**                                         | **链式调用的 Python 表达式，可以动态构建 SQL**               | **面向对象的 Python 类实例，操作对象即操作数据**             |
| **交互对象**     | **数据库连接**（**`Engine` 引擎**）                          | **`Connection`（连接池连接）**                               | **`Session`（会话）**                                        |
| **返回结果**     | **`Row` 行记录结果集对象<br />（元组或字典）**               | **`CursorResult` 结果集<br />**（**列表字典**）              | **`ChunkedIteratorResult` 映射**<br /> **Python 模型类实例** |
| **SQL 生成**     | **完全手写**<br />每条语句都是字符串                         | **程序化生成**<br />Python 代码会被编译成 SQL                | **自动生成**<br />通过**追踪对象状态变化，自动推断并生成 SQL** |
| **开发效率**     | **低**<br />大量重复、拼接 SQL 字符串，容易出错且难以维护    | **中**<br />提供类型安全和 IDE 自动补全，比纯字符串更安全    | **高**<br />大量减少 CRUD 的样板代码，业务逻辑清晰           |
| **性能控制**     | **最高**。<br />可以精细调整每一条 SQL 的每一个细节，针对特定数据库优化 | **高**。<br />生成的 SQL 非常接近手写的逻辑，易于理解和调优  | **中**。<br />框架自动生成的 SQL 可能不够完美，复杂查询需额外优化 |
| **学习曲线**     | **低**<br />*SQL 语法*                                       | **中等**<br />*SQLAlchemy 的表达式语言*                      | **最陡峭**<br />*Session、工作单元、身份映射*                |
| **最佳实践场景** | 复杂报表、ETL 数据迁移<br />性能要求**极致性能的特定查询**   | 动态条件查询、批量操作<br />**作为 ORM 无法满足复杂查询时的补充** | **绝大多数业务应用（如 Web 后台）**<br />业务逻辑复杂，实体间关系多 |

<img src="C:/Users/win/Desktop/学习笔记体系/AI Agent/Python/03-Python Web 框架/FastAPI 异步框架/ORM 对象关系映射器/SQLModel 库/media/Python 数据库交互方式对比.png" style="zoom:60%;" />

## 原生 SQL 操作（手动控制）

直接发送字符串给数据库。**没有任何中间层，完全手写**。

- 适合执行一些数据库对象的调用。如**视图、存储过程、函数、极其复杂的特定查询（复杂报表、ETL 数据迁移...）**...

```python
# 需要自己管理游标，处理字符串拼接或参数化
async with engine.connect() as conn:
    result = conn.execute(
        text("SELECT * FROM users WHERE name = :name"),
        {"name": "squidward"}
    )
    for row in result:
        print(row)  # 返回的是元组或字典
```

## 基于 Core 操作（半自动化）

用 **Python 表达式构建一个 `select()`、`insert()`...对象**，Core 会帮你把它**编译成 SQL**，并提供更安全的数据访问方式。

- 适合执行一些**需要一定性能**、但又要**避免 SQL 注入**的查询场景

```python
from sqlalchemy import select, insert

async def execute_insert():  # 定义一个异步函数，用于初始化数据库
    async with engine.begin() as conn:  # 使用异步上下文管理器创建一个数据库连接事务
        # 执行 SQL 语句创建表
        await conn.run_sync(Hero.__table__.create, checkfirst=True)  # 创建表

        # 插入一条行数据
        await conn.execute(
            insert(Hero).values(name="李四", age=31, is_active=False)
        )
        '''
        生成的 SQL 语句：
        INSERT INTO public.hero (name, age, is_active) VALUES ($1::VARCHAR, $2::INTEGER, $3::BOOLEAN) RETURNING public.hero.id
        '''


async def execute_select():
    async with AsyncSession(engine) as conn:
        result = await conn.execute(select(User).where(User.id == 1))
        user = result.scalars().all() # 返回的是 Row 行记录列表
```

## 基于 ORM 操作（完全自动化）

操作的是 Python 类 `User`。**查询结果**直接就是 **ORM 业务对象**，你可以像操作普通 Python 对象一样操作它。

- **数据查询依然使用 Core 的 `select()`**，适合执行**绝大部分业务**的查询

```python
from sqlalchemy import select

async def exec_orm():
    # 这里完全是在写“SQL的Python化版本”
    async with AsyncSession(engine) as conn:
        result = conn.execute(select(User).where(User.name == "squidward"))
        user = result.scalars().all() # 会被直接映射为 ORM 模型对象列表

        user.name = 'Jack'  # 准备生成 UPDATE 语句

        await session.flush()

        dish = Dish(name="Cup", price=153)
        session.add(dish)  # 准备生成 INSERT 语句

        await session.flush()
```

### 混合原生 SQL 的复杂查询

​	当 **ORM 模型操作满足不了特定的复杂查询**时，可使用 **`select().from_statement()`** 方法，采取 **“ORM + 原生 SQL”** 的形式实现一些复杂的特定业务查询：

```python
# 当你需要 ORM 对象的便利性，但又想使用复杂的原生 SQL
async def get_complex_data():
    async with AsyncSession(bind=engine) as session:
        # 返回 User ORM 对象，但 SQL 是自定义的复杂查询
        result = await session.execute(
            select(User)
            .from_statement(text(
                """
                SELECT u.* FROM users u
                WHERE u.id IN (
                    SELECT user_id FROM orders 
                    WHERE amount > 1000 AND created_at > NOW() - INTERVAL '30 days'
                )
                AND u.status = 'active'
                """
            ))
        )
        users = result.scalars().all()
        
		print(session.identity_map.keys())
        # dict_keys([(<class '__main__.User'>, (110211,), None), (<class '__main__.User'>, (110212,), None), (<class '__main__.User'>, (110213,), None), (<class '__main__.User'>, (110214,), None),...])
        
        return users  # 返回的是 User 对象列表，如果不使用 result.scalars().all()，则需使用 user.model_dump()
```

