Welcome to the - wiki!
网页动画制作
1、The Art of UI Animations: http://markgeyer.com/pres/the-art-of-ui-animations/#/
2、给设计师的网页动画设计基础指南：http://www.woshipm.com/ucd/286148.html

3、网页设计工具：Balsamiq

4、http://www.w3cfuns.com/

http://sz.web.zelininfo.com/Home/Propage/index/promote/13741.html?_plat=BAIDU&_src=JJ&kc=Web#6d

前端学习书籍大全：http://www.w3cfuns.com/notes/21292/efb60ad31f5ff3ff163e6a6765dd22a6

java题目有答案：http://wenku.baidu.com/view/8c4edf15866fb84ae45c8d3b.html

1、通用知识(20%)：
1级考点：数据结构、操作系统、编译原理、数据库的基础知识
2、3级考点：数据结构、操作系统、编译原理、数据库、网络编程、UML、设计模式、DFx知识，2、3级在深度也有区分。
2、语言知识:C/C++、JAVA(30%):
C/C++语言：
除语言基础知识外，重点考核在产品中常用的，但是容易犯错的知识点：内存管理、指针管理（含智能指针）、多线程、STL容器、数组、参数传递、异常体系、编译链接、字节对齐、安全编程。
Java语言：
除语言基础知识外，重点考核在产品中常用的，但是容易犯错的知识点：集合体系、异常体系、并发管理（含Java 1.5及之后引入的线程库）、字符串处理、文件处理、序列化、排序、安全编程。


问题描述：
请您写一个foo函数,读入一行字符串，判断该字符串是否为回文串（即从左向右拼写与从 右向左拼写是一样的），是则输出Y，不是则输出N。
例如，输入：”abcdcba” 应输出：”Y”。

程序原型：
C/C++	void foo (const char *input, char* output);

Java	public class Exam {
public static String foo (String input)
{ … }
}

输入：
input参数：输入字符串，仅包含ASCII字符，有可能为NULL或空串（长度为0）。
 
输出：
字符串是否是回文串的判断结果，包括”Y”、”N”和空串。
C/C++输出结果到output参数（假定output不为空，且分配了足够存放正确结果的空间。请注意添加结尾0）；
Java输出结果为函数返回值。
若输入为NULL或空串（长度为0），则应输出一个长度为0的空串。

举例：
	输入	输出	说明
””	””	输入空串，输出也应为空串
”aba”	”Y”	是回文串，输出”Y”
”hello”	”N”	不是回文串，输出”N”


