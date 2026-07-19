# 封装 Svg-Icon（webpack）

安装以下插件：

```shell
yarn add svgo svgo-loader svg-sprite-loader --dev
```

`icons`：

- `svg`：`.svg` 图片目录

> 将 `.svg` 文件编译并导入项目中

```javascript
// 这里是 ./svg是路径
const webpackContext = require.context('./svg', false, /\.svg$/)
const requireAll = (requireContext) => {
	// requireContext.keys()   匹配的 文件路径数组
	return requireContext.keys().map(requireContext)
}

// 得到一个完整解析的module数组
requireAll(webpackContext)
```

`svgo.yml`：

```yml
# replace default config

# multipass: true
# full: true

plugins:
  # - name
  #
  # or:
  # - name: false
  # - name: true
  #
  # or:
  # - name:
  #     param1: 1
  #     param2: 2

  - removeAttrs: # 删除 svg 标签的以下属性
      attrs:
        - 'fill' # fill 颜色填充
        - 'fill-rule' # 颜色填充规则
```

`Svg-Icon.vue`：

```vue
<template>
  <!-- 如果是外部链接的 svg 资源，则使用 div 包裹 -->
  <div v-if="isExternal" :style="externalIconStyle" class="svg-external-icon svg-icon" :class="className"></div>
  <!-- 如果是项目内部的 svg 资源，则直接用 svg 标签展示 -->
  <svg v-else class="svg-icon" :class="className" aria-hidden="true">
    <use :xlink:href="iconStyle" />
  </svg>
</template>

<script setup>
/**
 * svg: <svg></svg> 图标只需传入对应的 <use xlink:href=""></use> 值即可
 */
import { computed, defineProps } from 'vue'
import { isExternal as external } from './validate'

const props = defineProps({
  icon: {
    // svg 引用的名称，由 svg-sprite-loader 插件解析之后的 symbolId 来决定，通常为 `name` ： 即 svg 文件名
    type: String,
    default: ''
  },
  // svg 图标的额外自定义类名
  className: {
    type: String,
    default: ''
  }
})

/**
 * 判断是否为外部链接的 svg 图标
 */
const isExternal = computed(() => external(props.icon))

/**
 * 外部图标的样式
 */
const externalIconStyle = computed(() => {
  return {
    mask: `url(${props.icon}) no-repeat 50% 50%`, // mask: svg 图标的背景
    [`-webkit-mask`]: `url(${props.icon}) no-repeat 50% 50`
  }
})

/**
 * 项目内部 svg 资源的样式
 * icon: svg 文件名
 * #icon-${icon}: 根据 id 来找到对应的 svg 图标
 */
const iconStyle = computed(() => `#icon-${props.icon}`)
</script>

<style lang="less" scoped>
.svg-icon {
	width: 1em;
	height: 1em;
	vertical-align: -0.15em;
	fill: currentColor; // fill 颜色填充：currentColor 根据 color 属性来指定
	overflow: hidden;
}

