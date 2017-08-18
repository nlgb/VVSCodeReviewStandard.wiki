Welcome to the VVSCodeReviewStandard wiki!
review规范

review规范

# 声明

根据规范的约束力度，我们把规范分为了三个等级，分别是【强制】、【推荐】、【建议】。
- 【强制】：必须遵守。是不得不遵守的约定，违反本规约极有可能引起严重后果。
- 【推荐】：尽量遵守。长期遵守这样的约定，有助于维护系统的稳定和提高合作效率。
- 【建议】：建议遵守。长期遵守这样的约定，有助于团队沟通与合作，有助于养成良好的开发习惯。

根据规范的侧重点，我们将规范分为两个方面。分别是**技术规范**和**业务规范**。
- **技术规范**:具有普遍适用性，不受业务特点和项目类型的约束，适用于当前项目，也适用于其他项目。
- **业务规范**:不具有普遍使用性，依赖于业务类型。

## 技术规范

【强制】不要在子类覆写控制器对外提供的属性（尤其是只读属性和参与声明周期的属性）。比如在子类控制器中声明isViewLoaded或viewLoaded属性，否则可能引起控制器初始化不完整或出现一些奇怪的问题。

【强制】存在分支语句时，务必检查if...else...此类分支语句是否形成闭环。要求if...else...要覆盖掉所有的业务逻辑，避免造成业务逻辑的缺失。

【强制】如果不是有特殊需要，请始终使用copy修饰NSString类型、集合类型、block类型。当然，ARC下，使用strong修饰block也可以。

【强制】如果不是有特殊需要，请不要使用copy修饰自定义类型的对象。如果必须使用copy，请慎重。

【强制】如果不是有特殊需要，请始终使用weak修饰delegate属性。

【强制】在property的getter/setter中，不能再次显示或者隐式的调用同一个属性的getter/setter，会导致死循环。在懒加载属性的时候也需要注意。

```
// 反例
- (void)setName:(NSString *)name {
        ...
        self.name = name; //死循环！
}
 

// 正例
- (void)setName:(NSString *)name {
        ...
        _name = name; 
}
```

【强制】对象或者函数作为函数的参数传递的时候，不要轻易在函数内部改变这个参数的值或者改变这个参数内部的一些细节。

【强制】数组、字典等集合类型对象作为函数参数传递的时候，建议先进行copy操作。尤其是可变类型。

【强制】除了NSString、NSArray、NSDictionary这些系统提供的类之外，其他类（包括自定义类）除了必须使用copy的情况，一律使用strong进行修饰。特别是自定义类，慎重使用copy。

【强制】if条件判断语句后面必须要加大括号{}。不然随着业务的发展和代码迭代，极有可能引起逻辑问题。
```
// 反例
if(!someBool) return;

if(!someBool) 
    return;

// 正例
if(!someBool) {
    return;
}
```

【强制】switch语句里面的每个case都需要强制break。最好不要出现fall-through。除非因为代码逻辑需要，故意而为之。

【强制】不要在构造函数和析构函数中调用self。当存在继承的时候，有可能引起crash。

说明：当存在继承且子类覆写了父类的set方法时，在构造方法中调用属性的set方法，有可能引发崩溃。因为此时self还没有返回（即self还没有完全初始化好），但却已经调用了self的set方法。这样是不合逻辑的。

dealloc和init方法相反，会先dealloc self，然后 dealloc super，如果父类的dealloc中调用了set方法。但此时子类的dealloc已经调用完了，有可能引发错误。

```
// 反例
- (instancetype)init {
    if (self = [super init]) {
        self.name = @"someName";
    }
    return self;
}

// 正例
- (instancetype)init {
    if (self = [super init]) {
        _name = @"someName";
    }
    return self;
}

```

【强制】使用switch...case...语句的时候，不要丢掉default:。除非switch的case是枚举值。

【强制】不要忘记在dealloc方法中移除通知。

```
// 正例
- (void)dealloc{
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}
```

【强制】使用 performSelector:withObject:afterDelay:和 cancelPreviousPerformRequestsWithTarget 组合的时候要小心。
afterDelay会增加receiver的引用计数，cancel则会对应减一。如果在receiver的引用计数只剩下1 （仅为delay）时，调用cancel之后会立即销毁receiver，后续再调用receiver的方法就会crash。推荐解决方案如下:

```
// 推荐解决方案
  __weak typeof(self) weakSelf = self;
  [NSObject cancelPreviousPerformRequestsWithTarget:self];
  if (!weakSelf)
  {
      //NSLog(@"self被销毁");
      return;
  }

  [self doOther];
```

【强制】iOS中有designated initializer（指定初始化方法）和secondary initializer（次要初始化方法）。一个类只能包含一个制定初始化方法，其他初始化方法（次要初始化方法）内部都应该调用这个指定初始化方法。

【强制】若子类的指定初始化方法与超类的指定初始化方法不同，则子类不但要实现本类的指定初始化方法，还应该覆写超类的指定初始化方法。

【强制】子类的指定初始化方法应该调用超类的同名指定初始化方法。

【强制】多于3个逻辑表达式必须用参数分割成多个有意义的bool变量。

【强制】 如非必要，不使用多线程。多线程增加了程序复杂性，不容易驾驭。

【强制】 如非必要，不使用延时函数，遇到必须使用的时候，可积极思考，更改实现方案解决。延时函数能很容易解决代码执行顺序类问题。但它不是强制顺序执行。当遇到强制顺序执行某些逻辑时，可考虑使用其他方案。

【强制】 block内，捕获外部对象时，尽量使用weak。

【强制】 用尽量简单直接的逻辑，不写奇怪／勉强的代码。如遇必须这样做时，可考虑重构代码。

```
//反例 后续补充
//1. 多处同样的逻辑及需求，却有不同的写法。
//2. 可以集中在一个位置处理变化的代码，却在多处地方处理。
//3. 写了一个什么也不做的分支／block。
//4. ...
```

【强制】 遵循系统API常用使用方式，不做大范围更改（生命周期／初始化方式等）。

【强制】 慎用懒加载，它带来方便／效率的同时，也带来了隐患：可能在不想初始化某些属性时初始化了某些对象；可能给已经释放的属性再次误初始化。而这些隐患从功能角度来讲可能是看不出来的。

【推荐】 函数内嵌套不能太深，推荐一个函数嵌套的大括号不超过三层。

【推荐】对于一些复杂的逻辑，推荐使用枚举来解决各种情况。

【推荐】注意masory和frame混用的生命周期。

【推荐】能用week的对象尽量用week比如UIView和Timer等.

【推荐】成员函数／构造函数 参数过多时，可以考虑将过多的参数用一个容器封装起来。

【推荐】对于服务器返回的数据，尽量做到积极判空，避免因为错误数据造成前端崩溃或者出现显示问题。

## 业务规范
