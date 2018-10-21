# # 设计模式遵循的原则
* 开闭原则：对扩展开放，对修改关闭
* 里氏替换原则：只有当衍生类可以替换掉基类，软件单位的功能不受到影响时，基类才能真正被覆用。而衍生类也能够在基类的基础上增加新的行为
* 合成复用原则：尽量使用合成/聚合的方式，而不是使用继承。继承实际上破环了类的封装性，超类的方法可能会被子类修改。
# 工厂模式
## 简单工厂
![](https://images2018.cnblogs.com/blog/1045223/201807/1045223-20180706221940768-1613738646.png)
简单工厂模式当中，一个工厂负责生产所有的产品。如上图所示，无论是戴尔鼠标还是惠普鼠标，都在一家鼠标工厂中生产。工厂通过用户的需要生产不同的鼠标，即用户传入生产鼠标的参数，工厂返回生产出的鼠标实体。
`class Mouse{
    public void sayHi(){};
}
//鼠标扩展类
class DellMouse extends Mouse{
    @Override
    public void sayHi() {
        System.out.println("产品：戴尔鼠标");
    }
}
class HpMouse extends Mouse{
    @Override
    public void sayHi() {
        System.out.println("产品：惠普鼠标");
    }
}
//鼠标工厂
class MouseFactory{
    //生产鼠标的方法，所有的鼠标都通过该方法生成
    public static Mouse createMouse(int i) {
        switch (i) {
        case 0: return new DellMouse();
        case 1: return new HpMouse();
        default: return null;
        }
    }
}
public class NormFactory {
    public static void main(String[] args) {
        Mouse hpm = MouseFactory.createMouse(1);
        Mouse dellm = MouseFactory.createMouse(0);
        hpm.sayHi();
        dellm.sayHi();
    }
}
`
在简单的工厂模式下，所有的鼠标都在同一个工厂下生产，有一个统一的静态create方法，在使用工厂时，不需要对工厂进行实例化，只需要调用静态方法就可以得到对应的产品。这种方法的缺陷，如果要添加一类新的产品，就要修改工厂的create函数，这有悖于开闭原则。

# 工厂模式
![](https://images2018.cnblogs.com/blog/1045223/201807/1045223-20180706223415698-1757094594.png)
在这种模式下，不同品牌的产品由不同的工厂来生产，有一个统一的工厂接口，生产该产品的工厂都要实现该接口。
生产什么产品，不再由参数决定，而是在创建工厂时让工厂来决定。

`class Mouse{`
    `public void sayHi(){};`
`}`

`class DellMouse extends Mouse{`
    `@Override`
    `public void sayHi() {`
        `System.out.println("产品：戴尔鼠标");`
    `}`
`}`
`class HpMouse extends Mouse{`
    `@Override`
    `public void sayHi() {`
        `System.out.println("产品：惠普鼠标");`
    `}`
`}`
`//生产工厂接口`
`interface MouseFactory{`
    `public Mouse createMouse();`
`}`
`//不同的鼠标交由不同的工厂生产`
`class HpMouseFactory implements MouseFactory{`
    `@Override`
    `public Mouse createMouse() {`
        `return new HpMouse();`
    `}`
`}`
`class DellMouseFactory implements MouseFactory{`
    `@Override`
    `public Mouse createMouse() {`
        `return new DellMouse();`
    `}`
`}`
`public class NormFactory {`
    `public static void main(String[] args) {`
        `MouseFactory hpFact = new HpMouseFactory();`
        `MouseFactory dellFact = new DellMouseFactory();`
        `Mouse hpm = hpFact.createMouse();`
        `Mouse dellm = dellFact.createMouse();`
        `hpm.sayHi();`
        `dellm.sayHi();`
    `}`
`}`

这种模式下代码可扩展性大大提高，当需要添加一种商品时，只需要添加生产该商品的工厂，并让其实现生产工厂接口即可。但在该模式下，商品的生产变得更为复杂，我们要得到一件商品，必须先得到一座生产该商品的工厂，再调用该工厂的生产方法才能得到该商品。