.svg-external-icon {
	background-color: currentColor;
	mask-size: cover; // 背景填充
	display: inline-block;
}
</style>
```

`validate.js`：

```javascript
// 判断是否是以 https|mailto|tel 开头的外部链接资源
export function isExternal(path) {
  return /^(https?:|mailto:|tel:)/.test(path);
}
```

使用：

```vue
<svg-icon icon="404"></svg-icon>
```

# 从 0 开始搭建一个大型项目

项目技术栈基于 Vue3 + TS + Vite + Pinia + Element Plus，工具依赖主要包括：eslint、prettier、styleLint、husky、commitLint...

## 开始创建项目

1、搭建 `vite` + TS + Vue3 基本结构：

```shell
npm/yarn create vite
```

- 对应选择 Vue 、TS
- 执行 `yarn/npm install` 安装项目依赖

package.json：

```json
{
  "type": "module",
  "scripts": {
    "dev": "vite --open",
    "build": "vue-tsc && vite build",
    "preview": "vite preview",
  },
}
```

- **type：`module` 使用 ESModule 语法**
- **scripts：**
  - **`dev: vite --open` 启动项目时自动打开浏览器**
  - **`build: "vue-tsc && vite build"`：构建生产包**
  - **`preview: "vite preview"`：构建生产包之后，实时预览项目效果**

如果 `ts.config.json` 和 `ts.config.node.json` 报错，则添加 `types` 字段配置为 `node`：

```json
{
    "types": ["node"]
}
```

- 表示在 `/node_modules/@/types` 目录下查找并使用 `node` 的类型声明文件解析 `ts.config.json` 文件。

## 基本配置搭建

### 一、eslint 搭建

eslint中文官网:http://eslint.cn/

> ESLint最初是由[Nicholas C. Zakas](http://nczonline.net/) 于2013年6月创建的开源项目。它的目标是提供一个插件化的 **javascript代码检测工具**。

#### 安装及配置

首先安装eslint：

```shell
$yarn add eslint -D
```

生成项目配置文件：

```shell
$npx eslint --init
```

选择环境配置：

![](media/v3/eslint -init 生成配置文件.png)

会生成一个 `.eslint.cjs` 配置文件：

#### 安装 vue3环境代码校验插件

```shell
$yarn add -D eslint-plugin-import eslint-plugin-vue eslint-plugin-prettier eslint-config-prettier eslint-plugin-node @babel/eslint-parser eslint-plugin-html babel-eslint
```

依赖说明：

```shell
# 让所有与prettier规则存在冲突的Eslint rules失效，并使用prettier进行代码检查
"eslint-config-prettier": "^8.6.0",
"eslint-plugin-import": "^2.27.5",
"eslint-plugin-node": "^11.1.0",
```

```shell
# 运行更漂亮的Eslint，使prettier规则优先级更高，Eslint优先级低
"eslint-plugin-prettier": "^4.2.1",
```

```shell
# vue.js的Eslint插件（查找vue语法错误，发现错误指令，查找违规风格指南
"eslint-plugin-vue": "^9.9.0",
```

```shell
# 该解析器允许使用Eslint校验所有babel code
"@babel/eslint-parser": "^7.19.1",
```

#### **.eslint.cjs** 配置文件

```json
module.exports = {
  root: true,
  // parser: 'babel-eslint',
  env: {
    node: true
  },
  // extends: ["plugin:vue/base", "plugin:vue/recommended"],
  extends: ['plugin:vue/base', 'plugin:prettier/recommended'],
  parserOptions: {
    parser: 'babel-eslint'
  },
  plugins: ['html', 'vue'],
  rules: {
    /*
    "off"或者0    //关闭规则关闭
    "warn"或者1    //在打开的规则作为警告（不影响退出代码）
    "error"或者2    //把规则作为一个错误（退出代码触发时为1）
    */

    'no-var': 'error', // 禁止使用var
    'prefer-const': 'error', // 建议使用const
    'no-const-assign': 'error', // 禁止修改使用const（no-const-assign）声明的变量
    'object-shorthand': 'error', // 方法属性值简写
    'quote-props': ['error', 'as-needed'], // 只对那些无效的标示使用引号 ''
    'no-array-constructor': 'error', // 数组要求字面量赋值
    'no-new-object': 'error', // 对象使用字面值创建对象
    'array-callback-return': 'error', // 在数组方法的回调中强制执行
    'prefer-destructuring': [
      'error',
      {
        array: true,
        object: true
      },
      {
        enforceForRenamedProperties: false
      }
    ], // 用对象的解构赋值来获取和使用对象某个或多个属性值
    quotes: ['error', 'single'], // string 统一用单引号 ''
    'prefer-template': 'error', // 建议使用模板字符串
    'no-eval': 'error', // 禁止使用eval
    'no-useless-escape': 'error', // 不要使用不必要的转义字符
    'func-style': 'error', // 用命名函数表达式而不是函数声明
    'prefer-rest-params': 'error', // 建议使用rest参数而不是参数
    'space-before-function-paren': ['error', 'never'], // 函数前不允许使用空格或
    'space-before-blocks': ['error', 'always'], // 块前需要空格
    'no-param-reassign': 'error', // 不允许重新分配函数参数
    'prefer-spread': 'error', // 建议使用spread语法而不是.apply（）
    'prefer-arrow-callback': 'error', // 建议使用箭头函数
    'arrow-spacing': 'error', // 箭头函数的箭头前后需要空格
    //  "arrow-parens": ["error", "always"], // 在arrow函数参数中需要paren
    'arrow-body-style': ['error', 'always'], // 在箭头函数体中需要大括号
    'no-confusing-arrow': ['error', { allowParens: true }], // 不允许箭头函数与比较混淆
    'no-useless-constructor': 'error', // 不允许不必要的构造函数
    'no-dupe-class-members': 'error', // 不允许在类成员中使用重复名称
    'no-duplicate-imports': ['error', { includeExports: true }], // 不允许重复导入
    //  "import/no-mutable-exports": "error", // 不要导出可变的绑定
    //  "import/prefer-default-export": "error", // 在只有一个导出的模块里，用 export default 更好
    //  "import/first": "error", // import 放在其他所有语句之前
    'dot-notation': 'error', // 访问属性时使用点符号
    'no-restricted-properties': 'error', // 做幂运算时用幂操作符 **
    'one-var': ['off', 'always'], // 强制在函数中单独声明变量
    'no-multi-assign': 'error', // 不要使用连续变量分配
    'no-plusplus': 'error', // 不要使用一元递增递减运算符（++， --）
    'no-unused-vars': 'off', // 不允许有未使用的变量
    eqeqeq: ['error', 'always'], // 使用 === 和 !== 而不是 == 和 !=
    'no-case-declarations': 'error', // 不允许在case/default子句中使用词法声明
    'no-nested-ternary': 'error', // 三元表达式不应该嵌套，通常是单行表达式
    'no-unneeded-ternary': 'error', // 避免不需要的三元表达式
    'no-mixed-operators': 'error', // 不允许不同运算符的混合
    'nonblock-statement-body-position': ['error', 'beside'], // 强制单行语句的位置
    'brace-style': 'error', // 需要大括号样式
    'no-else-return': 'error', // 如果if语句都要用return返回，那后面的else就不用写了。如果if块中包含return，它后面的else if块中也包含了return，这个时候就可以把else if拆开
    'spaced-comment': [
      'error',
      'always',
      {
        line: {
          markers: ['/'],
          exceptions: ['-', '+']
        },
        block: {
          markers: ['!'],
          exceptions: ['*'],
          balanced: true
        }
      }
    ],
    //  "indent": ["error", 2, { "SwitchCase": 1}], // 强制2个空格
    'keyword-spacing': ['error', { before: true }], // 在关键字前后强制使用一致的间距
    'space-infix-ops': ['error', { int32Hint: false }], // 用空格来隔开运算符
    'padded-blocks': ['error', 'never'], // 不要故意留一些没必要的空白行
    'array-bracket-spacing': ['error', 'never'], // 方括号里不要加空格
    'object-curly-spacing': ['error', 'always'], // 花括号 {} 里加空格
    'comma-spacing': ['error', { before: false, after: true }], //  , 前避免空格， , 后需要空格
    'key-spacing': ['error', { beforeColon: false }], // 在对象的属性中， 键值之间要有空格
    'no-trailing-spaces': 'error', // 行末不要空格
    'no-multiple-empty-lines': 'error', // 避免出现多个空行。 在文件末尾只允许空一行
    'no-new-wrappers': 'error', // 不允许基元包装实例
    radix: ['error', 'as-needed'], // 需要基数参数
    //  "id-length": "error",
    camelcase: ['error', { properties: 'always' }], // 要求驼峰式命名对象、函数、实例
    'new-cap': 'off', // 要求构造函数名称以大写字母开头
    'no-underscore-dangle': 'error' // 不要用前置或后置下划线
  }
};
```

或者：

```javascript
module.exports = {
	root: true,
	parserOptions: {
		ecmaVersion: 'latest',
		sourceType: 'module',
		ecmaFeatures: {
			jsx: true
		},
		parser: '@babel/eslint-parser'
	},
	env: {
		browser: true,
		es6: true,
		node: true,
		jest: true
	},
	extends: [
		'plugin:vue/essential',
		'eslint:recommended',
		'plugin:vue/recommended',
		'plugin:prettier/recommended'
	],
	/*
	 * "off" 或 0    ==>  关闭规则
	 * "warn" 或 1   ==>  打开的规则作为警告（不影响代码执行）
	 * "error" 或 2  ==>  规则作为一个错误（代码不能执行，界面报错）
	 */
	rules: {
		// eslint-plugin-vue (https://eslint.vuejs.org/rules/)
		'vue/multi-word-component-names': 'off', // 要求组件名称始终为 “-” 链接的单词
		'vue/script-setup-uses-vars': 'error', // 防止<script setup>使用的变量<template>被标记为未使用
		'vue/no-mutating-props': 'off', // 不允许组件 prop的改变
		'vue/attribute-hyphenation': 'off', // 对模板中的自定义组件强制执行属性命名样式
		'vue/comment-directive': 'off', // 关闭对模板中最后一行的检测
		'vue/max-attributes-per-line': [
			2,
			{
				singleline: 10,
				multiline: {
					max: 1
				}
			}
		],
		'vue/singleline-html-element-content-newline': 'off',
		'vue/multiline-html-element-content-newline': 'off',
		'vue/name-property-casing': ['error', 'PascalCase'],
		'vue/no-v-html': 'off',

		// eslint（https://eslint.bootcss.com/docs/rules/）
		'prettier/prettier': [
			'error',
			{
				endOfLine: 'auto' // 不让prettier检测文件每行结束的格式
			}
		],
		'no-var': 'error', // 要求使用 let 或 const 而不是 var
		'no-multiple-empty-lines': [
			'warn',
			{
				max: 1
			}
		], // 不允许多个空行
		'no-console': process.env.NODE_ENV === 'production' ? 'error' : 'off',
		'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off',
		'no-unexpected-multiline': 'error', // 禁止空余的多行
		'no-useless-escape': 'off', // 禁止不必要的转义字符
		'accessor-pairs': 2,
		'arrow-spacing': [
			2,
			{
				before: true,
				after: true
			}
		],
		'block-spacing': [2, 'always'],
		'brace-style': [
			2,
			'1tbs',
			{
				allowSingleLine: true
			}
		],
		camelcase: [
			0,
			{
				properties: 'always'
			}
		],
		'comma-dangle': [2, 'never'],
		'comma-spacing': [
			2,
			{
				before: false,
				after: true
			}
		],
		'comma-style': [2, 'last'],
		'constructor-super': 2,
		curly: [2, 'multi-line'],
		'dot-location': [2, 'property'],
		'eol-last': 2,
		eqeqeq: [
			'error',
			'always',
			{
				null: 'ignore'
			}
		],
		'generator-star-spacing': [
			2,
			{
				before: true,
				after: true
			}
		],
		'handle-callback-err': [2, '^(err|error)$'],
		// 缩进size为tab缩进
		indent: [
			2,
			'tab',
			{
				SwitchCase: 1
			}
		],
		'jsx-quotes': [2, 'prefer-single'],
		'key-spacing': [
			2,
			{
				beforeColon: false,
				afterColon: true
			}
		],
		'keyword-spacing': [
			2,
			{
				before: true,
				after: true
			}
		],
		'new-cap': [
			2,
			{
				newIsCap: true,
				capIsNew: false
			}
		],
		'new-parens': 2,
		'no-array-constructor': 2,
		'no-caller': 2,
		'no-class-assign': 2,
		'no-cond-assign': 2,
		'no-const-assign': 2,
		'no-control-regex': 0,
		'no-delete-var': 2,
		'no-dupe-args': 2,
		'no-dupe-class-members': 2,
		'no-dupe-keys': 2,
		'no-duplicate-case': 2,
		'no-empty-character-class': 2,
		'no-empty-pattern': 2,
		'no-eval': 2,
		'no-ex-assign': 2,
		'no-extend-native': 2,
		'no-extra-bind': 2,
		'no-extra-boolean-cast': 2,
		'no-extra-parens': [2, 'functions'],
		'no-fallthrough': 2,
		'no-floating-decimal': 2,
		'no-func-assign': 2,
		'no-implied-eval': 2,
		'no-inner-declarations': [2, 'functions'],
		'no-invalid-regexp': 2,
		'no-irregular-whitespace': 2,
		'no-iterator': 2,
		'no-label-var': 2,
		'no-labels': [
			2,
			{
				allowLoop: false,
				allowSwitch: false
			}
		],
		'no-lone-blocks': 2,
		'no-mixed-spaces-and-tabs': 2,
		'no-multi-spaces': 2,
		'no-multi-str': 2,
		'no-native-reassign': 2,
		'no-negated-in-lhs': 2,
		'no-new-object': 2,
		'no-new-require': 2,
		'no-new-symbol': 2,
		'no-new-wrappers': 2,
		'no-obj-calls': 2,
		'no-octal': 2,
		'no-octal-escape': 2,
		'no-path-concat': 2,
		'no-proto': 2,
		'no-redeclare': 2,
		'no-regex-spaces': 2,
		'no-return-assign': [2, 'except-parens'],
		'no-self-assign': 2,
		'no-self-compare': 2,
		'no-sequences': 2,
		'no-shadow-restricted-names': 2,
		'no-spaced-func': 2,
		'no-sparse-arrays': 2,
		'no-this-before-super': 2,
		'no-throw-literal': 2,
		'no-trailing-spaces': 2,
		'no-undef': 2,
		'no-undef-init': 2,
		'no-unmodified-loop-condition': 2,
		'no-unneeded-ternary': [
			2,
			{
				defaultAssignment: false
			}
		],
		'no-unreachable': 2,
		'no-unsafe-finally': 2,
		'no-unused-vars': [
			2,
			{
				vars: 'all',
				args: 'none'
			}
		],
		'no-useless-call': 2,
		'no-useless-computed-key': 2,
		'no-useless-constructor': 2,
		'no-whitespace-before-property': 2,
		'no-with': 2,
		'one-var': [
			2,
			{
				initialized: 'never'
			}
		],
		'operator-linebreak': [
			2,
			'after',
			{
				overrides: {
					'?': 'before',
					':': 'before'
				}
			}
		],
		'padded-blocks': [2, 'never'],
		quotes: [
			2,
			'single',
			{
				avoidEscape: true,
				allowTemplateLiterals: true
			}
		],
		semi: [2, 'never'],
		'semi-spacing': [
			2,
			{
				before: false,
				after: true
			}
		],
		'space-before-blocks': [2, 'always'],
		'space-before-function-paren': 0,
		'space-in-parens': [2, 'never'],
		'space-infix-ops': 2,
		'space-unary-ops': [
			2,
			{
				words: true,
				nonwords: false
			}
		],
		'spaced-comment': [
			2,
			'always',
			{
				markers: ['global', 'globals', 'eslint', 'eslint-disable', '*package', '!', ',']
			}
		],
		'template-curly-spacing': [2, 'never'],
		'use-isnan': 2,
		'valid-typeof': 2,
		'wrap-iife': [2, 'any'],
		'yield-star-spacing': [2, 'both'],
		yoda: [2, 'never'],
		'prefer-const': 2,
		'object-curly-spacing': [
			2,
			'always',
			{
				objectsInObjects: false
			}
		],
		'array-bracket-spacing': [2, 'never']
	}
}
```

#### **.eslintignore忽略文件**

`.eslintignore` 文件：**排除不需要被 `eslint` 检查的目录**。

```
dist
node_modules
```

#### package.json 配置检测脚本

```json
"scripts": {
    "lint": "eslint src",
    "fix": "eslint src --fix",
}
```

- **`npm run lint`：检测项目中代码的语法错误**

![](media/v3/npm run lint 检测语法错误.png)

- **`npm run fix`：修正项目中语法错误的代码**

### 二、prettier 配置 

eslint针对的是javascript，他是一个检测工具，包含js语法以及少部分格式问题，在eslint看来，语法对了就能保证代码正常运行，格式问题属于其次；

而prettier属于格式化工具，它看不惯格式不统一，所以它就把eslint没干好的事接着干，另外，prettier支持包含js在内的多种语言。

总结起来，**eslint和prettier这俩兄弟一个保证js代码质量，一个保证代码美观**。

#### **安装依赖包**

```shell
$yarn add -D eslint-plugin-prettier@^4.2.1 prettier@2.8.0 eslint-config-prettier
```

> 也可以安装 VSCode 自带的 Prettier 插件来完成保存文件自动格式化

#### .prettierrc.js 添加规则

`.prettierrc.json`：用来**编写 `prettier` 代码格式化规则**：

```json
module.exports = {
  // 一行最多 100 字符
  printWidth: 100,
  // 不使用缩进符，而使用空格
  useTabs: false,
  // 使用 2 个空格缩进
  tabWidth: 2,
  tabSize: 2,
  // 行尾需要有分号
  semi: true,
  trailingComma: 'none', // 是否使用尾逗号，有三个可选值"<none|es5|all>"
  // 使用单引号
  singleQuote: true,
  // jsx 不使用单引号，而使用双引号
  jsxSingleQuote: false,
  // 大括号内的首尾需要空格
  bracketSpacing: true,
  // jsx 标签的反尖括号需要换行
  jsxBracketSameLine: false,
  // 在单个箭头函数参数周围加上括号<avoid|always>
  arrowParens: 'avoid',
  // 不需要写文件开头的 @prettier
  requirePragma: false,
  // 不需要自动在文件开头插入 @prettier
  insertPragma: false,
  // 使用默认的折行标准
  proseWrap: 'preserve',
  // 换行符使用 lf 结尾是 \n \r \n\r auto
  endOfLine: 'lf',
  vueIndentScriptAndStyle: true,
};
```

或者：

```javascript
module.exports = {
	useTabs: true, // 是否使用 Tab 制表符
	tabWidth: 2, // 首行缩进
	printWidth: 100, // 折行的字符数
	singleQuote: true, // 是否使用单引号（代替双引号）
	jsxSingleQuote: true, // 是否使用单引号（代替双引号）
	trailingComma: 'none', // 是否使用尾逗号，有三个可选值"<none|es5|all>"
	semi: false // 是否自动尾加 ; 分号
}
```

#### .prettierignore 忽略文件

作用：**忽略不被 `prettier` 代码格式化的目录**。

```shell
/dist/*
/html/*
.local
/node_modules/**
**/*.svg
**/*.sh
/public/*
```

#### .eslintrc.cjs 配置依赖

```json
{
    "extends": [
        //...
        'plugin:prettier/recommended'
    ]
}
```

### 三、stylelint 配置

`stylelint` 是用于对 CSS 代码格式化的 lint 工具。可格式化css代码，检查css语法错误与不合理的写法，指定css书写顺序等。

- `stylelint-config-standard` 是 stylelint 的推荐配置

- `stylelint-order` css 属性排序插件(先写定位，再写盒模型，再写内容区样式，最后写 CSS3 相关属性)

- `stylelint-config-recess-order` stylelint-order 插件的第三方配置

假设项目使用 sass 和 postcss 预处理器：

#### 安装依赖

```shell
$yarn add -D add sass sass-loader stylelint postcss postcss-scss postcss-html stylelint-config-prettier stylelint-config-recess-order stylelint-config-recommended-scss stylelint-config-standard stylelint-config-standard-vue stylelint-scss stylelint-order stylelint-config-standard-scss
```

#### .stylelintrc.cjs 配置文件

> - **官网:https://stylelint.bootcss.com/**

`.stylelintrc.cjs`：**配置 `stylelint` 工具的 CSS 代码格式化规则**。

```javascript
module.exports = {
  processors: [],
  plugins: [],
  extends: ['stylelint-config-standard', 'stylelint-config-recess-order'],
  rules: {},	// 可以自己自定一些规则
};
```

#### .stylelintignore 忽略文件

作用：**配置忽略不被 `stylelint` 工具检测的目录**。

```
/node_modules/*
/dist/*
/html/*
/public/*
```

#### 配置 scripts 运行脚本

```json
"scripts": {
    "lint:style": "stylelint src/**/*.{css,scss,vue} --cache --fix"
}
```

作用：**对 `src` 目录下的 `.css/.scss/.vue` 文件进行 `stylelint` 工具的 CSS 代码格式化**。

##### 配合 prettier eslint 统一处理

最后配置统一的 prettier 来格式化我们的 **js和css，html代码**

```json
"scripts": {
    "dev": "vite --open",
    "build": "vue-tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint src",
    "fix": "eslint src --fix",
    "format": "prettier --write \"./**/*.{html,vue,ts,js,json,md}\"",
    "lint:eslint": "eslint src/**/*.{ts,vue} --cache --fix",
    "lint:style": "stylelint src/**/*.{css,scss,vue} --cache --fix"
  },
