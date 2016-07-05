### Android Animation
随着开发的深入，动画在开发中的运用会越来越多，如Activity的切入切出，从底部弹出一个dialog,都需要动画的辅助，，如果想加入一些绚丽的动画效果就更需要学习一下Animation了

Android 中的动画分为两类，View Animation(视觉动画) 和 Property Animator(属性动画) ，两者还是有一定区别的。
* View Animation 包括 Tween Animation(补间动画) 和 Frame Animation（帧动画）
* Property Animator 包括Value Animator 和 Object Animator

两者的差异：
* 引入的时间不同 View Animation 在Android 1.0 (API 1)就引入了，，而 Property Animator 是在Android 3.0 (API 11)才引入的
* 所在的包也不相同 View Animation 在包android.view.animation中 而 Property Animator 在包 android.animation中
* 动画的命名也不相同 View Animation 的命名都是以***Animation命名的 ，而Property Animator 都是以***Animator命名的
* View Animation 是改变视图控件的外在展示 ，而无法改变它原来的属性 ，而Property Animator 是改变视图控件的属性
* View Animation仅能对指定的控件做动画，而Property Animator是通过改变控件某一属性值来做动画的。 （和上一条雷同）

而今天我们重点讲解一下View Animation

