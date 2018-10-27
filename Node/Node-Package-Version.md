# Node包版本号的语义化管理


### 语义化的版本控制
node包的版本号的格式X.Y.Z，版本好的格式遵循`semver 2.0`规范，其中X为主版本号，只有更新了不向下兼容的API时进行修改主版本号，Y为次版本号，当模块增加了向下兼容的功能时进行修改，Z为修订版本号，当模块进行了向下兼容的bug修改后进行修改。

### 常用符号举例
|符号|含义|例子1|例子2|
|--|--|--|--|
|^|限定模块的主要版本|^1.5.1: `1.5.1<=  x <2.0.0`|^0.5.1: `0.5.1` <= x <0.6.0`|
|~|限定模块的次要版本|~1.5.1: `1.5.1<=  x <1.6.0`|~0.5.1: `0.5.1` <= x <0.6.0`|
|x, *|通配符| | |


### 参考链接
- [How to use Semantic Versioning](https://docs.npmjs.com/getting-started/semantic-versioning)
- [npm semver calculator](https://semver.npmjs.com/)