```

- **`format`：`"prettier --write \"./**/*.{html,vue,ts,js,json,md}\""`**
  - **对 `html\vue\ts\js\json\md` 文件进行 prettier 工具格式化**
- **`lint:eslint`：`eslint src/**/*.{ts,vue} --cache --fix`**
  - **对 `src/`目录下的 `.ts/.vue` 文件进行检测**

### 四、husky + lint-staged 配置

在上面我们已经集成好了我们代码校验工具，但是需要每次手动的去执行命令才会格式化我们的代码。如果有人没有格式化就提交了远程仓库中，那这个规范就没什么用。所以我们需要强制让开发人员**按照代码规范来提交**。

需要**利用 husky 在代码提交之前触发git hook(git在客户端的钩子)，然后自动执行 `npm run format`来自动的格式化我们的代码**

`lint-staged` 用于对 git 暂存区中的文件执行代码检测

#### 安装

```shell
yarn add husky lint-staged -D
```

#### 初始化 husky

注：**前提这是一个 Git 本地仓库**。

```shell
npx husky-init
```

作用：**会在根目录下生成个一个 `.husky` 目录，在这个目录下面会有一个 `pre-commit`文件，这个文件里面的命令在我们执行 `commit` 的时候就会执行**。

在 `.husky/pre-commit` 文件添加如下命令：

```shell
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npm run format
```

**当我们对代码进行 commit 操作的时候，就会执行命令，对代码进行 `npm run format` 格式化，然后再提交**。（如果远程仓库代码没有更新的话，重新提交一下）

#### 配置 lint-staged 规则

在 `package.json` 里 添加：

```json
"lint-staged": {
    "*.{js,vue}": [
      "prettier --write",
      "eslint --fix",
    ],
    "*.less": [
      "stylelint --fix"
    ]
}
```

#### 配置 husky 检验钩子

在 `package.json` 里 添加：

```json
"husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
}
```

### 五、commitlint 配置

`commitlint` ：**统一配置 `git commit` 时输入的信息规范**。对于我们的commit信息，也是有统一规范的，不能随便写,要让每个人都按照统一的标准来执行，我们可以利用commitlint来实现。

#### 安装依赖

```shell
yarn add -D @commitlint/config-conventional @commitlint/cli 
```

#### commitlint.config.cjs 文件配置

`commitlint.config.cjs`：**用于配置 `git commit` 时提交信息的规范**。

```json
/*
  规范commit日志
  https://commitlint.js.org
*/

