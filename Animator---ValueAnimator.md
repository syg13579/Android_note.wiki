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




