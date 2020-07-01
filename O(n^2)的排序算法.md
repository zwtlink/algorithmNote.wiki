## O(n^2)的排序算法  
### 1.学习原因/算法价值  
1）基础，简单的方法可以深化我们对于问题的理解，也可以为之后进一步细化算法有帮助  
2）编码简单、易于实现，在一些简单场景是首选，比如使用汇编语言编码时  
3）一些特殊情况下，简单的排序算法更有效  
4）简答排序算法的思想可能衍生出复杂算法  
5）作为子过程，改进复杂程序

### 2.选择排序  
##### 基本逻辑
1）找出第一位的数据所在位置  
2）交换第一位的数据与现在处于第一位的数据的位置  
3）重复上述流程，分别找第二、第三位的数据  

##### 代码示例
``` C++
#include <iostream>
using namespace std;


void selectionSort(int arr[], int n) {

    for (int i = 0; i < n; i++) {

        //寻找[i,n)范围内的最小值
        int minIndex = i;
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIndex])
                minIndex = j;
        }
        swap(arr[i], arr[minIndex]);
    }
}

int main(){
    int a[10] = { 0,3,2,4,1,6,8,5,7,9 };
    selectionSort(a, 10);
    for (int i = 0; i < 10; i++) {
        cout << a[i] << " ";
    }
}
```

在实现基本功能的基础上，我们追求让算法可以处理更多类型的数据  
其中，我们通过运算符的重载支撑了这一点

``` C++
#ifndef INC_02_SELECTION_SORT_USING_TEMPLATE_STUDENT_H
#define INC_02_SELECTION_SORT_USING_TEMPLATE_STUDENT_H

#include <iostream>
#include <string>

using namespace std;


struct Student{

    string name;
    int score;

    // 重载小于运算法,定义Student之间的比较方式
    // 如果分数相等，则按照名字的字母序排序
    // 如果分数不等，则分数高的靠前
    bool operator<(const Student& otherStudent){
        return score != otherStudent.score ?
               score > otherStudent.score : name < otherStudent.name;
    }

    // 重载<<符号, 定义Student实例的打印输出方式
    // * 很多同学看到这里的C++语法, 头就大了, 甚至还有同学表示要重新学习C++语言
    // * 对于这个课程, 大可不必。C++语言并不是这个课程的重点,
    // * 大家也完全可以使用自己的方式书写代码, 最终只要能够打印出结果就好了, 比如设置一个成员函数, 叫做show()...
    // * 推荐大家阅读我在问答区向大家分享的一个学习心得: 【学习心得分享】请大家抓大放小，不要纠结于C++语言的语法细节
    // * 链接: http://coding.imooc.com/learn/questiondetail/4100.html
    friend ostream& operator<<(ostream &os, const Student &student){

        os<<"Student: "<<student.name<<" "<<student.score<<endl;
        return os;
    }
};

#endif //INC_02_SELECTION_SORT_USING_TEMPLATE_STUDENT_H
```

```C++
#include <iostream>
#include "Student.h"

using namespace std;

template<typename T>
void selectionSort(T arr[], int n) {

    for (int i = 0; i < n; i++) {

        int minIndex = i;
        for (int j = i + 1; j < n; j++)
            if (arr[j] < arr[minIndex])
                minIndex = j;

        swap(arr[i], arr[minIndex]);
    }
}

int main() {

    // 测试模板函数，传入整型数组
    int a[10] = { 10,9,8,7,6,5,4,3,2,1 };
    selectionSort(a, 10);
    for (int i = 0; i < 10; i++)
        cout << a[i] << " ";
    cout << endl;

    // 测试模板函数，传入浮点数数组
    float b[4] = { 4.4,3.3,2.2,1.1 };
    selectionSort(b, 4);
    for (int i = 0; i < 4; i++)
        cout << b[i] << " ";
    cout << endl;

    // 测试模板函数，传入字符串数组
    string c[4] = { "D","C","B","A" };
    selectionSort(c, 4);
    for (int i = 0; i < 4; i++)
        cout << c[i] << " ";
    cout << endl;

    // 测试模板函数，传入自定义结构体Student数组
    Student d[4] = { {"D",90} , {"C",100} , {"B",95} , {"A",95} };
    selectionSort(d, 4);
    for (int i = 0; i < 4; i++)
        cout << d[i];
    cout << endl;

    return 0;
}
```