const types = [
    'build', // 主要目的是修改项目构建系统（例如glup，webpack，rollup的配置等）的提交
    'ci', // 修改项目的持续集成流程（Kenkins、Travis等）的提交
    'chore', // 构建过程或辅助工具的变化
    'docs', // 文档提交（documents）
    'feat', // 新增功能（feature）
    'fix', // 修复 bug
    'pref', // 性能、体验相关的提交
    'refactor', // 代码重构
    'revert', // 回滚某个更早的提交
    'style', // 不影响程序逻辑的代码修改、主要是样式方面的优化、修改
    'test', // 测试相关的开发,
  ],
  typeEnum = {
    rules: {
      'type-enum': [2, 'always', types],
    },
    value: () => {
      return types;
    },
  };

module.exports = {
  extends: ['@commitlint/config-conventional'],
  /*
  Level [0..2]: 0 disables the rule. For 1 it will be considered a warning for 2 an error.
  https://commitlint.js.org/#/reference-rules
*/
  rules: {
    'type-enum': typeEnum.rules['type-enum'],
    'subject-full-stop': [0, 'never'],
    'subject-case': [0, 'never'],
  },
};
```

#### 在 package.json 中配置scripts命令

```json
// 在scrips中添加下面的代码
{
  "scripts": {
    "commitlint": "commitlint --config commitlint.config.cjs -e -V"
  },
}
```

配置结束，现在当我们填写 commit 信息的时候，前面就需要带着下面的 subject：

```
'feat',//新特性、新功能
'fix',//修改bug
'docs',//文档修改
'style',//代码格式修改, 注意不是 css 修改
'refactor',//代码重构
'perf',//优化相关，比如提升性能、体验
'test',//测试用例修改
'chore',//其他修改, 比如改变构建流程、或者增加依赖库、工具等
'revert',//回滚到上一个版本
'build',//编译相关的修改，例如发布版本、对项目构建或者依赖的改动
```

#### 配置 husky

```shell
npx husky add .husky/commit-msg
```

会在项目根目录的 `.husky` 目录下生成一个 `commit-msg` 文件，添加以下命令：

```shell
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npm run commitlint
```

或者，更详细的控制：

```shell
#!/bin/sh

