上几篇给大家讲了ValueAnimator，但ValueAnimator有个缺点，就是只能对数值对动画计算。我们要想对哪个控件操作，需要监听动画过程，在监听中对控件操作。这样使用起来相比补间动画而言就相对比较麻烦。 
为了能让动画直接与对应控件相关联，以使我们从监听动画过程中解放出来，谷歌的开发人员在ValueAnimator的基础上，又派生了一个类ObjectAnimator; 
由于ObjectAnimator是派生自ValueAnimator的，所以ValueAnimator中所能使用的方法，在ObjectAnimator中都可以正常使用。 
但ObjectAnimator也重写了几个方法，比如ofInt(),ofFloat()等。我们先看看利用ObjectAnimator重写的ofFloat方法如何实现一个动画：（改变透明度）

        ObjectAnimator objectAnimator3 = ObjectAnimator.ofFloat(anim_text,"alpha",0,1);
        objectAnimator.setDuration(200);
        objectAnimator.start();

上面就是改变anim_text空间透明度的动画（透明度从0到1）

        public static ObjectAnimator ofFloat(Object target, String propertyName, float... values)

* 第一个参数用于指定这个动画要操作的是哪个控件
* 第二个参数用于指定这个动画要操作这个控件的哪个属性
* 第三个参数是可变长参数，这个就跟ValueAnimator中的可变长参数的意义一样了，就是指这个属性值是从哪变到哪。像我们上面的代码中指定的就是将anim_text的alpha属性从0变到1

###setter函数
我们再看构造改变rotation值的ObjectAnimator的方法

       ObjectAnimator animator = ObjectAnimator.ofFloat(tv,"rotation",0,180,0);  

TextView控件有rotation这个属性吗？没有，不光TextView没有，连它的父类View中也没有这个属性。那它是怎么来改变这个值的呢？其实，ObjectAnimator做动画，并不是根据控件xml中的属性来改变的，而是通过指定属性所对应的set方法来改变的。比如，我们上面指定的改变rotation的属性值，ObjectAnimator在做动画时就会到指定控件（TextView）中去找对应的setRotation()方法来改变控件中对应的值。同样的道理，当我们在最开始的示例代码中，指定改变”alpha”属性值的时候，ObjectAnimator也会到TextView中去找对应的setAlpha()方法。那TextView中都有这些方法吗，有的，这些方法都是从View中继承过来的，在View中有关动画，总共有下面几组set方法：

        //1、透明度：alpha  
        public void setAlpha(float alpha)

        //2、旋转度数：rotation、rotationX、rotationY  
        public void setRotation(float rotation)
        public void setRotationX(float rotationX)
        public void setRotationY(float rotationY)

        //3、平移：translationX、translationY  
        public void setTranslationX(float translationX)
        public void setTranslationY(float translationY)

        //缩放：scaleX、scaleY  
        public void setScaleX(float scaleX)
        public void setScaleY(float scaleY)

可以看到在View中已经实现了有关alpha,rotaion,translate,scale相关的set方法。所以我们在构造ObjectAnimator时可以直接使用。 
在开始逐个看这些函数的使用方法前，我们先做一个总结： 
1. 要使用ObjectAnimator来构造对画，要操作的控件中，必须存在对应的属性的set方法 
2. setter 方法的命名必须以骆驼拼写法命名，即set后每个单词首字母大写，其余字母小写，即类似于setPropertyName所对应的属性为propertyName 

根据上面的流程，这里有几个注意事项： 
(1)、拼接set函数的方法：上面我们也说了是首先是强制将属性的第一个字母大写，然后与set拼接，就是对应的set函数的名字。注意，只是强制将属性的第一个字母大写，后面的部分是保持不变的。反过来，如果我们的函数名命名为setScalePointX(float ),那我们在写属性时可以写成”scalePointX”或者写成“ScalePointX”都是可以的，即第一个字母大小写可以随意，但后面的部分必须与set方法后的大小写保持一致。 
(2)、如何确定函数的参数类型：上面我们知道了如何找到对应的函数名，那对应的参数方法的参数类型如何确定呢？我们在讲ValueAnimator的时候说过，动画过程中产生的数字值与构造时传入的值类型是一样的。由于ObjectAnimator与ValueAnimator在插值器和Evaluator这两步是完全一样的，而当前动画数值的产生是在Evaluator这一步产生的，所以ObjectAnimator的动画中产生的数值类型也是与构造时的类型一样的

