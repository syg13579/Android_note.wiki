关于视图动画和属性动画我在这一篇中已经有所讲解 [属性动画和视图动画](https://github.com/syg13579/Android_blog/wiki/Animation--%EF%BC%8D--View-Animation)
        属性动画的基是：Animator ，它的主要的两个类是：ValueAnimator和ObjectAnimator，今天主要讲 ValueAnimator
        This class provides a simple timing engine for running animations
        * which calculate animated values and set them on target objects.这个官方注释 ，再参考名字 ，我就大致就知道这是一个关于数值的动画，没有涉及到具体的控件 ，在一段时间范围内值的动态变化。同样我们也可以设置插值器（Interpolator）[Interpolator](https://github.com/syg13579/Android_blog/wiki/Animation-%EF%BC%8D-View-Animation-:Interpolator)

        ValueAnimator的用法