# 用 `` 可以将命令的输出结果赋值给变量
# 获取当前提交的 commit msg
commit_msg=`cat $1`

msg_re="^(feat|fix|docs|style|refactor|perf|test|workflow|build|ci|chore|release|workflow)(\(.+\))?: .{1,100}"

if [[ ! $commit_msg =~ $msg_re ]]
then
    echo "不合法的 commit 消息提交格式，请使用正确的格式："
    echo "请使用(feat|fix|docs|style|refactor|perf|test|workflow|build|ci|chore|release|workflow):xxx，1-100个字符 的信息"
    # 异常退出
    exit 1
fi
```

作用：**将 `commitlint` 与 `husky` 联合，在 `git commit` 时检测提交信息规范，同时进行代码格式化**。

当我们 commit 提交信息时，就不能再随意写了，**必须是 git commit -m 'fix: xxx' 符合类型的才可以，需要注意的是类型的后面需要用英文的 :，并且冒号后面是需要空一格的，这个是不能省略的**。

> 如果不按以上 `git commit -m 'xx: xx'` 规则来，则会出现以下错误提示：
>
> ![](media/v3/commitlint 提交规范.png)

### 六、统一使用一个包管理工具

团队开发项目的时候，需要统一包管理器工具,因为不同包管理器工具下载同一个依赖，可能版本不一样。

导致项目出现bug问题，因此包管理器工具需要统一管理！！！

- 在根目录创建 `scripts/preinstall.js`文件，添加下面的内容

```javascript
// yarn: 使用的包管理工具 npm/yarn/pnpm
if (!/yarn/.test(process.env.npm_execpath || '')) {
  console.warn(
    `\u001b[33mThis repository must using pnpm as the package manager ` +
    ` for scripts to work properly.\u001b[39m\n`,
  )
  process.exit(1)
}
```

配置命令：

```json
"scripts": {
    "preinstall": "node ./scripts/preinstall.js"
}
```

**当我们使用npm或者 pnpm 来安装包的时候，就会报错了。原理就是在install的时候会触发 `preinstall（npm提供的生命周期钩子）`这个文件里面的代码。**

## 项目集成

### 集成 element-plus

- 官网地址: https://element-plus.gitee.io/zh-CN/

#### 安装依赖

```shell
yarn add element-plus @element-plus/icons-vue
```

- `@element-plus/icons-vue`：element-plus 的 icon 库

**入口文件 main.ts 全局安装element-plus,element-plus默认支持语言英语设置为中文**

```javascript
import ElementPlus from 'element-plus';
import 'element-plus/dist/index.css'
//@ts-ignore忽略当前文件ts类型的检测否则有红色提示(打包会失败)
import zhCn from 'element-plus/dist/locale/zh-cn.mjs' // 国际化配置
app.use(ElementPlus, {
    locale: zhCn
})
```

**Element Plus 全局组件类型声明**

> 如果使用 `Volar`，则使用以下配置：

```json
// tsconfig.json
{
  "compilerOptions": {
    // ...
    "types": ["node","element-plus/global"]
  }
}
```

配置完毕可以测试 element-plus 组件与图标的使用.

### src 别名的配置

在开发项目的时候文件与文件关系可能很复杂，因此我们需要给src文件夹配置一个别名！！！

`vite.config.js`：

```js
// vite.config.ts
import {defineConfig} from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'path'
export default defineConfig({
    plugins: [vue()],
    resolve: {
        alias: {
            "@": path.resolve("./src") // 相对路径别名配置，使用 @ 代替 src
        }
    }
})
```

`ts.config.json`配置：

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": "./", // 解析非相对模块的基地址，默认是当前目录
    "paths": { //路径映射，相对于baseUrl
      "@/*": ["src/*"] 
    }
  }
}
```