### 自定义ObjectAnimator属性

我们在开始之前再来捋一下ObjectAnimator的动画设置流程:ObjectAnimator需要指定操作的控件对象，在开始动画时，到控件类中去寻找设置属性所对应的set函数，然后把动画中间值做为参数传给这个set函数并执行它。 
所以，我们说了，控件类中必须所要设置属性所要对应的set函数。所以为了自由控制控件的实现，我们这里自定义一个控件。大家知道在这个自定义控件中，肯定存在一个set函数与我们自定义的属性相对应

        public class MyPointView extends View {
            private Point mPoint = new Point(100);

            public MyPointView(Context context, AttributeSet attrs) {
                super(context, attrs);
            }

            @Override
            protected void onDraw(Canvas canvas) {
                if (mPoint != null){
                    Paint paint = new Paint();
                    paint.setAntiAlias(true);
                    paint.setColor(Color.RED);
                    paint.setStyle(Paint.Style.FILL);
                    canvas.drawCircle(300,300,mPoint.getRadius(),paint);
                }
                super.onDraw(canvas);
            }

            void setPointRadius(int radius){
                mPoint.setRadius(radius);
                invalidate();
            }

        }

这就是我们自定义的控件，操做如下

        ObjectAnimator objectAnimator = ObjectAnimator.ofFloat(MyPointView,"pointRadius",0,100);
        objectAnimator.setDuration(200);
        objectAnimator.start();

### PropertyValuesHolder和AnimatorSet

如果我们想对同一个空间的多个属性同时进行动画，那么我们可以用PropertyValuesHolder或AnimatorSet
由于ValueAnimator和ObjectAnimator都具有ofPropertyValuesHolder（）函数，使用方法也差不多，相比而言，ValueAnimator的使用机会不多，这里我们就只讲ObjectAnimator中ofPropertyValuesHolder（）的用法。相信大家懂了这篇以后，再去看ValueAnimator的ofPropertyValuesHolder（），也应该是会用的。PropertyValuesHolder这个类的意义就是，它其中保存了动画过程中所需要操作的属性和对应的值。我们通过ofFloat(Object target, String propertyName, float… values)构造的动画，ofFloat()的内部实现其实就是将传进来的参数封装成PropertyValuesHolder实例来保存动画状态。在封装成PropertyValuesHolder实例以后，后期的各种操作也是以PropertyValuesHolder为主的。 
说到这里，大家就知道这个PropertyValuesHolder是有多有用了吧，上面我们也说了，ObjectAnimator给我们提供了一个口子，让我们自己构造PropertyValuesHolder来构造动画。

        PropertyValuesHolder p1 = PropertyValuesHolder.ofInt("BackgroundColor", 0xffffffff,0x0000ff, 0xff000000);
        p1.setEvaluator(new ArgbEvaluator());
        PropertyValuesHolder p2 = PropertyValuesHolder.ofFloat("rotation", 0, 60, 0, -60, 0, 60, 0, -60, 0);
        
        ObjectAnimator objectAnimator = ObjectAnimator.ofPropertyValuesHolder(anim_text,p1,p2);
        objectAnimator.setDuration(2000);
        objectAnimator.start();

这是PropertyValuesHolder的用法

        ObjectAnimator objectAnimator1 = ObjectAnimator.ofInt(anim_text,"BackgroundColor",0xffffffff,0x0000ff, 0xff000000);
        objectAnimator1.setEvaluator(new ArgbEvaluator());

        ObjectAnimator objectAnimator2 = ObjectAnimator.ofFloat(anim_text,"rotation",0, 60, 0, -60, 0, 60, 0, -60, 0);
        AnimatorSet animatorSet = new AnimatorSet();
        animatorSet.playTogether(objectAnimator1, objectAnimator2);
        animatorSet.setDuration(2000);
        animatorSet.start();

这是AnimatorSet的用法

