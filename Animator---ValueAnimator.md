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