### 环境变量配置

项目开发过程中，至少会经历开发环境、测试环境和生产环境(即正式环境)三个阶段。不同阶段请求的状态(如接口地址等)不尽相同，若手动切换接口地址是相当繁琐

且易出错的。于是环境变量配置的需求就应运而生，我们只需做简单的配置，把环境状态切换的工作交给代码。

- **开发环境（development）** 顾名思义，开发使用的环境，每位开发人员在自己的dev分支上干活，开发到一定程度，同事会合并代码，进行联调。

- **测试环境（testing）** 测试同事干活的环境啦，一般会由测试同事自己来部署，然后在此环境进行测试

- **生产环境（production）** 生产环境是指正式提供对外服务的，一般会关掉错误报告，打开错误日志。(正式提供给客户使用的环境。)

注意:一般情况下，一个环境对应一台服务器,也有的公司开发与测试环境是一台服务器！！！

项目根目录分别添加 **开发、生产和测试环境**的文件!

`.env.development` 开发环境配置文件：

```shell
# 变量必须以 VITE_ 为前缀才能暴露给外部读取
NODE_ENV = 'development'
VITE_APP_TITLE = '硅谷甄选运营平台'
VITE_APP_BASE_API = '/dev-api'
```

> **`VITE_`开头的环境变量通过浏览器端的 `import.meta.env` 变量获取**
>
> - **或者通过 `vite.config.js` 文件的 `envPrefix` 字段改变为其他字符开头的环境变量**

