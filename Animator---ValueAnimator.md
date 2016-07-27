关于视图动画和属性动画我在这一篇中已经有所讲解 [属性动画和视图动画](https://github.com/syg13579/Android_blog/wiki/Animation--%EF%BC%8D--View-Animation)
        属性动画的基是：Animator ，它的主要的两个类是：ValueAnimator和ObjectAnimator，今天主要讲 ValueAnimator
        This class provides a simple timing engine for running animations
        * which calculate animated values and set them on target objects.这个官方注释 ，再参考名字 ，我就大致就知道这是一个关于数值的动画，没有涉及到具体的控件 ，在一段时间范围内值的动态变化。同样我们也可以设置插值器（Interpolator）[Interpolator](https://github.com/syg13579/Android_blog/wiki/Animation-%EF%BC%8D-View-Animation-:Interpolator)

### ValueAnimator的用法

        /*
        * ValueAnimator只负责对指定的数字区间进行动画运算
        * 我们需要对运算过程进行监听，然后自己对控件做动画操作
        * */

        //新建一个实体
        //有三种方法 ofInt  ofFloat  ofObject 分别是int , float  , object值的动画操作
        ValueAnimator valueAnimator1 = ValueAnimator.ofInt(0,200);
        //valueAnimator = ValueAnimator.ofFloat(0,200);
        //valueAnimator = ValueAnimator.ofObject()
        valueAnimator1.setDuration(2000);   //设置时长
        valueAnimator1.setInterpolator(new LinearInterpolator()); //设置插值器 默认的就是 LinearInterpolator 可以设置不同的插值器
        valueAnimator1.start();  //开始

        //一些常用函数
        //valueAnimator.cancel();    取消动画
        //valueAnimator.setEvaluator();  设置取值器
        //valueAnimator.setRepeatCount();    设置重复次数
        //valueAnimator.setRepeatMode();  这是重复模式


        //设置监听器
        valueAnimator1.addUpdateListener(new ValueAnimator.AnimatorUpdateListener() {
            @Override
            public void onAnimationUpdate(ValueAnimator animation) {
                int currentValue = (Integer) animation.getAnimatedValue(); //获取当前的值 因为我们是ofInt ,所以可以强制转为int
                Log.e(TAG,"currentValue : "+currentValue);//可以根据拿到的值进行动画展示 如下：
                anim_text.layout(currentValue,currentValue,currentValue+anim_text.getWidth(),currentValue+anim_text.getHeight()); //移动anim_text
            }
        });

        //设置监听器
        valueAnimator1.addListener(new Animator.AnimatorListener() {
            @Override
            public void onAnimationStart(Animator animation) {
                //动画开始
            }

            @Override
            public void onAnimationEnd(Animator animation) {
                //动画结束
            }

            @Override
            public void onAnimationCancel(Animator animation) {
                //动画取消
            }

            @Override
            public void onAnimationRepeat(Animator animation) {
                //重复动画
            }
        });


        ValueAnimator valueAnimator2 = ValueAnimator.ofFloat(0,200);
        valueAnimator2.setDuration(2000);   //设置时长
        valueAnimator2.setInterpolator(new LinearInterpolator()); //设置插值器 默认的就是 LinearInterpolator 可以设置不同的插值器
        valueAnimator2.start();  //开始


### ValueAnimator关于插值器的用法（Interpolator）

        valueAnimator2.setInterpolator(new LinearInterpolator());


这里再讲一下什么是插值器。我们知道，我们通过ofInt(0,400)定义了动画的区间值是0到400；然后通过添加AnimatorUpdateListener来监听动画的实时变化。那么问题来了，0-400的值是怎么变化的呢？像我们骑自行车，还有的快有的慢呢；这个值是匀速变化的吗？如果是，那我如果想让它先加速再减速的变化该怎么办？ 
这就是插值器的作用！插值器就是用来控制动画区间的值被如何计算出来的。比如LinearInterpolator插值器就是匀速返回区间点的值；而DecelerateInterpolator则表示开始变化快，后期变化慢；其它都类似，下面我们就看看ValueAnimator中插值器的应用方法，然后通过自定义一个插值器来看看插值器到底是什么。

我们看一下LinearInterpolator

        public class LinearInterpolator extends BaseInterpolator implements NativeInterpolatorFactory {

            public LinearInterpolator() {
            }

            public LinearInterpolator(Context context, AttributeSet attrs) {
            }

            public float getInterpolation(float input) {
                return input;
            }

            /** @hide */
            @Override
            public long createNativeInterpolator() {
                return NativeInterpolatorFactoryHelper.createLinearInterpolator();
            }
        }

里面就有一个getInterpolation（float input）方法
参数input:input参数是一个float类型，它取值范围是0到1，表示当前动画的进度，取0时表示动画刚开始，取1时表示动画结束，取0.5时表示动画中间的位置，其它类推。 其实就是时间进度。。。从开始到结束（0到1）
返回值：表示当前实际想要显示的进度。取值可以超过1也可以小于0，超过1表示已经超过目标值，小于0表示小于开始位置。 
我们知道，在我们添加了AnimatorUpdateListener的监听以后，通过在监听函数中调用 animation.getAnimatedValue()就可以得到当前的值； 
那当前的值是怎么来的呢？见下面的计算公式：（目前这么理解，后面会细讲真实情况） 
当前的值 = 100 + （400 - 100）* 显示进度 
其中100和400就是我们设置的ofInt(100,400)中的值，这个公式应该是比较容易理解的，就相当于我们做一个应用题： 
小明从100的位置开始出发向400的位置开始跑去，在走到全程距离20%位置时，请问小明在哪个数字点上？ 
当前的值 = 100 + （400 -100）* 0.2； 
很简单的应用题，ofInt()中AnimatorUpdateListener中的当前值就是这么来的。从这里大家可以看到，显示进度就表示的是当前的值的位置。但由于我们可以通过指定getInterpolation()的返回值来指定当前的显示值的进度，所以随着时间的增加，我们可以让值随意在我们想让它在的位置。
再重复一遍，input参数与任何我们设定的值没关系，只与时间有关，随着时间的增长，动画的进度也自然的增加，input参数就代表了当前动画的进度。而返回值则表示动画的当前数值进度 


### Evaluator

![](http://img.blog.csdn.net/20160120104933467?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
这幅图讲述了从定义动画的数字区间到通过AnimatorUpdateListener中得到当前动画所对应数值的整个过程。下面我们对这四个步骤具体讲解一下： 
(1)、ofInt(0,400)表示指定动画的数字区间，是从0运动到400； 
(2)、加速器：上面我们讲了，在动画开始后，通过加速器会返回当前动画进度所对应的数字进度，但这个数字进度是百分制的，以小数表示，如0.2 
(3)、Evaluator:我们知道我们通过监听器拿到的是当前动画所对应的具体数值，而不是百分制的进度。那么就必须有一个地方会根据当前的数字进度，将其转化为对应的数值，这个地方就是Evaluator；Evaluator就是将从加速器返回的数字进度转成对应的数字值。所以上部分中，我们讲到的公式：当前的值 = 100 + （400 -100）* 当前显示进度
这个公式就是在Evaluator计算的；在拿到当前数字进度所对应的值以后，将其返回 
（4）、监听器：我们通过在AnimatorUpdateListener监听器使用animation.getAnimatedValue()函数拿到Evaluator中返回的数字值。 
讲了这么多，Evaluator其实就是一个转换器，他能把小数进度转换成对应的数值位置

### 各种Evaluator 
首先，加速器返回的小数值，表示的是当前动画的数值进度。无论是利用ofFloat()还是利用ofInt()定义的动画都是适用的。因为无论是什么动画，它的进度必然都是在0到1之间的。0表示没开始，1表示数值运动的结束，对于任何动画都是适用的。 
但Evaluator则不一样，我们知道Evaluator是根据加速器返回的小数进度转换成当前数值进度所对应的值。这问题就来了，如果我们使用ofInt()来定义动画，动画中的值应该都是Int类型，如果我用ofFloat()来定义动画，那么动画中的值也都是Float类型。所以如果我用ofInt()来定义动画，所对应的Evaluator在返回值时，必然要返回Int类型的值。同样，我们如果用ofFloat来定义动画，那么Evaluator在返回值时也必然返回的是Float类型的值。 
所以每种定义方式所对应的Evaluator必然是它专用的；Evaluator专用的原因在于动画数值类型不一样，在通过Evaluator返回时会报强转错误；所以只有在动画数值类型一样时，所对应的Evaluator才能通用。所以ofInt()对应的Evaluator类名叫IntEvaluator,而ofFloat()对应的Evaluator类名叫FloatEvaluator；
下面是IntEvaluator

        public class IntEvaluator implements TypeEvaluator<Integer> {

            /**
             * This function returns the result of linearly interpolating the start and end values, with
             * <code>fraction</code> representing the proportion between the start and end values. The
             * calculation is a simple parametric calculation: <code>result = x0 + t * (v1 - v0)</code>,
             * where <code>x0</code> is <code>startValue</code>, <code>x1</code> is <code>endValue</code>,
             * and <code>t</code> is <code>fraction</code>.
             *
             * @param fraction   The fraction from the starting to the ending values
             * @param startValue The start value; should be of type <code>int</code> or
             *                   <code>Integer</code>
             * @param endValue   The end value; should be of type <code>int</code> or <code>Integer</code>
             * @return A linear interpolation between the start and end values, given the
             *         <code>fraction</code> parameter.
             */
            public Integer evaluate(float fraction, Integer startValue, Integer endValue) {
                int startInt = startValue;
                return (int)(startInt + fraction * (endValue - startInt));
            }
        }

可以看到在IntEvaluator中只有一个函数(float fraction, Integer startValue, Integer endValue) ； 
其中fraction就是加速器中的返回值，表示当前动画的数值进度，百分制的小数表示。 
startValue和endValue分别对应ofInt(int start,int end)中的start和end的数值； 
比如我们假设当我们定义的动画ofInt(100,400)进行到数值进度20%的时候，那么此时在evaluate函数中，fraction的值就是0.2，startValue的值是100，endValue的值是400；

### 关于ArgbEvalutor
我们上面讲了IntEvaluator和FloatEvalutor，还说了Evalutor一般来讲不能通用，会报强转错误，也就是说，只有在数值类型相同的情况下，Evalutor才能共用。 
其实除了IntEvaluator和FloatEvalutor，在android.animation包下，还有另外一个Evalutor叫ArgbEvalutor。 
ArgbEvalutor是用来做颜色值过渡转换的。可能是谷歌的开发人员觉得大家对颜色值变换可能并不知道要怎么做，所以特地给我们提供了这么一个过渡Evalutor；

用法如下

        ValueAnimator valueAnimator2 = ValueAnimator.ofInt(0xffffff,0x000000);
        valueAnimator2.setDuration(2000);   //设置时长
        valueAnimator2.setEvaluator(new ArgbEvaluator());
        valueAnimator2.setInterpolator(new LinearInterpolator()); //设置插值器 默认的就是 LinearInterpolator 可以设置不同的插值器
        valueAnimator2.addUpdateListener(new ValueAnimator.AnimatorUpdateListener() {
            @Override
            public void onAnimationUpdate(ValueAnimator animation) {
                int currentColor = (Integer) animation.getAnimatedValue();
                anim_text.setBackgroundColor(currentColor);
            }
        });
        valueAnimator2.start();  //开始


### ofObject()概述
前面我们讲了ofInt()和ofFloat()来定义动画，但ofInt()只能传入Integer类型的值，而ofFloat（）则只能传入Float类型的值。那如果我们需要操作其它类型的变量要怎么办呢？其实ValueAnimator还有一个函数ofObject(),可以传进去任何类型的变量，定义如下

        public static ValueAnimator ofObject(TypeEvaluator evaluator, Object... values) {
            ValueAnimator anim = new ValueAnimator();
            anim.setObjectValues(values);
            anim.setEvaluator(evaluator);
            return anim;
        }

它有两个参数，第一个是自定义的Evaluator，第二个是可变长参数，Object类型的； 
大家可能会疑问，为什么要强制传进去自定义的Evaluator？首先，大家知道Evaluator的作用是根据当前动画的显示进度，计算出当前进度下把对应的值。那既然Object对象是我们自定的，那必然从进度到值的转换过程也必须由我们来做，不然系统哪知道你要转成个什么鬼。 
好了，现在我们先简单看一下ofObject这个怎么用。

        ValueAnimator valueAnimator2 = ValueAnimator.ofObject(new CharEvaluator(),new Character('a'),new Character('z'));

        valueAnimator2.setDuration(2000);   //设置时长
        valueAnimator2.addUpdateListener(new ValueAnimator.AnimatorUpdateListener() {
            @Override
            public void onAnimationUpdate(ValueAnimator animation) {
                char currentColor = (Character) animation.getAnimatedValue();
                anim_text.setText(currentColor);
            }
        });
        valueAnimator2.start();  //开始

下面是CharEvaluator的实现

        public class CharEvaluator implements TypeEvaluator<Character>{

            @Override
            public Character evaluate(float fraction, Character startValue, Character endValue) {
                int startInt  = (int)startValue;
                int endInt = (int)endValue;
                int curInt = (int)(startInt + fraction *(endInt - startInt));
                char result = (char)curInt;
                return result;
            }
        }

在这里，我们就利用A-Z字符在ASCII码表中对应数字是连续且递增的原理，先求出来对应字符的数字值，然后再转换成对应的字符
