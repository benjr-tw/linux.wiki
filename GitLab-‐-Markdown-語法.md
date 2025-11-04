GitLab 的 Readme.md 或是 wiki 是使用 Markdown 語法來編輯,下面來看一下常用的語法, 參考文章 https://gitlab.com/GammaRayStudio/DevDoc/-/blob/master/Markdown/002.markdown-tutor.md

<h3><strong>HTML - H1 ~ H6</strong></h3>

使用 # (H1) , ## (H2) ... 依此類推

```bash
# H1
## H2
###### H6
```

顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown001.png?raw=true)

<h3><strong>HTML - em & strong</strong></h3>
<ul>
	<li>em 會使用斜體字來顯示
</li>
	<li>strong 會使用粗體字來顯示</li>
</ul>

```bash
*single asterisks*

_single underscores_

**double asterisks**

__double underscores__
```

同 HTML 的

```bash
<em>single asterisks</em>

<em>single underscores</em>

<strong>double asterisks</strong>

<strong>double underscores</strong>
```

顯示結果
<em>single asterisks</em>

<em>single underscores</em>

<strong>double asterisks</strong>

<strong>double underscores</strong>

<h3><strong>Lists</strong></h3>
有序清單使用數字+句點(.) , 無序清單直接使用星號(*),加號(+)或是減號(-)

```bash
1. First ordered list item
2. Another item
   - Unordered sub-list.
1. Actual numbers don't matter, just that it's a number
   1. Ordered sub-list
   1. Next ordered sub-list item
4. And another item.
```

顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown002.png?raw=true)

<h3><strong>Task lists</strong></h3>
使用 + 符號 (階層最多兩層).

```bash
+ [X] To-Do1
  + [X] Detail 1-1
  + [X] Detail 1-2
  + [ ] Detail 1-3
+ [ ] To-Do2
+ [ ] To-Do3
```

顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown003.png?raw=true)

<h3><strong>分隔線</strong></h3>
使用 3 個 - 符號 來表示分隔線.

```bash
---
```

<h3><strong>區塊與程式碼</strong></h3>

```bash
```
Text - 文字說明
```

```java
// Java Code 
System.out.println("Hello Word");
```

```diff
+ System.out.println("Hello Word");
- System.out.println("Hello Word");
```
```
顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown004.png?raw=true)

<h3><strong>HyperLink</strong></h3>

```bash
<https://gitlab.com/GammaRayStudio>
```
或
```bash
[Link Text](Link Page)
```
顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown005.png?raw=true)

<h3><strong>Diagrams and flowcharts</strong></h3>

```bash
```mermaid
graph TD;
  A-->B;
  A-->C;
  B-->D;
  C-->D;
```
```

顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown006.png?raw=true)

更多關於 mermaid 請參考 - https://mermaid.js.org/intro/ 或是可以線上編輯 - https://mermaid.live/edit#

<h3><strong>Table</strong></h3>

```bash
| Markdown             | Simple               | Table           |
| :------------------- | :------------------- |:--------------- |
| left-aligned column  | column               | column          |
| $100                 | $100                 | $100            |
| $10                  | $10                  | $10             |
| $1                   | $1                   | $1              |
```
顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown007.png?raw=true)

<h3><strong>image or video</strong></h3>
上傳後的相片與影片尺寸可以透過 {width 與 height} 來設定.

```bash
![alt text](img/markdown_logo.png "Title Text"){width=100 height=100px}
![alt text](img/markdown_logo.png "Title Text"){width=75%}
```

<h3><strong>綜合使用</strong></h3>

```bash
1. Fruit
   * Apple
   * Orange

    ```
    test
    ```

   * Banana
2. Dairy
    * Milk
    * Cheese
```

顯示結果

![alt](https://github.com/benjr-tw/linux/blob/main/markdown_mix.png?raw=true)