`.env.production` 生产环境配置文件：

```shell
NODE_ENV = 'production'
VITE_APP_TITLE = '硅谷甄选运营平台'
VITE_APP_BASE_API = '/prod-api'
```

`.env.test` 测试环境配置文件：

```shell
# 变量必须以 VITE_ 为前缀才能暴露给外部读取
NODE_ENV = 'test'
VITE_APP_TITLE = '硅谷甄选运营平台'
VITE_APP_BASE_API = '/test-api'
```

#### package.json 命令配置

```json
"scripts": {
    "dev": "vite --open",
    "build:test": "vue-tsc && vite build --mode test",
    "build:pro": "vue-tsc && vite build --mode production",
    "preview": "vite preview"
  },
```

### 封装 Svg-Icon

在开发项目的时候经常会用到svg矢量图,而且我们使用SVG以后，页面上加载的不再是图片资源,
这对页面性能来说是个很大的提升，而且我们SVG文件比img要小的很多，放在项目中几乎不占用资源。

#### **安装SVG依赖插件**

```shell
yarn add vite-plugin-svg-icons -D
```

#### 在vite.config.ts中配置插件

```javascript
import { createSvgIconsPlugin } from 'vite-plugin-svg-icons'
import path from 'path'
export default () => {
  return {
    plugins: [
      createSvgIconsPlugin({
        iconDirs: [path.resolve(process.cwd(), 'src/assets/icons')],
        symbolId: 'icon-[dir]-[name]',
      }),
    ],
  }
}
```

- **`iconDirs`：`svg` 存储的目录为 `/src/assets/icons`**
- **`symbolId`： `<svg>` 的 `<use>` 标签中 `xlink` 属性引用的 `.svg` 文件模块 id**

#### main.ts 入口文件导入依赖

```typescript
import 'virtual:svg-icons-register'
```

#### svg封装为全局组件源码

因为项目很多模块需要使用图标,因此把它封装为全局组件！！！
在src/components目录下创建一个SvgIcon组件：代表如下

```vue
<template>
  <!-- 如果是外部链接的 svg 资源，则使用 div 包裹 -->
  <div
    v-if="isExternal"
    :style="externalIconStyle"
    class="svg-external-icon svg-icon"
    :class="className"
  ></div>
  <svg v-else class="svg-icon" :class="className" aria-hidden="true">
    <use :xlink:href="iconStyle" :fill="color" />
  </svg>
</template>

<script setup lang='ts'>
import { computed } from 'vue'
import { isExternal as external } from './validate'

const props: any = defineProps({
  // svg 文件名
  name: {
    type: String,
    default: '',
  },
  // class 类样式
  className: {
    type: String,
    default: '',
  },
  // 颜色
  color: {
    type: String,
    default: '',
  },
})

/**
 * 判断是否为外部链接的 svg 图标
 */
const isExternal: any = computed(() => external(props.name))

/**
 * 外部图标的样式
 */
const externalIconStyle: any = computed(() => {
  return {
    mask: `url(${props.icon}) no-repeat 50% 50%`, // mask: svg 图标的背景
    [`-webkit-mask`]: `url(${props.icon}) no-repeat 50% 50`,
  }
})

/**
 * 项目内部 svg 资源的样式
 * icon: svg 文件名
 * #icon-${icon}: 根据 id 来找到对应的 svg 图标
 */
const iconStyle: any = computed(() => `#icon-${props.name}`)
</script>

<style lang="scss" scoped>
.svg-icon {
  width: 1em;
  height: 1em;
  vertical-align: -0.15em;
  fill: currentColor; // fill 颜色填充：currentColor 根据 color 属性来指定
  overflow: hidden;
}

.svg-external-icon {
  background-color: currentColor;
  mask-size: cover; // 背景填充
  display: inline-block;
}
</style>
```

`./validate.ts`：

```typescript
// 判断是否是以 https|mailto|tel 开头的外部链接资源
export function isExternal(path: string): boolean {
  return /^(https?:|mailto:|tel:)/.test(path)
}
```

#### 全局导入多个组件

使用一个插件来实现：

```typescript
import SvgIcon from '@/components/SvgIcon/index.vue';
import type { App, Component } from 'vue' // 引入 App 和 Component 的类型声明

