通用的ListAdapter适配器，主要思路：
1、通过数据来驱动显示，由数据对象来决定对应的View显示
2、界面显示采用二维数组的方式填充数据
3、Adapter接收继承自CellListDataBase的数据对象数组，其中每个继承CellListDataBase的对象，内部还有一个CellDataBase的对象数据数组
4、最小数据单元是CellDataBase，从此基类派生的实现类放到数组中，提供newGroup方法返回

实例代码演示了从1x1到5x1的五种风格的Cell界面，按照屏幕宽度，每个最小单元格都是正方形，如下图：
![](https://github.com/littleferry/CommonAdapter/blob/master/screenshot/Screenshot_2017-02-27-16-30-31.png)