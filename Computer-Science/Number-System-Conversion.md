# 进制转换


> 进制转换思路的代码实现

用代码阐述进制转换的最基本思路，目前不包括有小数位和负数。

### 十进制和二进制、八进制、十六进制的互相转换

#### 十进制转二进制、八进制、十六进制

> 被除求余一直到0，被除的次数是`位`的位置，每次的余数是`位`上的数

```javascript
function transferFromTen(str, base) {
  base = Number(base) || 2;
  let result = [];

  while (str > 0) {
    result.push(str % base);
    str = Math.floor(str / base);
  }

  if (base === 16) {
    result = result.map(function(item) {
      switch (item) {
        case 10:
          return "A";
        case 11:
          return "B";
        case 12:
          return "C";
        case 13:
          return "D";
        case 14:
          return "E";
        case 15:
          return "F";
        default:
          return item;
      }
    });
  }

  return result.reverse().join("");
}


```



#### 二进制、八进制、十六进制转十进制

> 相乘累加，是十进制转换过来的逆过程

```javascript
function transferToTen(str, origin) {
  origin = Number(origin) || 2;
  let result = str.split("");
  if (origin === 16) {
    result = result.map(function(item) {
      switch (item) {
        case "A":
          return 10;
        case "B":
          return 11;
        case "C":
          return 12;
        case "D":
          return 13;
        case "E":
          return 14;
        case "F":
          return 15;
        default:
          return item;
      }
    });
  }

  return result
    .reverse()
    .reduce(function(acculator, currentValue, currentIndex) {
      return acculator + currentValue * Math.pow(origin, currentIndex);
    }, 0);
}
```


### 二进制和八进制、十六进制的互相转换

#### 二进制转八进制、十六进制

> 因为2的三次方是8，所以每三位变一位。同理十六进制

```javascript
const twoToEight = {
  "000": "0",
  "001": "1",
  "010": "2",
  "011": "3",
  "100": "4",
  "101": "5",
  "110": "6",
  "111": "7"
};

const twoToSixteen = {
  "0000": "0",
  "0001": "1",
  "0010": "2",
  "0011": "3",
  "0100": "4",
  "0101": "5",
  "0110": "6",
  "0111": "7",
  "1000": "8",
  "1001": "9",
  "1010": "A",
  "1011": "B",
  "1100": "C",
  "1101": "D",
  "1110": "E",
  "1111": "F"
};

function transferFromTwo(str, base) {
  base = Number(base) || 8;
  let i = 3;
  if (base === 16) {
    i = 4;
  }

  // 先补足开头的零  
  let finalStr =
    "0".repeat(str.length % i === 0 ? 0 : i - (str.length % i)) + "" + str;


  return finalStr
    .split("")
    .map(function(item, index) {
      return index % i === 0
        ? (i === 3 ? twoToEight : twoToSixteen)[
            finalStr.slice(index, index + i)
          ]
        : "";
    })
    .join("");
}
```



#### 八进制、十六进制转二进制

```javascript

const eightToTwo = {
  "0": "000",
  "1": "001",
  "2": "010",
  "3": "011",
  "4": "100",
  "5": "101",
  "6": "110",
  "7": "111"
};

const sixteenToTwo = {
  "0": "0000",
  "1": "0001",
  "2": "0010",
  "3": "0011",
  "4": "0100",
  "5": "0101",
  "6": "0110",
  "7": "0111",
  "8": "1000",
  "9": "1001",
  A: "1010",
  B: "1011",
  C: "1100",
  D: "1101",
  E: "1110",
  F: "1111"
};

function transferToTwo(str, origin) {
  origin = Number(origin) || 8;
  let i = 3;
  if (origin === 16) {
    i = 4;
  }

  return str
    .split("")
    .map(function(item) {
      return (i === 3 ? eightToTwo : sixteenToTwo)[item];
    })
    .join("")
    // 去除开头多余的补零位
    .replace(/^0+/, "");
}
```


### 参考链接

- [Number conversion](https://coderstoolbox.net/number/)
- [Conversion from one number system to another](http://www.me.umn.edu/courses/me4231/references/numbers.html)
- [二、八、十、十六进制转换（图解篇）](https://www.cnblogs.com/gaizai/p/4233780.html#_labelConvert34)