const components: { [name: string]: Component } = { SvgIcon } // 声明 components 变量中属性的类型为 Component

export default {
  install(app: App) {
    Object.keys(components).forEach((key: string) => {
      app.component(key, components[key])
    })
  }
}
```

`main.ts`：

```typescript
import globalComponents from '@/components'
const app = createApp(App)
app.use(globalComponents)
```

### 集成 Sass

####  normalize.css 清除默认样式

`normalize.css`：现代合理的 CSS 清除默认样式文件。

```shell
npm install --save normalize.css
```

`main.ts`：

```typescript
import 'normalize.css'
```

#### 配置全局变量

```javascript
export default defineConfig((config) => {
    css: {
      preprocessorOptions: {
        scss: {
          javascriptEnabled: true,
          additionalData: '@import "./src/styles/variable.scss";',
        },
      },
    },
  }
}
```

- **@import "./src/styles/variable.less";后面的;不要忘记，不然会报错!**

### mock 数据

#### 安装 vite-plugin-mock 插件

```shell
yarn add vite-plugin-mock@2.9.6 mockjs
```

在 vite.config.js 配置文件启用插件。

```js
import { viteMockServe } from 'vite-plugin-mock'
import vue from '@vitejs/plugin-vue'
export default ({ command })=> {
  return {
    plugins: [
      vue(),
      viteMockServe(),
    ],
  }
}
```

在根目录创建mock文件夹:去创建我们需要mock数据与接口！！！

#### 模拟数据文件

mock 数据文件一定要 `export` 一个数组，数组内的对象格式为：

> 同 axios 的参数一致：

```typescript
export default [
    {
        url: '',
        method: '',
        // body 请求体
        response: ({ body }) => {
            // 模拟响应体处理...
        }
    }
]
```

### **axios二次封装**

#### 安装  axios 

```shell
npm install --save axios
```

#### 代码

```typescript
/**
 * 封装axios方法
 * 非信封加密
 */
import axios from 'axios'
import { ElMessage, ElLoading } from 'element-plus'
import errorCode from '@/utils/errorCode'

type CancelArr = { url: string, method: string, fn: Function }
let cancelArr: CancelArr[] = []

// 请求节流
export function cancelAll() {
  cancelArr = cancelArr.filter(item => {
    item.fn()
    return false
  })
}

function saveFn(cancelArr: CancelArr[], config: any) {
  cancelArr = cancelArr.filter(item => {
    if (config.url === item.url && config.method === item.method) {
      item.fn()
      return false
    }
    return true
  })

  config.cancelToken = new axios.CancelToken(fn => {
    cancelArr.push({
      url: config.url,
      method: config.method,
      fn: fn
    })
  })
}

axios.defaults.headers['Content-Type'] = 'application/json;charset=utf-8'
let loadingInstance: any

// 创建axios实例
const service = axios.create({
  // axios中请求配置有baseURL选项，表示请求URL公共部分 扫码登录直接走正式
  baseURL:  import.meta.env.VITE_APP_BASE_API || '', //
  withCredentials: true,
  // 超时
  timeout: 1000000
})

// request拦截器
service.interceptors.request.use(
  config => {
    // console.log("请求拦截：", config);
    //  默认开启
    if (!(config as any).headers.hideLoading) {
      loadingInstance = ElLoading.service({
        lock: true,
        text: '加载中...',
        spinner: 'el-icon-loading',
        background: 'rgba(0, 0, 0, 0.5)'
      })
    }

    !config.data && (config.data = {})
    saveFn(cancelArr, config)
    console.log('入参 ~~~', config.data)

    return config
  },
  error => {
    console.log(error)
    Promise.reject(error)
  }
)

// 响应拦截器
service.interceptors.response.use(
  res => {
    if (loadingInstance) {
      loadingInstance.close()
    }
    console.log('出参~', res.data)

    // 未设置状态码则默认成功状态
    const code = res.data.code || 200
    // 获取错误信息
    const message = errorCode[code] || res.data.message || errorCode['default']
    if (code != '200') {
      ElMessage({
        message: message || '服务出错',
        type: 'error',
        showClose: true,
        duration: 3000
      })
    }
    return res.data
  },
  error => {
    console.log('error', error)
    if (loadingInstance) {
      loadingInstance.close()
    }
    let { message } = error
    if (message == 'Network Error') {
      message = '后端接口连接异常'
    } else if (message.includes('timeout')) {
      message = '系统接口请求超时'
    } else if (message.includes('Request failed with status code')) {
      message = '系统接口' + message.substr(message.length - 3) + '异常'
    }
    ElMessage({
      message: message,
      type: 'error',
      showClose: true,
      duration: 4000
    })
    return Promise.reject(error)
  }
)

export default service
```

注意：当使用 `vite-plugin-mock` 时，`axios` 不能配置 `baseUrl` 根路径，前者拦截不到，只拦截 axios 发起的异步请求对象中的 url 字段内容。

### `vite-env.d.ts` 文件

作用： **`vite-end.d.ts` 是 vite 项目的全局类型声明文件，常用于指定全局类型**，之所以把一些全局类型声明提取出来写在一个独立的文件里，是为了方便管理。在该文件中，通常需要声明一些第三方库的 `declare module` 的类型声明库。

```typescript
/// <reference types="vite/client" />
declare module 'element-plus/dist/locale/zh-cn.mjs' // 声明一个类型模块
```

`<reference types="vite/client" />` ：**它会在页面中创建一个 `<script type="module" src="/@vite/client"></script>` 标签，用于引用 vite 本地的类型声明文件，用于支持浏览器解析从而避免类型报错**。

